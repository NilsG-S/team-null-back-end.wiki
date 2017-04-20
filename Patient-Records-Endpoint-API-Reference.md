## Patient Records

| Method        | Endpoint        | Verb | Description                                |
|---------------|-----------------|------|--------------------------------------------|
| modifyRecord  | `/records/:uid` | PUT  | Modifies an existing record                |
| getRecordById | `/records/:uid` | GET  | Gets the record for a specific appointment |

Note: There is no API for record creation because the system should create them at the same time as the appointment.
