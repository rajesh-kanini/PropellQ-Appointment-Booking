# Task 011_002 Implementation: Error Handling and Security

## Error Handling Strategy

### Provider Errors

- Transient (5xx, timeout, rate-limit): retry with exponential backoff (1s, 2s, 4s)
- Non-transient (4xx, auth, invalid request): do not retry, log and return user-friendly error
- Timeout (>2200ms): return timeout error, do not retry

### User-Friendly Error Messages

| Provider Error | User Message | Action |
|---|---|---|
| Service unavailable | "I'm having trouble connecting. Please try again in a moment." | Retry offered |
| Timeout | "That took too long. Let's try that again." | Retry offered |
| Invalid API key | "Service configuration error. Please contact support." | Fallback to manual form |
| Rate limit | "I'm getting busy. Try again shortly." | Exponential backoff |

### Fallback Behavior

If provider unavailable after retries:
1. Log error with appointment_id, conversation_id, timestamp.
2. Return user-friendly message.
3. Offer manual form fallback.
4. Preserve conversation state for retry.

### Logging Policy

- Log all provider calls with request/response size, latency, status.
- Log extraction success/failure per turn.
- Log error events with error code and user-friendly message.
- Do not log raw PII (full SSN, full insurance ID, etc.).
- Mark clarification and fallback events in audit log.

Example log entry:
```json
{
  "event": "chat_message_processed",
  "appointment_id": "...",
  "conversation_id": "...",
  "provider": "OpenAI",
  "latency_ms": 1850,
  "extraction_confidence_avg": 0.87,
  "clarification_triggered": false,
  "timestamp_utc": "2026-06-22T10:15:02Z"
}
```

## Security Requirements

### Input Sanitization

- Validate message length (max 2000 characters).
- Remove control characters and null bytes.
- Escape HTML/JavaScript content.

### Provider API Key Management

- Store in secure configuration/vault (not hardcoded).
- Use environment variables or Azure Key Vault.
- Rotate keys on schedule per security policy.

### HIPAA-Safe Transcript Handling

- Encrypt conversation_transcript JSON at rest.
- Use AES-256 encryption.
- Only decrypt on authorized access.
- Store encryption key in secure vault separate from data.

### PII Redaction in Audit Logs

- Mask full insurance member IDs (show only last 4 digits).
- Mask full phone numbers.
- Mask email addresses.
- Allow explicit audit event (e.g., "insurance verified") without PII.

### No Medical Advice Safeguard

- System prompt explicitly forbids diagnosis and treatment advice.
- Parse assistant output for medical advice patterns.
- Log and alert if prohibited content detected.
- Do not send prohibited response to patient; offer fallback instead.

## Testing Priorities

1. Happy path: normal conversation flow with successful extraction.
2. Provider timeout: ensure fallback works.
3. Provider error (rate limit, auth failure): ensure user-friendly message.
4. Malformed input: ensure sanitization and graceful rejection.
5. Concurrent conversations: ensure context isolation.
