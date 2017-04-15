## Appointments

| Method                   | Endpoint                                | Verb   | Description                                                     |
|--------------------------|-----------------------------------------|--------|-----------------------------------------------------------------|
| createApp        | `/appointments`                         | POST   | Creates a new appointment                                       |
| modifyApp        | `/appointments/:uid`                    | PUT    | Modifies an existing appointment                                |
| deleteApp        | `/appointments/:uid`                    | DELETE | Deletes an appointment (for cancelation)                        |
| getAllApps       | `/appointments`                         | GET    | Gets all appointments                                           |
| getAppsByPatient | `/appointments/patient/:uid`                    | GET    | Gets all appointments for a given patient                       |
| getUncompAppsByPatient    | `/appointments/patient/uncompleted/:uid/:month` | GET    | Gets all uncompleted appointments for a given patient and month |
| getUncompAppsByDoctor     | `/appointments/doctor/uncompleted/:uid/:month` | GET    | Gets all uncompleted appointments for a given doctor and month  |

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

## Reports

GET all daily reports
GET all monthly reports

## Employees

GET all doctors

## Payments

GET payment by invoice number
POST changes to payment
