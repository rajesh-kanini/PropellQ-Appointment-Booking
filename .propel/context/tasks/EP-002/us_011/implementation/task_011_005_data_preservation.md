# Task 011_005 Implementation: Data Preservation and Fallback Endpoint

## Fallback Endpoint Specification

### POST /api/intake/switch-to-manual

Request:
```json
{
  "conversation_id": "string",
  "appointment_id": "string",
  "clarification_reason": "user_requested|provider_failure|too_many_attempts"
}
```

Response (200 OK):
```json
{
  "success": true,
  "fallback_session_id": "string",
  "extracted_data": {
    "chief_complaint": {
      "text": "string",
      "confidence": 0.95
    },
    "medical_history": {
      "items": [
        {
          "condition": "string",
          "onset": "string",
          "status": "active|resolved"
        }
      ],
      "confidence": 0.85
    },
    "medications": [
      {
        "name": "string",
        "dosage": "string",
        "frequency": "string",
        "confidence": 0.90
      }
    ],
    "allergies": [
      {
        "substance": "string",
        "reaction": "string",
        "severity": "mild|moderate|severe",
        "confidence": 0.92
      }
    ],
    "insurance_info": {
      "carrier": "string",
      "member_id": "string",
      "group_number": "string",
      "confidence": 0.88
    }
  },
  "clarification_attempts": 2,
  "ai_transcript_summary": "string"  // Brief summary of AI conversation
}
```

## Data Preservation Logic

### What Gets Preserved

On fallback:
1. All extracted data with confidence scores
2. Full conversation transcript (for audit)
3. Clarification attempts and turn details
4. Timestamps of each interaction
5. Provider metadata (latency, model version)

### What Gets De-identified for Form

Some data should not auto-fill for privacy:
- Full insurance member ID (show masked: "****1234")
- Full SSN (do not pre-fill)
- Sensitive medical details (user can review and edit)

### Update Semantics After Fallback

When user edits form after fallback:
- User-edited fields override AI extraction.
- User-edited fields marked as manually_confirmed.
- Audit trail preserves both AI extraction and manual correction.
- Final extraction = merged (manual > AI, by confidence).

Example:
```json
{
  "chief_complaint": {
    "source": "ai",
    "ai_extraction": "cough for 3 days",
    "user_edited": false,
    "confidence": 0.92
  },
  "medications": {
    "source": "manual_after_ai",
    "ai_extraction": [{ name: "metformin" }],
    "user_edited": true,
    "manual_override": [
      { name: "metformin", dosage: "500mg", frequency: "twice daily" }
    ],
    "confidence": 1.0  // Manual is highest confidence
  }
}
```

## Session Transition

### Session Metadata Updates

On fallback, update IntakeConversation:
```sql
UPDATE IntakeConversations
SET 
  switched_to_manual_at = GETUTCDATE(),
  mode = 'hybrid',  -- Was 'ai', now hybrid
  clarification_attempts = 2  -- Final count
WHERE id = @conversation_id
```

### Fallback Session Record

Create fallback session record (optional, for tracking):
```sql
INSERT INTO IntakeSessionTransitions
(conversation_id, ai_session_start, fallback_triggered_at, fallback_reason, 
 extracted_data_at_fallback, extraction_confidence_avg)
VALUES (@conversation_id, @ai_start, @now, @reason, @extracted_json, @avg_confidence)
```

## Audit and Compliance

### Audit Events to Log

```json
{
  "event": "clarification_fallback_initiated",
  "conversation_id": "...",
  "appointment_id": "...",
  "trigger": "user_requested|attempt_limit_reached|provider_error",
  "clarification_count": 2,
  "extraction_confidence_avg": 0.89,
  "preserved_fields": ["chief_complaint", "medications", "allergies"],
  "switched_to_manual_at": "2026-06-22T10:15:10Z"
}
```

### Compliance Requirements

- HIPAA: All data encrypted at rest and in transit.
- Audit: Track who accessed extracted data (e.g., staff reviewing fallback).
- Retention: Keep fallback session records per policy (default: 7 years).
- Consent: Display message: "Your AI responses have been saved and will be reviewed by staff."

## Error Handling in Fallback

### Provider Unavailable During Fallback

If unable to fetch extracted_data:
- Return last known state from IntakeConversations table.
- Log error: "Fallback data retrieval failed; using cached state"
- Frontend displays: "Your responses are being recovered. Please wait..."

### Fallback Endpoint Timeout

If response takes > 5 seconds:
- Return extracted_data with partial content
- Show warning: "Some responses are being loaded"
- Allow form submission with partial pre-fill

### Invalid Fallback Request

- conversation_id does not exist → 404 Not Found
- appointment_id mismatch → 400 Bad Request
- Unauthorized access → 403 Forbidden

## Testing Priorities

1. **Happy path fallback**: Clarify once, user switches to form, data pre-fills.
2. **Clarification + fallback**: Two attempts, then user switches, data preserved.
3. **Provider failure during fallback**: Endpoint unavailable, graceful degradation.
4. **Data preservation**: Verify all extracted fields available post-fallback.
5. **User edits post-fallback**: Verify manual edits override AI extraction.
6. **Audit trail**: Confirm fallback events logged and queryable.
7. **Multi-tenant isolation**: Verify only authorized users access fallback data.
