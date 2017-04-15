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

POST new patient

GET all patients
GET patient by id

## Patient Records

POST changes to patient record
GET patient record by appointment id
GET all patient records for patient

## Reports

GET all daily reports
GET all monthly reports

## Employees

GET all doctors

## Payments

GET payment by invoice number
POST changes to payment
