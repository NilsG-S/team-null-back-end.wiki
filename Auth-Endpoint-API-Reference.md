# Auth

| Method | Endpoint | Verb | Description                                                  |
|--------|----------|------|--------------------------------------------------------------|
| login  | `/auth`  | POST | Checks if there is a user with the specified id and password |

## More Info

### login

**Request:**

```json
{
    "id": number,
    "password": String,
}
```

**Response:**

STATUS 200 (SUCCESS) - The employee associated with the id.

```json
{
    "id": number,
    "last_name": String,
    "first_name": String,
    "type": number,
    "associated_id": number,
},
```

STATUS 401 (ERROR)

```json
{},
```
