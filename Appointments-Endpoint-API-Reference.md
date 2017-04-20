# Appointments

| Method                 | Endpoint                                        | Verb   | Description                                                     |
|------------------------|-------------------------------------------------|--------|-----------------------------------------------------------------|
| createApp              | `/appointments`                                 | POST   | Creates a new appointment                                       |
| modifyApp              | `/appointments/:uid`                            | PUT    | Modifies an existing appointment                                |
| deleteApp              | `/appointments/:uid`                            | DELETE | Deletes an appointment (for cancelation)                        |
| getUncompApps          | `/appointments/uncompleted/:month`              | GET    | Gets uncompleted appointments for a given month                 |
| getAppsByPatient       | `/appointments/patient/:uid`                    | GET    | Gets all appointments for a given patient                       |
| getUncompAppsByPatient | `/appointments/patient/uncompleted/:uid/:month` | GET    | Gets all uncompleted appointments for a given patient and month |
| getUncompAppsByDoctor  | `/appointments/doctor/uncompleted/:uid/:month`  | GET    | Gets all uncompleted appointments for a given doctor and month  |

## More Info

### createApp

**Request:**

```json
{
    "employee_id": number,
    "patient_id": number,
    "date_time": Date,
}
```

**Response:**

STATUS 201 - New appointment UID in the Location header

### modifyApp

**Request:**

```json
{
    "employee_id": number,
    "patient_id": number,
    "date_time": Date,
    "completed": number,
}
```

**Response:**

STATUS 200 - The updated object.

```json
{
    "id": number,
    "employee_id": number,
    "patient_id": number,
    "date_time": Date,
    "completed": number,
}
```

### deleteApp

**Request:**

None, just the UID in the endpoint.

**Response:**

STATUS 204

### getUncompApps

**Request:**

None, just the month in the endpoint.

**Response:**

STATUS 200 - An array with all uncompleted appointments for the month.

```json
[
    {
        "id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
    {
        "id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
]
```

### getAppsByPatient

**Request:**

None, just the UID in the endpoint.

**Response:**

STATUS 200 - An array with all appointments by patient.

```json
[
    {
        "id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
    {
        "id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
]
```

### getUncompAppsByPatient

**Request:**

None, just the month and UID in the endpoint.

**Response:**

STATUS 200 - An array with all uncompleted appointments by patient.

```json
[
    {
        "id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
    {
        "id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
]
```

### getUncompAppsByDoctor

**Request:**

None, just the month and UID in the endpoint.

**Response:**

STATUS 200 - An array with all uncompleted appointments by doctor.

```json
[
    {
        "id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
    {
        "id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
]
```
