# Employees

| Method        | Endpoint             | Verb | Description      |
|---------------|----------------------|------|------------------|
| getAllDoctors | `/employees/doctors` | GET  | Gets all doctors |

## More Info

### getAllDoctors

**Request:**

None.

**Response:**

STATUS 200 - An array with all doctors.

```json
[
    {
        "employee_id": number,
        "last_name": String,
        "first_name": String,
        "type": number,
        "associated_id": number,
    },
    {
        "employee_id": number,
        "last_name": String,
        "first_name": String,
        "type": number,
        "associated_id": number,
    },
]
```
