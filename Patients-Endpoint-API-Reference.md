# Patients

| Method         | Endpoint         | Verb | Description             |
|----------------|------------------|------|-------------------------|
| createPatient  | `/patients`      | POST | Creates a new patient   |
| getAllPatients | `/patients`      | GET  | Gets all patients       |
| getPatientById | `/patients/:uid` | GET  | Gets a specific patient |

## More Info

### createPatient

**Request:**

```json
{
    "last_name": String,
    "first_name": String,
    "address": String,
    "phone_number": String,
    "email": String,
    "ssn": String,
    "insurance_provider": String,
}
```

**Response:**

STATUS 201 - New patient UID in the Location header.

### getAllPatients

**Request:**

None.

**Response:**

STATUS 200 - An array with all patients.

```json
[
    {
        "patient_id": number,
        "last_name": String,
        "first_name": String,
        "address": String,
        "phone_number": String,
        "email": String,
        "ssn": String,
        "insurance_provider": String,
    },
    {
        "patient_id": number,
        "last_name": String,
        "first_name": String,
        "address": String,
        "phone_number": String,
        "email": String,
        "ssn": String,
        "insurance_provider": String,
    },
]
```

### getPatientById

**Request:**

None, just the UID in the endpoint.

**Response:**

STATUS 200 - The patient associated with the UID.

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
