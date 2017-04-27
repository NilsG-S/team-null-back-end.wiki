# Payments

| Method          | Endpoint                     | Verb | Description                               |
|-----------------|------------------------------|------|-------------------------------------------|
| getPaymentById  | `/payments/:uid`             | GET  | Gets a specific payment by invoice number |
| getPaymentByApp | `/payments/appointment/:uid` | GET  | Gets a specific payment by appointment ID |
| modifyCopay     | `/payments/copay/:uid`     | PUT  | Modifies an existing appointment          |
| modifyInvoice   | `/payments/invoice/:uid`     | PUT  | Modifies an existing appointment          |

## More Info

### getPaymentById

**Request:**

None, just the UID in the endpoint.

**Response:**

STATUS 200 - The payment associated with the UID.

```json
{
    "id": number,
    "appointment_id": number,
    "amount": number,
    "method": number,
    "type": number,
    "date_paid": DateTime,
    "reference_number": number,
}
```

### getPaymentByApp

**Request:**

None, just the appointment ID in the endpoint.

**Response:**

STATUS 200 - The payment associated with the appointment ID.

```json
{
    "id": number,
    "appointment_id": number,
    "amount": number,
    "method": number,
    "type": number,
    "date_paid": DateTime,
    "reference_number": number,
}
```

### modifyCopay

**Request:**

```json
{
    "payment_method": number,
}
```

**Response:**

STATUS 200 - The updated payment.

```json
{
    "id": number,
    "appointment_id": number,
    "amount": number,
    "method": number,
    "type": number,
    "date_paid": DateTime,
    "reference_number": number,
}
```

### modifyInvoice

**Request:**

```json
{
    "payment_method": number,
}
```

**Response:**

STATUS 200 - The updated payment.

```json
{
    "id": number,
    "appointment_id": number,
    "amount": number,
    "method": number,
    "type": number,
    "date_paid": DateTime,
    "reference_number": number,
}
```
