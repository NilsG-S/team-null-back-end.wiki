# Patient Records

| Method        | Endpoint        | Verb | Description                                |
|---------------|-----------------|------|--------------------------------------------|
| modifyRecord  | `/records/:uid` | PUT  | Modifies an existing record                |
| getRecordById | `/records/:uid` | GET  | Gets the record for a specific appointment |

Note: There is no API for record creation because the system should create them at the same time as the appointment.

## More Info

### modifyRecord

**Request:**

```json
{
    "weight": number,
    "height": number,
    "blood_pressure": number,
    "visit_reason": String,
    "treatment_content": String,
    "prescription": String,
}
```

**Response:**

STATUS 200 - The updated record.

```json
{
    "appointment_id": number,
    "weight": number,
    "height": number,
    "blood_pressure": number,
    "visit_reason": String,
    "treatment_content": String,
    "prescription": String,
}
```

### getRecordById

**Request:**

None, just the UID in the endpoint.

**Response:**

STATUS 200 - The record associated with the UID.

```json
{
    "patient_id": number,
    "last_name": String,
    "first_name": String,
    "address": String,
    "phone_number": String,
    "email": String,
    "ssn": String,
    "insurance_provider": String,
}
```
