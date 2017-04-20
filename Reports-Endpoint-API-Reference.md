# Reports

| Method               | Endpoint           | Verb | Description              |
|----------------------|--------------------|------|--------------------------|
| getAllDailyReports   | `/reports/daily`   | GET  | Gets all daily reports   |
| getAllMonthlyReports | `/reports/monthly` | GET  | Gets all monthly reports |

## More Info

### getAllDailyReports

**Request:**

None.

**Response:**

STATUS 200 - An array with all daily reports.

```json
[
    {
        "id": number,
        "type": number,
        "doctor_name": String,
        "patient_count": number,
        "total_income": number,
    },
    {
        "id": number,
        "type": number,
        "doctor_name": String,
        "patient_count": number,
        "total_income": number,
    },
]
```

### getAllMonthlyReports

**Request:**

None.

**Response:**

STATUS 200 - An array with all monthly reports.

```json
[
    {
        "id": number,
        "type": number,
        "doctor_name": String,
        "patient_count": number,
        "total_income": number,
    },
    {
        "id": number,
        "type": number,
        "doctor_name": String,
        "patient_count": number,
        "total_income": number,
    },
]
```
