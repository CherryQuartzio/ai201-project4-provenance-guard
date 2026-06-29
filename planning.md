# Provenance Guard — Planning Document

---

## Milestone 1: Architecture

### Content Flow Narrative

A creator submits text via `POST /submit`. The rate limiter checks whether the caller has exceeded the allowed request quota; if so, it returns 429 immediately. Otherwise, the system generates a UUID as the `content_id` and passes the text into the detection pipeline, which runs two signals concurrently:

- **Signal 1 (Groq LLM)** sends the text to `llama-3.3-70b-versatile` with a structured prompt asking it to estimate the probability the text was AI-generated. The model returns a float `score1` between 0.0 (definitely human) and 1.0 (definitely AI).
- **Signal 2 (Stylometric Heuristics)** computes statistical features of the writing in pure Python — sentence length variance, type-token ratio (lexical diversity), average word length, and punctuation density — and converts them into a float `score2` on the same 0.0–1.0 scale.

A confidence combiner produces a single `confidence` value as a weighted average (60% Signal 1, 40% Signal 2). That score is fed to the label generator, which applies asymmetric thresholds:

- `confidence ≥ 0.85` → result `"AI"` — high bar to accuse a human of AI authorship
- `confidence ≤ 0.25` → result `"Human"` — confident the work is human-written
- anything in between → result `"Uncertain"` — the wide band where the system admits it doesn't know

The label generator selects the appropriate label text for that result. The full record — timestamp, `content_id`, result, confidence, `score1`, `score2`, label, and `status="reviewed"` — is written to the audit log. The response `{content_id, result, confidence, label}` is returned to the caller.

---

### Detection Signals

#### Signal 1: Groq LLM Classification

**What it measures:** Semantic and stylistic fingerprints a large language model can detect — coherence patterns, vocabulary range and predictability, structural regularity, hedging phrases, and topic consistency. The LLM reasons over meaning and context, not just statistics.

**Why it differs from Signal 2:** It understands what the text is saying, not just how it's structured. It can recognize AI-specific writing patterns (e.g., formulaic paragraph openers, over-hedged claims, consistent register) that raw statistics miss entirely.

**What it misses:**
- Short texts (<~80 words) give the model too little signal; results are unreliable.
- Humans who deliberately mimic AI style (or vice versa) can fool it.
- Domain-specific writing (legal, scientific) that naturally reads as formal and structured may skew toward AI.
- The model's own stylistic biases influence the output — it may flag text that resembles its own training distribution.

#### Signal 2: Stylometric Heuristics

**What it measures:** Statistical properties of writing mechanics computed in pure Python:
- **Sentence length variance:** AI text tends toward moderate, consistent sentence lengths; high variance suggests human authorship.
- **Type-token ratio (TTR):** Ratio of unique words to total words — a proxy for lexical diversity. AI text in short spans can be repetitive.
- **Average word length:** A weak signal, but AI often favors slightly longer, more formal vocabulary.
- **Punctuation density:** Ratio of punctuation characters to total characters; humans often use more varied punctuation.

Each feature is normalized and combined into a single `score2`.

**Why it differs from Signal 1:** It is entirely statistical and meaning-blind. It captures writing mechanics that persist regardless of topic, giving a second independent perspective on authorship.

**What it misses:**
- A polished human author revising for clarity may produce very consistent sentence lengths.
- Genre heavily confounds these metrics — a sonnet vs. a blog post will have wildly different statistics.
- Very short texts (<5 sentences) produce unreliable variance estimates.
- Academic writing naturally has lower TTR and longer words, which can skew the score.

---

### False Positive Problem

A false positive is labeling a human writer's work as AI-generated. This is the more harmful error on a creative platform: it impugns the creator's integrity, may get work removed, and is demoralizing. The system is designed to be conservative about accusing:

1. **High AI threshold (0.85):** The system only outputs `result="AI"` when both signals converge on strong evidence. A score of 0.70 is not enough — it lands in "Uncertain."
2. **Wide uncertain band (0.25–0.85):** Most borderline cases are labeled "Uncertain," not "AI." The label text for this variant does not imply AI authorship.
3. **Appeals as a first-class feature:** Creators can always contest. The appeal captures their reasoning and immediately sets status to "under review," signaling the system does not treat its verdict as final.
4. **Label language:** The "AI" label says "likely AI-generated" rather than "AI-generated," acknowledging remaining uncertainty even above the threshold.

---

### API Surface

```
POST /submit
  Purpose: Submit text content for attribution analysis
  Request body:  { "text": "<string>" }
  Response:      { "content_id": "<uuid>",
                   "result":     "AI" | "Human" | "Uncertain",
                   "confidence": <float 0.0–1.0>,
                   "label":      "<transparency label text>" }
  Rate limit:    10 requests / minute per IP
  Errors:        400 if text is missing or empty
                 429 if rate limit exceeded

POST /appeal
  Purpose: Contest a classification
  Request body:  { "content_id": "<uuid>", "creator_reasoning": "<string>" }
  Response:      { "appeal_id":  "<uuid>",
                   "content_id": "<uuid>",
                   "status":     "under_review",
                   "message":    "<confirmation text>" }
  Errors:        400 if fields missing
                 404 if content_id not found in log

GET /log
  Purpose: Return recent audit log entries for inspection
  Response:      { "entries": [ <log entry>, ... ] }
  Default:       Last 20 entries, newest first
```

