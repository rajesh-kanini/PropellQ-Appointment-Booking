# Task 011_004 Implementation: Data Migration and Seed Strategy

## Entity Framework Core Migration

### Migration Setup

1. Create migration in DbContext:
   ```
   Add-Migration InitialChatbotSchema
   Update-Database
   ```

2. Migration file: `{Timestamp}_InitialChatbotSchema.cs`
   - Create IntakeConversations table with Always Encrypted columns
   - Create ChatbotPrompts table
   - Create ConversationTurns table
   - Create indexes

### Encryption Key Configuration

In migration `Up()` method:
```csharp
// Create master key and certificate for Always Encrypted
string createKeyScript = @"
  IF NOT EXISTS (SELECT * FROM sys.symmetric_keys WHERE name = 'DEK_Conversations')
  BEGIN
    CREATE COLUMN MASTER KEY CMK_Conversations
    WITH (
      KEY_STORE_PROVIDER_NAME = 'AZURE_KEY_VAULT',
      KEY_PATH = 'https://vault.azure.net/keys/intake-conversations'
    );
    
    CREATE COLUMN ENCRYPTION_KEY DEK_Conversations
    WITH VALUES (
      COLUMN_MASTER_KEY_NAME = 'CMK_Conversations',
      ALGORITHM = 'RSA_OAEP',
      ENCRYPTED_VALUE = ...
    );
  END
";
```

## Seeding Initial Data

### Seed ChatbotPrompts

On first migration or via seeding script:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
  base.OnModelCreating(modelBuilder);
  
  modelBuilder.Entity<ChatbotPrompt>().HasData(
    new ChatbotPrompt
    {
      Id = Guid.NewGuid(),
      PromptVersion = "v1.0.0",
      PromptType = "system",
      PromptText = "You are a medical intake assistant...",
      EffectiveDate = DateTime.UtcNow,
      CreatedAt = DateTime.UtcNow
    },
    new ChatbotPrompt
    {
      Id = Guid.NewGuid(),
      PromptVersion = "v1.0.0",
      PromptType = "domain",
      PromptText = "Guide the patient through: 1. Chief Complaint...",
      EffectiveDate = DateTime.UtcNow,
      CreatedAt = DateTime.UtcNow
    }
  );
}
```

### Default Prompt Template (v1.0.0)

System prompt stored in database:
```
You are a medical intake assistant for a clinical appointment booking platform.
Your role is to collect essential patient information conversationally:
- Chief complaint and symptoms
- Medical history
- Current medications
- Known allergies
- Insurance information

Keep responses friendly, non-judgmental, and supportive.
NEVER diagnose, prescribe, or provide medical advice.
Ask one question at a time. Be clear about what you need.
If the patient provides unclear information, ask for clarification (up to 2 times).
```

## Compliance and Audit Logging

### Audit Log Table (Optional)

```sql
CREATE TABLE ChatbotAuditLog (
  id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
  conversation_id UNIQUEIDENTIFIER NOT NULL,
  event_type NVARCHAR(50) NOT NULL, -- 'session_created', 'clarification_triggered', 'fallback_used', 'completed'
  details NVARCHAR(MAX),
  created_by NVARCHAR(256), -- staff member if admin action
  created_at DATETIME2 DEFAULT GETUTCDATE(),
  
  CONSTRAINT FK_AuditLog_Conversation FOREIGN KEY (conversation_id)
    REFERENCES IntakeConversations(id)
);
```

### HIPAA Compliance

- Access logs: Track who accesses patient intake data and when.
- Retention: Conversations retained per retention policy (default: 7 years for medical records).
- Encryption: All PII encrypted at rest and in transit.
- Audit trail: All modifications tracked with timestamp and user.

## Performance Optimization

### Query Optimization

1. Lazy loading disabled; use explicit Include() for related entities.
2. Pagination for large result sets (e.g., recent conversations).
3. Caching layer for ChatbotPrompts (rarely changes).

Example repository method:
```csharp
public async Task<IntakeConversation> GetByIdAsync(Guid id)
{
  return await _context.IntakeConversations
    .Include(c => c.Turns.OrderBy(t => t.TurnSequence))
    .FirstOrDefaultAsync(c => c.Id == id);
}
```

### Index Strategy

- Appointment_id: Frequent queries by appointment.
- PatientId: Queries for patient history.
- CreatedAt: Time-range queries for analytics.
- Composite index (PatientId, CreatedAt DESC) for recent conversations.

## Testing Priorities

1. **Schema validation**: Verify table structure matches expected schema.
2. **Encryption**: Confirm data encrypted at rest and decrypted correctly.
3. **CRUD operations**: Test create, read, update, delete for conversations and turns.
4. **Queries**: Verify efficient retrieval by appointment_id, patient_id, date range.
5. **Transactions**: Test rollback on failure.
6. **Cascade delete**: Verify turns deleted when conversation deleted.
