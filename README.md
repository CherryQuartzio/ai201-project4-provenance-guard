# Provenance Guard

Provenance Guard is a backend attribution API for creative-writing platforms. It accepts a piece of text, classifies it as AI-generated or human-written using two independent detection signals, returns a confidence score and a plain-language transparency label, and provides an appeals workflow so creators can contest decisions they believe are wrong.

---

## Architecture Overview

A submitted text travels through a rate limiter, a two-signal detection pipeline, a confidence combiner, and a label generator before being written to a SQLite audit log. The response returns `content_id`, `result`, `confidence`, and `label`.

When a creator appeals, the system validates the `content_id`, records the creator's reasoning in a separate `appeals` table, updates the submission's status to `"under_review"`, and returns a confirmation. No automated re-classification occurs.

### Submission Flow

```
Client
  │
  │  POST /submit  {"text": "..."}
  ▼
┌─────────────────┐
│   Rate Limiter  │──── (exceeded) ───────────────────► 429 Too Many Requests
└────────┬────────┘
         │
         ▼
┌─────────────────────────┐
│  Generate content_id    │
│  (UUID)                 │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────┐
│              Detection Pipeline                 │
│                                                 │
│   text ──┬──► [Signal 1: Groq LLM]  ──► score1  │
│           └──► [Signal 2: Stylometrics] ► score2 │
└───────────────────────┬─────────────────────────┘
                        │
                        ▼
             ┌─────────────────────┐
             │  Confidence Combiner │
             │  0.6*score1 +        │
             │  0.4*score2 = conf   │
             └──────────┬──────────┘
                        │
                        ▼
             ┌─────────────────────────────────┐
             │         Label Generator          │
             │                                  │
             │  conf ≥ 0.85 → "AI"             │
             │  conf ≤ 0.25 → "Human"          │
             │  otherwise  → "Uncertain"        │
             └──────────┬───────────────────────┘
                        │
                        ▼
             ┌─────────────────────────────────┐
             │  Audit Log (SQLite)              │
             │  writes: timestamp, content_id,  │
             │  result, confidence, score1,     │
             │  score2, label, status           │
             └──────────┬───────────────────────┘
                        │
                        ▼
             Response: {content_id, result, confidence, label}
```

---

## Detection Signals

### Signal 1 — Groq LLM Classification (weight: 60%)

The text is sent to `llama-3.3-70b-versatile` via the Groq API with a prompt asking it to estimate the probability (0.0–1.0) that the content was AI-generated. The model evaluates semantic coherence, structural predictability, vocabulary range, and hedging patterns. If the API call fails for any reason, the signal falls back to 0.5 (maximum uncertainty) so the pipeline always completes.

This signal carries more weight (60%) because it operates on meaning and context — it can recognize AI-specific phrasing and structural tendencies that statistical features alone miss.

### Signal 2 — Stylometric Heuristics (weight: 40%)

Pure Python, no external libraries. Computes four features of the text's writing mechanics, each normalized to [0, 1] where higher means more AI-like, then averages them:

| Feature | What it captures | AI tendency |
|---|---|---|
| Sentence length variance | Consistency of sentence rhythm | AI tends toward low variance |
| Type-token ratio (TTR) | Lexical diversity | AI tends toward lower diversity |
| Average word length | Formality of vocabulary | AI tends toward slightly longer words |
| Punctuation density | Informality markers | AI tends toward lower punctuation density |

This signal is independent of meaning — it captures writing mechanics regardless of topic, providing a second perspective that can disagree with Signal 1.

### Combining Signals

```
confidence = 0.6 × score1 + 0.4 × score2
```

The confidence score represents the system's estimated probability that the content is AI-generated, on a [0, 1] scale.

---

## Confidence Scoring

Confidence maps to three result bands with asymmetric thresholds:

| Confidence range | Result | Rationale |
|---|---|---|
| ≥ 0.85 | `"AI"` | High bar — requires strong convergence from both signals |
| 0.25 – 0.85 | `"Uncertain"` | Wide band — system admits it doesn't know |
| ≤ 0.25 | `"Human"` | Confident in human authorship |

