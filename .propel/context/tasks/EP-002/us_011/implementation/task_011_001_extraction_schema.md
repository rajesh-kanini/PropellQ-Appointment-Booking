# Task 011_001 Implementation: Structured Extraction Schema

## Extraction Payload

```json
{
  "chief_complaint": {
    "summary": "string",
    "onset": "string",
    "severity": "string",
    "associated_symptoms": ["string"],
    "confidence": 0.0
  },
  "medical_history": {
    "conditions": ["string"],
    "surgeries": ["string"],
    "confidence": 0.0
  },
  "medications": {
    "items": [
      {
        "name": "string",
        "dose": "string",
        "frequency": "string"
      }
    ],
    "confidence": 0.0
  },
  "allergies": {
    "items": [
      {
        "substance": "string",
        "reaction": "string",
        "severity": "string"
      }
    ],
    "confidence": 0.0
  },
  "insurance_info": {
    "payer": "string",
    "member_id": "string",
    "group_number": "string",
    "confidence": 0.0
  }
}
```

## Confidence Rules

- Confidence range per section: 0.0 to 1.0
- Minimum auto-accept threshold: 0.70
- Values below threshold require clarification or manual review

## Update Semantics

- Partial update allowed per section.
- New section values merge into latest extraction snapshot.
- Null or empty values do not overwrite confirmed high-confidence values.

## Audit Requirements

- Save extraction snapshot version per turn.
- Store who and when confirmed final intake values.
