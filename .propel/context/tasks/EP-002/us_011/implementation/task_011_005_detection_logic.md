# Task 011_005 Implementation: Misunderstanding Detection and Clarification Logic

## Misunderstanding Detection Algorithm

### Confidence-Based Detection

After each LLM response, evaluate extraction confidence:

```
overall_confidence = weighted_average(
  chief_complaint_confidence * 0.25,
  medical_history_confidence * 0.20,
  medications_confidence * 0.20,
  allergies_confidence * 0.20,
  insurance_confidence * 0.15
)

if overall_confidence < 0.60:
  trigger_clarification()
else if 0.60 <= overall_confidence < 0.75:
  mark_for_review()
else:
  accept_extraction()
```

### Content-Based Detection

Heuristics:
- Response length < 3 words: Likely off-topic or unclear.
- Response contains excessive special characters: Possible gibberish.
- Response matches common off-topic patterns (e.g., "I don't know", "skip", "whatever").
- NLP sentiment analysis shows confusion or frustration.

### Explicit Extraction Failure

If extraction parser fails:
- Log parser error.
- Trigger clarification.
- Preserve user message for audit.

## Clarification Turn Counter

Session metadata tracks:
```
clarification_state: {
  current_question_id: "chief_complaint|medical_history|allergies|medications|insurance",
  attempt_count: 0,  // per question
  total_clarifications: 0,  // per session
  last_clarification_at: "2026-06-22T10:15:03Z"
}
```

Rules:
- Reset attempt_count when moving to next question.
- Increment attempt_count on failed extraction.
- After 2 attempts on same question, offer manual fallback.
- Track total_clarifications for metrics.

## Clarification Prompting Strategy

### Level 1 Clarification (Attempt 1)

Triggers if: confidence 0.60-0.75 OR parser fails

Messages (sample):
- "I want to make sure I understand correctly. Could you tell me that in a different way?"
- "Let me rephrase: are you saying [paraphrase]? Or did you mean something else?"
- "I'm not quite catching that. Could you describe it again?"

Backend logic:
1. Parse user response again.
2. Return clarification message + re-ask same question.
3. Increment attempt_count.

### Level 2 Clarification (Attempt 2)

Triggers if: attempt_count == 2 AND still confidence < 0.75

Messages:
- "I'm having trouble understanding that. You could try rephrasing once more, or you can switch to our form if you prefer."
- "Let's try this one more time. [Re-ask question] Or, you're welcome to fill out our form instead."

Backend logic:
1. Return message with explicit manual fallback offer.
2. Display "Switch to Manual Form" button prominently.
3. If user tries third rephrase, accept with low confidence or offer form.

### Fallback Offer Messaging

After level 2:
```
"I appreciate your patience. If you'd prefer, you can fill out our form instead. 
Any information you've shared so far will be saved. Which would you prefer?"

[Switch to Form] [Try One More Time]
```

## Detection Edge Cases

### Case: User says "skip" or "I don't know"

- Confidence for that section: 0.0
- Do not trigger clarification (user has opted out).
- Mark section as deferred.
- Move to next question.

### Case: User provides partial/ambiguous data

Example: "I take some pills"
- Extract: medications = ["unknown"], confidence 0.20
- Trigger clarification: "Can you tell me the names of those medications?"
- Accept partial data on clarification attempt 2 (document as low-confidence).

### Case: User provides off-topic response

Example: "The weather is nice today"
- Confidence: 0.0
- NLP content check detects off-topic.
- Clarification: "I think we got a bit off-topic there. Let me ask again: [question]"
- Do not increment attempt_count (reset and re-ask).

### Case: LLM provider returns malformed JSON

- Log error.
- Return fallback extraction (all fields empty).
- Trigger clarification flow.
- Log for debugging.

## Logging and Audit Trail

### Log Events

```json
{
  "event": "clarification_triggered",
  "conversation_id": "...",
  "attempt_number": 1,
  "question_id": "allergies",
  "user_input": "...",
  "confidence": 0.45,
  "detection_reason": "low_confidence|content_check|parser_error",
  "clarification_message": "...",
  "timestamp_utc": "2026-06-22T10:15:05Z"
}
```

Audit benefits:
- Identify problematic questions (high clarification rate).
- Monitor NLP model performance.
- Flag potential UI/UX issues (if many users struggle).
- Compliance: Track all clarifications per conversation.

### Metrics to Track

- Clarification rate per question.
- Average attempts per conversation.
- Conversion to manual fallback after clarification.
- Success rate (patient provides clear data after clarification).