The threshold for `"AI"` is deliberately high at 0.85. A false positive — labeling a human's work as AI-generated — is worse than a false negative on a writing platform. When in doubt, the system returns `"Uncertain"` rather than making an accusation.

### Example A — Human-written text (confidence: 0.195)

**Input:**
```
I still remember the smell of my grandmother's kitchen on Sunday mornings — something
between cinnamon and burnt butter, which honestly should have been gross but wasn't.
She'd hum while she cooked. Off-key, always. I used to think it was embarrassing.
Now I'd give anything to hear it again.
```

**Response:**
```json
{
  "content_id": "ff387fd6-07f2-4822-94b1-37147233d47d",
  "result": "Human",
  "confidence": 0.195,
  "label": "Appears human-written (confidence: 20%)\n\nOur system found strong indicators of original human authorship. No flag has been applied to this content."
}
```

Both signals agreed: `score1` (Groq) = 0.10, `score2` (stylometrics) = 0.337. High sentence variance, high lexical diversity, and heavy punctuation all read as human.

### Example B — AI-leaning text (confidence: 0.700)

**Input:**
```
Artificial intelligence refers to the simulation of human intelligence processes by
machines, especially computer systems. These processes include learning, reasoning,
and self-correction. AI applications include expert systems, natural language
processing, speech recognition and machine vision.
```

**Response:**
```json
{
  "content_id": "7bbb3bfc-f5bb-43fb-9e76-8228e85bb0f5",
  "result": "Uncertain",
  "confidence": 0.7005,
  "label": "Origin unclear (confidence: 70%)\n\nOur system could not confidently determine whether this content is human-written or AI-generated. This content has not been flagged.\n\nIf you are the creator and have concerns about this result, you can submit an appeal."
}
```

`score1` (Groq) = 0.80, `score2` (stylometrics) = 0.551. Both signals lean toward AI, but the combined confidence of 0.70 falls short of the 0.85 threshold — the result is `"Uncertain"`, not `"AI"`. This is intentional: the system does not accuse without strong convergent evidence.

**The 0.505-point gap between these two examples** (0.195 vs. 0.700) illustrates the scoring range in practice.

---

## Transparency Labels

All three label variants are shown below exactly as they appear in API responses. The `{X}%` placeholder is replaced with `round(confidence × 100)`.

### Variant 1 — High-confidence AI (`confidence ≥ 0.85`)

```
Likely AI-generated (confidence: X%)

Our system detected patterns associated with AI authorship across
multiple signals. This content has been flagged for review.

If you are the creator and believe this is incorrect, you can
submit an appeal with your reasoning.
```

### Variant 2 — High-confidence Human (`confidence ≤ 0.25`)

```
Appears human-written (confidence: X%)

Our system found strong indicators of original human authorship.
No flag has been applied to this content.
```

### Variant 3 — Uncertain (`0.25 < confidence < 0.85`)

```
Origin unclear (confidence: X%)

Our system could not confidently determine whether this content is
human-written or AI-generated. This content has not been flagged.

If you are the creator and have concerns about this result, you can
submit an appeal.
```

Only Variant 1 says the content has been flagged. Variants 2 and 3 explicitly do not, and Variant 3 avoids implying AI authorship even though confidence leans that direction.

---

## Rate Limiting

`POST /submit` is limited to **10 requests per minute per IP address**. `GET /log` and `POST /appeal` are unrestricted. Exceeding the limit returns HTTP 429 with a JSON error body:

```json
{"error": "Rate limit exceeded. Maximum 10 submissions per minute per IP."}
```

**Reasoning:** A creator submitting work in a session might reasonably upload 5–8 pieces in quick succession. 10/min gives comfortable headroom for legitimate use while blocking scripted bulk submissions or automated abuse. Setting it lower (e.g., 3/min) would frustrate real users; setting it higher (e.g., 60/min) would offer no meaningful protection.

---

## Audit Log

Every attribution decision is written to SQLite on every call. Retrieve the last 20 entries via `GET /log`. Each entry includes both individual signal scores and, if an appeal was filed, the appeal data inline.

