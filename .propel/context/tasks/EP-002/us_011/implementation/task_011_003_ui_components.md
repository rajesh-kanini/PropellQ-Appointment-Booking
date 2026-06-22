# Task 011_003 Implementation: React Chatbot UI - Component Architecture

## Component Structure

```
ChatbotSession
├── ChatbotHeader
│   ├── SessionTimer
│   └── FallbackToggle
├── MessageHistory
│   ├── MessageList
│   │   └── MessageBubble (user|assistant)
│   └── ScrollToBottom
├── InputArea
│   ├── MessageInput
│   ├── SubmitButton
│   └── LoadingIndicator
└── SummaryScreen (conditional)
    ├── ExtractedDataDisplay
    ├── EditControls
    └── ConfirmButton
```

## Key Component Details

### ChatbotSession (Container)

State management:
- `conversationId`: Current session ID
- `messages`: Array of {role, content, timestamp}
- `extractedData`: Current extracted intake data
- `isLoading`: Pending response from backend
- `completionState`: in_progress|needs_clarification|completed
- `clarificationCount`: Attempts on current question
- `error`: Error message if any

Lifecycle:
- Mount: Start new session (POST /api/intake/chat/start)
- Unmount: Save draft if incomplete

### MessageBubble Component

Props:
- `role`: "user" | "assistant"
- `content`: Message text
- `timestamp`: ISO string
- `isLoading`: Animated state

Styling:
- User messages: right-aligned, blue background
- Assistant messages: left-aligned, gray background
- Loading state: animated ellipsis or spinner
- Accessibility: aria-label per message, semantic markup

### InputArea Component

Features:
- Textarea with placeholder: "Type your response..."
- Submit button (enabled when text non-empty and not loading)
- Enter-to-send (Shift+Enter for newline)
- Character counter (show max if approaching limit)

Error handling:
- Disable input during loading
- Show error toast on failed send
- Retry button on recoverable errors

### SummaryScreen Component

Display sections:
- Chief Complaint
- Medical History
- Medications
- Allergies
- Insurance Info

Each section:
- Readonly display of extracted data
- "Edit" button to re-ask question
- Confidence indicator (visual feedback)
- Placeholder text if section empty

Actions:
- "Confirm & Continue" → submit to backend
- "Back to Chat" → resume conversation
- "Switch to Manual Form" → fallback path

## State Management Pattern

Use React Context for:
- Global conversation state
- Backend service (API client)
- Error and notification handling

```
ChatbotProvider
├── conversationState
├── chatService
└── notificationService
```

Avoid prop drilling by wrapping components with provider at root.

## API Integration

ChatService methods:
- `startSession(appointmentId, patientId)`: POST /api/intake/chat/start
- `sendMessage(conversationId, message)`: POST /api/intake/chat/message
- `getHistory(conversationId)`: GET /api/intake/chat/{conversationId}
- `completeSession(conversationId)`: POST /api/intake/chat/{conversationId}/complete

Handle loading and error states per request.
