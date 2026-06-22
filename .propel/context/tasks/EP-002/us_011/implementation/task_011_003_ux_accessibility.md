# Task 011_003 Implementation: Chatbot UX Flow and Accessibility

## User Journey Flows

### Happy Path: Successful AI Intake

1. User clicks "Start AI Intake" on appointment form.
2. Backend returns greeting and first question.
3. User types response, presses Enter or clicks Send.
4. Backend returns assistant message and extraction delta.
5. Loop: Steps 3-4 repeat until intake complete.
6. Summary screen displayed with all captured data.
7. User confirms or edits sections.
8. Session marked completed, UI transitions to next step.

### Clarification Flow

1. User provides unclear response (low confidence extraction).
2. Backend returns clarification message and increments attempt counter.
3. User can:
   - Rephrase response (attempt counter continues).
   - Click "Switch to Manual Form" (fallback).
   - After 2 attempts: backend offers manual fallback.

### Manual Fallback Flow

1. User clicks "Switch to Manual Form" (visible in InputArea).
2. Frontend sets `switched_to_manual_at` in session.
3. Backend returns confirmation and displays manual intake form.
4. Data captured so far displays in manual form pre-filled.
5. User completes manual intake or cancels.

## UX Messaging Guidelines

### System Prompts

- Greeting: "Hello! I'm here to help with your intake. Let's start with your main concern today."
- Clarification (1st attempt): "I want to make sure I understand. Could you tell me that in another way?"
- Clarification (2nd attempt): "I'm still not quite getting that. You can try once more, or I can switch you to our form if you prefer."
- Fallback offer: "No problem! You can fill out our form instead. Any information you've already shared is saved."

### Error Messages

- Timeout: "Sorry, that's taking longer than expected. Please try again."
- Network error: "I'm having trouble connecting. Check your internet and try again."
- Server error: "Something went wrong on our end. We're working on it. Try again shortly."

### Loading Feedback

- Show spinner or animated dots while waiting for response.
- Message: "Assistant is thinking..." (optional, friendly tone)
- Disable input during loading to prevent duplicate submissions.

## Accessibility Requirements

### Keyboard Navigation

- Tab: Move between input field, submit button, and message area.
- Enter: Send message (from input field).
- Shift+Enter: Newline in input field.
- Escape: Close error toast or summary modal.
- Arrow keys: Scroll through message history (optional).

### Screen Reader Support

- Use semantic HTML: `<main>`, `<section>`, `<button>`, `<textarea>`.
- Label each message: "User message: your text here" / "Assistant: response here".
- Announce loading state: "Loading assistant response".
- Announce completion: "Intake summary ready for review".
- Describe buttons: "Switch to manual form, if you prefer".

### Visual Accessibility

- Color contrast: 4.5:1 minimum for text on background.
- Font size: Minimum 14px for body text, 16px for input.
- Line height: 1.5 minimum for readability.
- Mobile: Responsive layout, touch-friendly buttons (48px minimum).
- No flash: No flashing content that could trigger seizures.

### ARIA Attributes

- `aria-live="polite"` on message history container (announces new messages).
- `aria-label` on buttons: "Send message", "Switch to manual form".
- `aria-disabled="true"` on submit button when loading.
- `role="status"` on loading indicator.

## Mobile Responsiveness

Layouts:
- Desktop (≥1024px): 2-column layout with sidebar.
- Tablet (640px-1023px): Full-width stacked layout.
- Mobile (<640px): Full-screen chat interface, small input area.

Touch:
- Larger touch targets (48px buttons).
- Swipe gestures (optional: swipe left to see history sidebar).
- Keyboard auto-hide on mobile after send.

## Analytics Events

Track:
- `chat_session_started`: When user initiates intake.
- `message_sent`: User sends message (count per session).
- `assistant_response_received`: Response latency, confidence score.
- `clarification_triggered`: When clarification flow enters.
- `manual_fallback_clicked`: User switches to form.
- `intake_completed`: When summary confirmed.
- `intake_abandoned`: If user closes without completing.
