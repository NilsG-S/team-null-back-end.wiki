## Appointments

| Method                 | Endpoint                                        | Verb   | Description                                                     |
|------------------------|-------------------------------------------------|--------|-----------------------------------------------------------------|
| createApp              | `/appointments`                                 | POST   | Creates a new appointment                                       |
| modifyApp              | `/appointments/:uid`                            | PUT    | Modifies an existing appointment                                |
| deleteApp              | `/appointments/:uid`                            | DELETE | Deletes an appointment (for cancelation)                        |
| getUncompApps          | `/appointments/uncompleted/:month`              | GET    | Gets uncompleted appointments for a given month                 |
| getAppsByPatient       | `/appointments/patient/:uid`                    | GET    | Gets all appointments for a given patient                       |
| getUncompAppsByPatient | `/appointments/patient/uncompleted/:uid/:month` | GET    | Gets all uncompleted appointments for a given patient and month |
| getUncompAppsByDoctor  | `/appointments/doctor/uncompleted/:uid/:month`  | GET    | Gets all uncompleted appointments for a given doctor and month  |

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
        "appointment_id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
    {
        "appointment_id": number,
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
        "appointment_id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
    {
        "appointment_id": number,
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
        "appointment_id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
    {
        "appointment_id": number,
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
        "appointment_id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
    {
        "appointment_id": number,
        "employee_id": number,
        "patient_id": number,
        "date_time": Date,
        "completed": number,
    },
]
```

## Patients

| Method         | Endpoint         | Verb | Description             |
|----------------|------------------|------|-------------------------|
| createPatient  | `/patients`      | POST | Creates a new patient   |
| getAllPatients | `/patients`      | GET  | Gets all patients       |
| getPatientById | `/patients/:uid` | GET  | Gets a specific patient |

## Patient Records

| Method        | Endpoint        | Verb | Description                                |
|---------------|-----------------|------|--------------------------------------------|
| modifyRecord  | `/records/:uid` | PUT  | Modifies an existing record                |
| getRecordById | `/records/:uid` | GET  | Gets the record for a specific appointment |

Note: There is no API for record creation because the system should create them at the same time as the appointment.

## Reports

| Method               | Endpoint           | Verb | Description              |
|----------------------|--------------------|------|--------------------------|
| getAllDailyReports   | `/reports/daily`   | GET  | Gets all daily reports   |
| getAllMonthlyReports | `/reports/monthly` | GET  | Gets all monthly reports |

## Employees

| Method        | Endpoint             | Verb | Description      |
|---------------|----------------------|------|------------------|
| getAllDoctors | `/employees/doctors` | GET  | Gets all doctors |

## Payments

| Method         | Endpoint         | Verb | Description                               |
|----------------|------------------|------|-------------------------------------------|
| getPaymentById | `/payments/:uid` | GET  | Gets a specific payment by invoice number |
| modifyPayment  | `/payments/:uid` | PUT  | Modifies an existing appointment          |
