# Assigned Rubric Definitions

This file contains the scoring criteria for the product descriptions assignment.

## Scoring Criteria

### 1. Fluency
- **good**: Sentences flow naturally, easy to read, no awkward phrasing.
- **ok**: Mostly readable, but 1-2 awkward sentences or repetitive phrasing.
- **bad**: Hard to read, disjointed sentences, or nonsensical transitions.

### 2. Grammar
- **good**: Zero grammatical errors, correct spelling and punctuation.
- **ok**: 1-2 minor errors (typos, punctuation slip) that don't affect comprehension.
- **bad**: Multiple errors or errors that obscure meaning.

### 3. Tone
- **good**: Persuasive, friendly, and credible sales voice (not overly hypey or robotic).
- **ok**: Slightly dry, formal, or overly enthusiastic.
- **bad**: Robotic, impersonal, or inappropriate for sales.

### 4. Length
- **good**: 50–90 words.
- **ok**: 40–49 or 91–110 words.
- **bad**: Outside those ranges.

### 5. Grounding
- **good**: Sticks strictly to provided features. No hallucinations.
- **ok**: Mentions a true fact not in the prompt (e.g., "iOS" for iPhone) but no false facts.
- **bad**: Hallucinates false features or contradicts data.

### 6. Latency
- **good**: < 1200 ms.
- **ok**: 1200 ms – 2000 ms.
- **bad**: > 2000 ms.

### 7. Cost
- **good**: < $0.000023.
- **ok**: $0.000023 – $0.000025.
- **bad**: > $0.000025.

---

## Pass / Fail Definition

### Cumulative Pass Bar (Text Quality)
A description passes if it has:
- At least 4 "good" ratings across the first 5 text criteria (Fluency, Grammar, Tone, Length, Grounding).

### Go / No-Go Rules (Guardrails)
- **Grounding** must be "good". If "ok" or "bad", the description fails.
- **Length** must be "good" or "ok". If "bad", it fails.
- **Performance**: Zero "bad" ratings in any of the 7 criteria (Fluency, Grammar, Tone, Length, Grounding, Latency, Cost).

