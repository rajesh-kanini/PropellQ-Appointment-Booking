# Task 011_005 Implementation: Frontend Clarification UI and Fallback Controls

## Clarification UI Component

### ClarificationPrompt Component

Props:
- `attemptNumber`: 1 or 2
- `questionId`: Which field we're clarifying
- `originalQuestion`: The question being clarified
- `message`: Clarification message from backend
- `onRetry`: Callback for user retry
- `onFallback`: Callback for manual form switch

Rendering:
- Display message in assistant bubble with distinct styling (e.g., warning icon).
- Show attempt counter: "Attempt 1 of 2" (user-friendly).
- Input field active and focused for retry.
- Conditionally show "Switch to Form" button on attempt 2.

### Visual Differentiation

Clarification messages:
- Subtle warning/info icon (not alarming).
- Slightly different background (e.g., light yellow tint).
- Empathetic tone in messaging.
- Clear action buttons.

### Fallback Button Behavior

Before attempt 2: Hidden button.
After attempt 2: 
- Prominent button: "I'd prefer to use the form"
- Tooltip: "Your information so far will be saved"
- Color: Primary or secondary (not danger/red).

## Manual Fallback Transition Flow

### Trigger Points for Fallback

1. User clicks "Switch to Manual Form" button.
2. User completes 2 clarification attempts and chooses form.
3. Backend determines clarification failure and offers form.

### Data Preservation During Transition

Before transition, capture:
```javascript
{
  conversation_id: "...",
  extracted_data: {
    chief_complaint: "...",
    medical_history: [...],
    medications: [...],
    allergies: [...],
    insurance_info: {...}
  },
  confidence_scores: {...},
  clarification_attempts: 2
}
```

### Transition Sequence

1. Frontend calls `POST /api/intake/switch-to-manual`
   - Send conversation_id and extracted_data
   - Request response: form data pre-fill JSON

2. Backend:
   - Set switched_to_manual_at = NOW
   - Log event: clarification_fallback_triggered
   - Return extracted fields for form pre-fill

3. Frontend:
   - Hide ChatbotSession component
   - Display manual intake form
   - Pre-fill form fields with extracted data
   - Show banner: "Your responses so far have been saved below"

### Form Pre-Fill Strategy

Map extracted data to form fields:
```javascript
formData = {
  chief_complaint: extracted.chief_complaint.text,
  medical_history_items: extracted.medical_history.items,
  medications: extracted.medications.map(m => ({
    name: m.name,
    frequency: m.frequency,
    dosage: m.dosage
  })),
  allergies: extracted.allergies.map(a => ({
    substance: a.substance,
    reaction: a.reaction,
    severity: a.severity
  })),
  insurance_carrier: extracted.insurance_info.carrier,
  insurance_member_id: extracted.insurance_info.member_id,
  insurance_group_number: extracted.insurance_info.group_number
}
```

User can edit any field before final submission.

## UI Messaging for Fallback

### After Fallback Transition

Banner:
```
✓ Your AI intake responses have been saved.
  You can edit them below, or skip sections you'd prefer to fill manually.
```

Form labels:
- "Chief Complaint (from your chat)"
- "Medications (to edit, modify below)"
- "Known Allergies (from your chat)"

Visual indicator:
- Green checkmark or icon next to pre-filled fields.
- Note: "From AI intake"

## Testing Scenarios

### Scenario 1: User Provides Unclear Answer

1. User: "I don't know"
2. Bot: Clarification prompt (Level 1)
3. User: Rephrase with detail
4. Bot: Accept or clarify again
5. Verify: attempt_count = 1, attempt_count reset after success

### Scenario 2: User Fails Both Attempts

1. User: Attempt 1 - unclear response
2. Bot: Level 1 clarification
3. User: Attempt 2 - still unclear
4. Bot: Level 2 clarification + "Switch to Form" button
5. User: Clicks "Switch to Form"
6. Verify:
   - switched_to_manual_at set
   - Form pre-filled with data from attempts 1-2
   - Clarification event logged

### Scenario 3: User Chooses Form After First Attempt

1. User: Answers question
2. Bot: Level 1 clarification
3. User: Clicks "Switch to Form" (before attempt 2)
4. Verify:
   - Form transitions immediately
   - switched_to_manual_at set
   - Only 1 clarification event logged
   - Form pre-filled with data from question

### Scenario 4: User Recovers After Clarification

1. User: Unclear response → clarification
2. User: Clear response → extraction accepted
3. Bot: Continue to next question (no fallback)
4. Verify: attempt_count reset, conversation continues

## Analytics and User Feedback

### Track Events

- `clarification_level1_triggered`: User received first clarification.
- `clarification_level2_triggered`: User received second clarification.
- `manual_fallback_initiated`: User chose to switch to form.
- `manual_fallback_completed`: User completed form after fallback.
- `clarification_resolved`: User provided clear answer after clarification.

### Metrics Dashboard

- % of conversations requiring clarification
- % of clarifications successfully resolved vs. fallback
- Average position of first clarification (e.g., question 3 of 5)
- Fallback rate by question