**Sample `GET /log` output (3 entries):**

```json
{
  "entries": [
    {
      "content_id": "7bbb3bfc-f5bb-43fb-9e76-8228e85bb0f5",
      "timestamp": "2026-06-28T23:41:02.193+00:00",
      "result": "Uncertain",
      "confidence": 0.7005,
      "score1": 0.8,
      "score2": 0.5513,
      "label": "Origin unclear (confidence: 70%)...",
      "status": "under_review",
      "appeal": {
        "appeal_id": "011a76c4-...",
        "creator_reasoning": "I wrote this paragraph myself for a school assignment.",
        "appeal_timestamp": "2026-06-28T23:41:05.812+00:00"
      }
    },
    {
      "content_id": "ff387fd6-07f2-4822-94b1-37147233d47d",
      "timestamp": "2026-06-28T23:41:01.047+00:00",
      "result": "Human",
      "confidence": 0.195,
      "score1": 0.1,
      "score2": 0.3374,
      "label": "Appears human-written (confidence: 20%)...",
      "status": "reviewed",
      "appeal": null
    },
    {
      "content_id": "a3c91d88-...",
      "timestamp": "2026-06-28T23:40:58.331+00:00",
      "result": "Uncertain",
      "confidence": 0.348,
      "score1": 0.3,
      "score2": 0.42,
      "label": "Origin unclear (confidence: 35%)...",
      "status": "reviewed",
      "appeal": null
    }
  ]
}
```

---

## Known Limitations

1. **Very short texts (fewer than ~5 sentences):** Stylometric features — especially sentence length variance — are statistically unreliable with few data points. Short texts will bias toward `"Uncertain"` regardless of authorship. There is no minimum-length validation in v1.

2. **Non-prose content (poetry, song lyrics, code):** Both signals are calibrated for continuous prose. Poetry's short lines produce misleading variance scores; code has no natural-language sentence structure at all. Results for these content types are not reliable.

3. **Polished, professionally edited human writing:** A carefully revised essay may have consistent sentence lengths, formal vocabulary, and low punctuation — all of which push the stylometric score upward. High-quality human writing faces genuine false-positive risk. The 0.85 threshold and the appeals workflow mitigate this but do not eliminate it.

4. **Perfect AI detection is an unsolved problem:** Neither signal is adversarially robust. A user who understands the signals can manipulate sentence lengths, insert varied punctuation, or prompt an LLM to write in a human style. This system is designed to acknowledge uncertainty honestly and give creators a path to appeal — not to be a security control.

---

## Spec Reflection

`planning.md` was written before any code. Looking back at what changed:

**What held exactly as specced:** The confidence thresholds (0.85 / 0.25), the 60/40 signal weights, the three label variants, the appeals table structure, the rate limit of 10/min, and the four stylometric features with their normalization formulas. Live test results (human: 0.195, AI-leaning: 0.700) confirmed the bands were positioned correctly without any tuning.

**One deliberate improvement over the spec:** The spec called for appeals to be "logged alongside the original decision." The implementation goes a step further — `GET /log` runs a `LEFT JOIN` against the `appeals` table so each log entry carries the full appeal data inline. This makes the audit trail readable in a single call instead of requiring two queries.

**What the spec got right that wasn't obvious until implementation:** The wide uncertain band (0.25–0.85) initially felt overly conservative. After seeing real results — where even a generic AI-style definition paragraph only reaches 0.70 — it became clear the band is correctly sized. The Groq signal is calibrated enough to distinguish obvious cases but rarely returns extreme values (0.95+) for text that a human might plausibly have written. The wide band reflects that reality rather than forcing a binary that the underlying evidence can't support.

## AI Usage

**Example 1**
- What I asked: Give me a list of example API calls for the demo video
- What it gave me: A list of bash commands along with the text prompt as input
- Modifications: For human-written text, I changes some word to make sure it more leans towards natural human written style.

**Example 2**
- What I asked: Implement the second signal function
- What it game me: The implementation of the function inside of app.py
- Modifications: None. All API calls work