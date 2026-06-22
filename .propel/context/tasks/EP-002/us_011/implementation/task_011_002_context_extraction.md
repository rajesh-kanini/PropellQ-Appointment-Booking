# Task 011_002 Implementation: Context Management and Extraction Parsing

## Context Management Strategy

### Context Retrieval Flow

1. Fetch conversation by conversation_id.
2. Load conversation_transcript array.
3. Select most recent 16 turns (user + assistant pairs).
4. If token budget exceeded, apply truncation policy.
5. Append latest user message.
6. Build final prompt with system + domain + history + user message.

### Truncation Policy

Priority order when token limit approached:
1. Keep system prompt (always).
2. Keep domain prompt (always).
3. Keep critical facts block:
   - Any allergies mentioned
   - Any severe conditions mentioned
   - Current medications summary
4. Keep most recent turns.
5. Drop oldest non-critical turns.

### Token Budget Allocation

For ~3000 token limit per provider:
- System + domain prompt: ~1000 tokens
- Conversation history: ~1500 tokens
- Latest user message + buffer: ~500 tokens

### Context Payload Example

```json
{
  "system_prompt": "...",
  "history": [
    {"role": "assistant", "content": "greeting..."},
    {"role": "user", "content": "I have a cough"},
    {"role": "assistant", "content": "How long..."},
    {"role": "user", "content": "3 days"}
  ],
  "user_message": "and some chest tightness"
}
```

## Structured Extraction Parsing

### Parser Implementation

```
ExtractedData parseResponse(assistantMessage: string)
  ├── parse chief_complaint (regex, keyword matching)
  ├── parse medical_history (condition list matching)
  ├── parse medications (drug name recognition)
  ├── parse allergies (allergy/reaction pairs)
  ├── parse insurance_info (carrier and ID patterns)
  └── calculate confidence per section
```

### Confidence Scoring Rules

- High confidence (0.8-1.0): explicit confirmation, keyword match
- Medium confidence (0.6-0.79): inferred from context, partial match
- Low confidence (0.0-0.59): unclear or absent extraction

Example:
- "I'm allergic to penicillin" → allergies confidence 0.95
- "Penicillin makes me feel sick" → allergies confidence 0.65 (ambiguous)
- No allergy mention → allergies confidence 0.0

### Extraction Fallback

If extraction fails:
- Log failure with assistant message and user input.
- Trigger clarification flow.
- Return low-confidence fields.
- Continue conversation (ask follow-up).

### Partial Update Semantics

New extraction delta merges into stored extraction:
- High-confidence (>0.7) values overwrite previous.
- Low-confidence (<0.7) values skip if prior exists.
- Array fields (medications, conditions) append new unique items.

### Example Extraction Flow

Turn 1:
- User: "I have diabetes and asthma"
- Extraction: medical_history = ["diabetes", "asthma"], confidence 0.92

Turn 2:
- User: "I take metformin twice a day"
- Extraction: medications = [{name: "metformin", frequency: "twice daily"}], confidence 0.88

Turn 3:
- User: "I'm allergic to penicillin"
- Extraction: allergies = [{substance: "penicillin", severity: "unknown"}], confidence 0.91

Final merged state includes all three sections with their respective confidence values.
