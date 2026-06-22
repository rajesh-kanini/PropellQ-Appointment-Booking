# Task 011_001 Implementation: AI Chatbot Architecture and Prompt Strategy

## Scope

This document implements architecture and prompt strategy outputs for task_011_001 under US-011.

## Architecture Decision

- Integration pattern: synchronous API proxy for conversational turns
- Reason: per-turn latency target is less than 3 seconds and each turn requires immediate response
- Future extension: optional async queue for non-interactive post-processing tasks

## End-to-End Flow

```mermaid
flowchart TD
  A[Patient Chat UI] --> B[Chat API Controller]
  B --> C[Auth and Authorization]
  C --> D[Conversation Service]
  D --> E[Context Builder]
  E --> F[Prompt Orchestrator]
  F --> G[LLM Provider Adapter]
  G --> H[Response Normalizer]
  H --> I[Structured Extractor]
  I --> J[Persistence Layer]
  J --> K[(IntakeConversations)]
  H --> L[Assistant Reply DTO]
  L --> A
  I --> M[(Extracted Data JSON)]
  D --> N[Audit Logger]
  N --> O[(Encrypted Audit Logs)]
```

## Components

1. Chat API Controller
- Receives user message and metadata.
- Returns assistant response and extraction updates.

2. Conversation Service
- Coordinates context retrieval, prompt creation, model call, extraction, persistence.

3. Context Builder
- Builds bounded chat history.
- Enforces truncation policy and token budget.

4. Prompt Orchestrator
- Applies system prompt and domain templates.
- Enforces no-diagnosis behavioral rules.

5. LLM Provider Adapter
- Provider-agnostic wrapper (OpenAI, Azure OpenAI, or self-hosted endpoint).
- Handles retries, timeout, and provider error mapping.

6. Structured Extractor
- Produces normalized JSON with confidence values.
- Supports partial updates by section.

7. Persistence and Audit
- Stores transcripts and extraction snapshots.
- Writes encrypted audit events with redaction.

## Latency and Reliability Targets

- P95 per-turn latency: less than or equal to 3 seconds
- Timeout budget:
  - LLM call timeout: 2200 ms
  - Post-processing and persistence: 600 ms
  - Response assembly and transport: 200 ms
- Retry strategy:
  - one retry for transient provider errors
  - no retry for validation errors

## Security and HIPAA Controls

- TLS in transit for all service calls.
- Encryption at rest for transcripts and extracted data.
- Redaction policy for logs:
  - remove full insurance identifiers from plain logs
  - mask phone and email when writing non-secure telemetry
- Least-privilege access for service accounts.
- Explicit guardrail: assistant must not provide diagnosis or treatment advice.

## Data Contracts Overview

- Request: appointment_id, patient_id, conversation_id, message, client_timestamp
- Response: assistant_message, extraction_delta, completion_state, confidence_by_section

## Deployment Notes

- Stateless API service for horizontal scaling.
- Cache static prompt templates in-memory.
- Use provider adapter feature flags for controlled rollout.
