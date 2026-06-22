# Task 011_004 Implementation: Database Schema and Persistence Layer

## Database Schema Design

### Table: IntakeConversations

```sql
CREATE TABLE IntakeConversations (
  id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  appointment_id UNIQUEIDENTIFIER NOT NULL,
  patient_id UNIQUEIDENTIFIER NOT NULL,
  mode NVARCHAR(20) NOT NULL CHECK (mode IN ('ai', 'manual')),
  conversation_transcript NVARCHAR(MAX) ENCRYPTED, -- JSON array of turns
  extracted_data NVARCHAR(MAX) ENCRYPTED, -- JSON object with chief_complaint, medical_history, etc.
  confidence_scores NVARCHAR(MAX), -- JSON object: {chief_complaint: 0.9, allergies: 0.75, ...}
  clarification_attempts INT DEFAULT 0,
  switched_to_manual_at DATETIME2 NULL,
  completed_at DATETIME2 NULL,
  created_at DATETIME2 DEFAULT GETUTCDATE(),
  updated_at DATETIME2 DEFAULT GETUTCDATE(),
  
  CONSTRAINT FK_IntakeConversations_Appointment FOREIGN KEY (appointment_id) 
    REFERENCES Appointments(id),
  CONSTRAINT FK_IntakeConversations_Patient FOREIGN KEY (patient_id) 
    REFERENCES Patients(id)
);

CREATE INDEX IX_IntakeConversations_AppointmentId ON IntakeConversations(appointment_id);
CREATE INDEX IX_IntakeConversations_PatientId ON IntakeConversations(patient_id);
CREATE INDEX IX_IntakeConversations_Mode ON IntakeConversations(mode);
CREATE INDEX IX_IntakeConversations_CreatedAt ON IntakeConversations(created_at DESC);
```

### Table: ChatbotPrompts

```sql
CREATE TABLE ChatbotPrompts (
  id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  prompt_version NVARCHAR(50) NOT NULL UNIQUE, -- e.g., "v1.0.0"
  prompt_type NVARCHAR(50) NOT NULL, -- 'system', 'domain', 'clarification'
  prompt_text NVARCHAR(MAX) NOT NULL,
  effective_date DATETIME2 NOT NULL,
  deprecated_at DATETIME2 NULL,
  created_at DATETIME2 DEFAULT GETUTCDATE()
);

CREATE INDEX IX_ChatbotPrompts_Effective ON ChatbotPrompts(effective_date DESC)
  WHERE deprecated_at IS NULL;
```

### Table: ConversationTurns

```sql
CREATE TABLE ConversationTurns (
  id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  conversation_id UNIQUEIDENTIFIER NOT NULL,
  turn_sequence INT NOT NULL,
  role NVARCHAR(20) NOT NULL CHECK (role IN ('user', 'assistant')),
  content NVARCHAR(MAX) NOT NULL,
  extraction_delta NVARCHAR(MAX), -- JSON: partial extraction for this turn
  confidence_scores NVARCHAR(MAX), -- JSON: confidence per section
  provider NVARCHAR(50), -- 'openai', 'azure', etc.
  latency_ms INT,
  created_at DATETIME2 DEFAULT GETUTCDATE(),
  
  CONSTRAINT FK_ConversationTurns_Conversation FOREIGN KEY (conversation_id)
    REFERENCES IntakeConversations(id) ON DELETE CASCADE
);

CREATE INDEX IX_ConversationTurns_ConversationId ON ConversationTurns(conversation_id);
```

## Encryption Strategy

### Implementation

- Use SQL Server Transparent Data Encryption (TDE) for at-rest encryption.
- Use SQL Server Always Encrypted for conversation_transcript and extracted_data columns.
- Encryption key stored in Azure Key Vault.
- Client-side encryption/decryption via data access layer.

### Key Rotation

- Rotate keys quarterly per security policy.
- Maintain key version metadata.
- Support decryption with multiple key versions during rotation period.

## Persistence Layer (C# Entity Framework)

```csharp
public class IntakeConversation
{
  public Guid Id { get; set; }
  public Guid AppointmentId { get; set; }
  public Guid PatientId { get; set; }
  public string Mode { get; set; } // 'ai' or 'manual'
  
  [Encrypted]
  public string ConversationTranscript { get; set; } // JSON
  
  [Encrypted]
  public string ExtractedData { get; set; } // JSON
  
  public string ConfidenceScores { get; set; } // JSON
  public int ClarificationAttempts { get; set; }
  public DateTime? SwitchedToManualAt { get; set; }
  public DateTime? CompletedAt { get; set; }
  public DateTime CreatedAt { get; set; }
  public DateTime UpdatedAt { get; set; }
  
  public List<ConversationTurn> Turns { get; set; }
}

public class ConversationTurn
{
  public Guid Id { get; set; }
  public Guid ConversationId { get; set; }
  public int TurnSequence { get; set; }
  public string Role { get; set; } // 'user' or 'assistant'
  public string Content { get; set; }
  public string ExtractionDelta { get; set; } // JSON
  public string ConfidenceScores { get; set; } // JSON
  public string Provider { get; set; }
  public int? LatencyMs { get; set; }
  public DateTime CreatedAt { get; set; }
}
```

## Repository Pattern

```csharp
public interface IIntakeConversationRepository
{
  Task<IntakeConversation> CreateAsync(Guid appointmentId, Guid patientId);
  Task<IntakeConversation> GetByIdAsync(Guid id);
  Task<IntakeConversation> GetByConversationIdAsync(Guid conversationId);
  Task AddTurnAsync(Guid conversationId, ConversationTurn turn);
  Task UpdateExtractionAsync(Guid conversationId, string extractedData, string confidenceScores);
  Task MarkCompletedAsync(Guid conversationId);
  Task MarkSwitchedToManualAsync(Guid conversationId);
  Task<List<IntakeConversation>> GetRecentByPatientIdAsync(Guid patientId, int limit);
}
```

## Data Access Patterns

### Write Operations

1. Create new conversation on session start.
2. Append turn after each message exchange.
3. Update extracted_data and confidence_scores per turn (merge semantics).
4. Set completed_at when summary confirmed.
5. Set switched_to_manual_at if user switches.

### Read Operations

1. Retrieve full conversation by conversation_id (for history view).
2. Retrieve latest turn (for latest extraction state).
3. Query recent conversations by patient_id (for history/analytics).
4. Query by appointment_id for compliance/audit.

### Transaction Boundaries

- Start transaction for each message turn (read history + append turn + update extraction).
- Commit only on success; rollback on provider failure or validation error.
- Use isolation level READ_COMMITTED for consistency.