---

## Architecture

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

### Appeal Flow

```
Client
  │
  │  POST /appeal  {"content_id": "...", "creator_reasoning": "..."}
  ▼
┌──────────────────────────────────────┐
│  Validate content_id exists in log   │──── (not found) ──► 404 Not Found
└────────────────┬─────────────────────┘
                 │
                 ▼
     ┌───────────────────────┐
     │  Generate appeal_id   │
     │  (UUID)               │
     └──────────┬────────────┘
                │
                ▼
     ┌────────────────────────────────────────┐
     │  Audit Log (SQLite)                    │
     │  appends appeal record:                │
     │    appeal_id, content_id, reasoning,   │
     │    timestamp, status="under_review"    │
     │  updates content status →              │
     │    "under_review"                      │
     └──────────┬─────────────────────────────┘
                │
                ▼
     Response: {appeal_id, content_id,
                status="under_review", message}
```

---

---

## Milestone 2: Spec

### Detection Signals

**Signal 1 — Groq LLM Classification (weight: 60%)**
Sends the text to `llama-3.3-70b-versatile` with a structured prompt asking for the probability (0.0–1.0) that the text was AI-generated. The model evaluates semantic coherence, structural predictability, vocabulary range, hedging patterns, and topic consistency. Returns `score1`.

**Signal 2 — Stylometric Heuristics (weight: 40%)**
Pure Python. Computes four features and normalizes each to [0, 1]:

| Feature | AI tendency | Computation |
|---|---|---|
| Sentence length variance | Low variance (consistent lengths) | `1 - min(stdev(lens) / 20, 1)` |
| Type-token ratio (TTR) | Lower diversity | `1 - (unique_words / total_words)` |
| Average word length | Slightly longer | `min(avg_word_len / 8, 1)` |
| Punctuation density | Lower | `1 - min(punct_count / len(text) * 20, 1)` |

Final `score2` = mean of the four normalized features.

**Combining into confidence:**
```
confidence = 0.6 * score1 + 0.4 * score2
```
This is a simple weighted average. Signal 1 carries more weight because the LLM operates on meaning and context; the stylometric signal is noisier and genre-dependent.

---

### Uncertainty Representation

The confidence score is the system's estimated probability that the content is AI-generated, on a [0, 1] scale.

| Range | Result | Interpretation |
|---|---|---|
| 0.85 – 1.00 | `"AI"` | Strong convergent evidence across both signals |
| 0.25 – 0.85 | `"Uncertain"` | Signals conflict, are weak, or text is ambiguous |
| 0.00 – 0.25 | `"Human"` | Strong convergent evidence of human authorship |

**What does 0.6 mean?**
A score of 0.6 sits in the middle of the uncertain band. Both signals lean slightly toward AI, but neither is decisive. The system does not accuse — it returns `"Uncertain"` and explicitly does not flag the content. The raw score (0.6) is returned alongside the result so that the platform can make its own downstream decisions if needed.

**Why is the AI threshold high (0.85)?**
A false positive — labeling a human's work as AI — is worse than a false negative. Setting the threshold at 0.85 means the system requires strong convergence from both signals before making an accusation. Most borderline cases land in "Uncertain," not "AI." This asymmetry is intentional.

---

### Transparency Label Design

All three variants are fixed strings with one interpolated value (`confidence_pct` = `round(confidence * 100)`):

**Variant 1 — High-confidence AI (`confidence ≥ 0.85`)**
```
Likely AI-generated (confidence: {confidence_pct}%)

Our system detected patterns associated with AI authorship across multiple
signals. This content has been flagged for review.

If you are the creator and believe this is incorrect, you can submit an
appeal with your reasoning.
```

**Variant 2 — High-confidence Human (`confidence ≤ 0.25`)**
```
Appears human-written (confidence: {confidence_pct}%)

Our system found strong indicators of original human authorship. No flag
has been applied to this content.
```

**Variant 3 — Uncertain (`0.25 < confidence < 0.85`)**
```
Origin unclear (confidence: {confidence_pct}%)

Our system could not confidently determine whether this content is
human-written or AI-generated. This content has not been flagged.

If you are the creator and have concerns about this result, you can submit
an appeal.
```

Design notes:
- Variant 3 explicitly says "has not been flagged" — it does not imply AI authorship.
- All variants include the numeric confidence so non-technical readers can see the system's certainty level.
- Only Variant 1 says the content has been flagged; Variants 2 and 3 do not.

---

### Appeals Workflow

**Who can appeal:** Any caller who holds a valid `content_id`. In this implementation there is no authentication layer; a real deployment would gate this to the authenticated creator who originally submitted the content.

