# Task 011_001 Implementation: Chat API Contract and Context Strategy

## Endpoint

- Method: POST
- Path: /api/intake/chat

## Request Body

```json
{
  "appointment_id": "string",
  "patient_id": "string",
  "conversation_id": "string",
  "message": "string",
  "client_timestamp_utc": "2026-06-22T10:15:00Z"
}
```

## Response Body

```json
{
  "conversation_id": "string",
  "assistant_message": "string",
  "completion_state": "in_progress",
  "extraction_delta": {
    "chief_complaint": {
      "value": "dry cough",
      "confidence": 0.93
    }
  },
  "confidence_by_section": {
    "chief_complaint": 0.93,
    "medical_history": 0.0,
    "medications": 0.0,
    "allergies": 0.0,
    "insurance_info": 0.0
  },
  "clarification_attempt": 0,
  "server_timestamp_utc": "2026-06-22T10:15:02Z"
}
```

## Error Contract

```json
{
  "error_code": "CHAT_VALIDATION_ERROR",
  "message": "message is required",
  "retryable": false,
  "server_timestamp_utc": "2026-06-22T10:15:02Z"
}
```

## Conversation Context Strategy

- Context source: persisted transcript for conversation_id.
- Max context turns sent to model: last 16 turns.
- Token budget allocation:
  - system and domain prompt: 30%
  - conversation history: 50%
  - latest user message and tool instructions: 20%
- Truncation policy:
  - keep newest turns first
  - preserve critical facts summary block (allergies, medications, conditions)
  - drop oldest non-critical turns when token budget exceeded

## Persistence Triggers

Persist after each assistant turn:
- user message
- assistant message
- extraction_delta
- confidence_by_section snapshot
- clarification_attempt count

## Completion State Values

- in_progress
- needs_clarification
- manual_fallback_offered
- completed
