# Task 011_002 Implementation: Backend NLP Service - API Endpoints and Adapter Pattern

## API Endpoints Summary

- POST /api/intake/chat/start
- POST /api/intake/chat/message
- GET /api/intake/chat/{conversationId}
- GET /api/intake/chat/{conversationId}/history

## Endpoint 1: POST /api/intake/chat/start

Request:
```json
{
  "appointment_id": "string",
  "patient_id": "string",
  "patient_name": "string"
}
```

Response (201 Created):
```json
{
  "conversation_id": "string",
  "greeting_message": "string",
  "first_question": "string",
  "session_start_utc": "2026-06-22T10:15:00Z"
}
```

Implementation:
1. Create new IntakeConversation record with mode='ai'.
2. Generate greeting using system prompt + domain greeting template.
3. Store initial message in conversation_transcript.
4. Return conversation_id to frontend.

## Endpoint 2: POST /api/intake/chat/message

Request:
```json
{
  "appointment_id": "string",
  "patient_id": "string",
  "conversation_id": "string",
  "message": "string",
  "client_sequence": integer
}
```

Response (200 OK):
```json
{
  "conversation_id": "string",
  "assistant_message": "string",
  "extraction_delta": {...},
  "completion_state": "in_progress|needs_clarification|manual_fallback_offered|completed",
  "clarification_attempt": integer,
  "confidence_by_section": {...},
  "server_timestamp_utc": "2026-06-22T10:15:02Z"
}
```

Error Response (4xx/5xx):
```json
{
  "error_code": "string",
  "message": "string",
  "retryable": boolean
}
```

## Endpoint 3: GET /api/intake/chat/{conversationId}

Returns full conversation state including transcript, extraction, and metadata.

## LLM Provider Adapter Pattern

```
ILLMProvider (interface)
├── OpenAILLMAdapter
├── AzureOpenAILLMAdapter
└── LocalInferenceAdapter
```

Each adapter implements:
```
buildRequestPayload(systemPrompt, conversationHistory, userMessage): ProviderRequest
parseResponse(providerResponse): {assistantMessage, extractionUpdates}
handleError(providerError): UserFriendlyError
```

## Provider Selection Strategy

Configuration driven via appsettings:
```json
{
  "ChatbotConfig": {
    "Provider": "OpenAI|AzureOpenAI|LocalInference",
    "OpenAI": {
      "ApiKey": "...",
      "Model": "gpt-3.5-turbo",
      "Timeout": 2200
    }
  }
}
```

## Latency Budget Enforcement

Total per-turn: 3000 ms max
- Provider API call (with retry): 2200 ms
- Post-processing and persistence: 600 ms
- Response assembly and network: 200 ms

Implement via timeout wrapper and slow-request logging.