**What the system does when an appeal is received:**
1. Validates that `content_id` exists in the audit log. Returns 404 if not found.
2. Validates that `creator_reasoning` is present and non-empty. Returns 400 if missing.
3. Generates a new `appeal_id` (UUID).
4. Appends an appeal record to the audit log: `appeal_id`, `content_id`, `creator_reasoning`, timestamp, `status="under_review"`.
5. Updates the original submission record's `status` field to `"under_review"`.
6. Returns `{appeal_id, content_id, status="under_review", message}`.

**What the system does NOT do:**
- Automated re-classification (out of scope per spec).
- Notify a human reviewer (out of scope).
- Prevent multiple appeals on the same content (first appeal sets status; subsequent ones are logged but do not change status again).

---

### Anticipated Edge Cases

**1. Very short texts (< 5 sentences / < 60 words)**
Stylometric features — especially sentence length variance — are statistically unreliable with fewer than 5 data points. The TTR is also inflated for short texts (nearly every word is unique). The system will likely produce a mid-range `score2`, pushing results toward "Uncertain" even when the text has clear characteristics. There is no minimum length validation in v1; this is a known limitation.

**2. Non-prose content: code, song lyrics, poetry, structured lists**
Signal 2 is calibrated for continuous prose. A poem has short lines (high "variance" in the sentence-splitter), very high TTR (every line is unique vocabulary), and low punctuation. This will produce a misleading `score2`. Signal 1 may also struggle because the LLM prompt is framed around narrative/essay text. Both signals will be unreliable for these content types.

**3. Polished, professionally edited human writing**
A carefully revised essay may have consistent sentence lengths, formal vocabulary, and lower punctuation — all of which push `score2` upward. Combined with an LLM signal that may also flag formal prose as "AI-like," this creates genuine false positive risk for human authors who write at a high level. The high AI threshold (0.85) and wide uncertain band mitigate but do not eliminate this.

**4. Deliberately adversarial text**
A user who knows the signals can game Signal 2 by artificially varying sentence lengths and inserting informal punctuation. Signal 1 is harder to spoof but not immune — sufficiently "human-sounding" AI output can fool it. The system does not claim to be adversarially robust.

---

## AI Tool Plan

### Milestone 3: Flask Skeleton + Signal 1 (Groq)

**Prompt to use:**
> Using the architecture in planning.md, generate a Flask app with: (1) a `POST /submit` endpoint that validates the `text` field, generates a UUID `content_id`, calls a `groq_classify(text)` function, writes a record to a SQLite audit log, and returns `{content_id, result, confidence, label}`; (2) a standalone `groq_classify(text)` function that calls `llama-3.3-70b-versatile` via the Groq SDK with a prompt asking for a 0.0–1.0 AI probability, parses the float from the response, and handles exceptions by returning 0.5; (3) a `GET /log` endpoint returning the last 20 audit entries as JSON. Use `python-dotenv` for the API key.

**Checks after generation:**
- `groq_classify` returns a float in [0.0, 1.0] even when the model gives a non-numeric response.
- `/submit` response always includes all four fields: `content_id`, `result`, `confidence`, `label`.
- Audit log is written on every call, including failed ones (with a fallback result).
- `/log` returns valid JSON with no raw SQLite Row objects.

---

### Milestone 4: Signal 2 + Confidence Scoring

**Prompt to use:**
> Add a `stylometric_score(text)` function in pure Python (no external libraries) that: splits text into sentences using a simple period/exclamation/question splitter, computes sentence length variance, type-token ratio, average word length, and punctuation density, normalizes each feature to [0, 1] as documented in planning.md, and returns their mean as `score2`. Also add a `combine_signals(score1, score2)` function that returns `0.6 * score1 + 0.4 * score2`. Update `/submit` to call both signals and pass both scores through the pipeline. Update the audit log schema to include `score1` and `score2` columns.

**Checks after generation:**
- `stylometric_score` handles edge cases: empty string, single word, single sentence (variance = 0 → normalized correctly, not a divide-by-zero).
- The 60/40 weighting matches the spec exactly.
- Audit log entries now include `score1` and `score2` alongside `confidence`.
- Test with: obvious AI text, obvious human text, a poem, and a single sentence.

---

### Milestone 5: Production Layer (Labels, Appeals, Rate Limiting)

**Prompt to use:**
> Add three things to the Flask app: (1) a `generate_label(result, confidence)` function that returns the exact label text from planning.md for each of the three variants, interpolating `confidence_pct = round(confidence * 100)`; (2) a `POST /appeal` endpoint that validates `content_id` and `creator_reasoning`, generates a UUID `appeal_id`, inserts an appeal record into a separate `appeals` table in SQLite, updates the submission's `status` to `"under_review"`, and returns `{appeal_id, content_id, status, message}`; (3) Flask-Limiter applied to `POST /submit` at 10 requests per minute per remote IP, returning a JSON 429 response.

**Checks after generation:**
- Label text for all three variants matches the spec in planning.md verbatim (spot-check the "has not been flagged" language in Variant 3).
- `/appeal` returns 404 JSON (not an HTML error page) for unknown `content_id`.
- `/appeal` returns 400 for missing `creator_reasoning`.
- Rate limiter applies only to `/submit`, not `/log` or `/appeal`.
- Audit log `GET /log` response includes `status` field and shows `"under_review"` after an appeal.
