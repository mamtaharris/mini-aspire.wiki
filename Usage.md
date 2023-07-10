## Welcome to the mini-aspire wiki!

### Login
* Generates a jwt token that is valid for 2 hours 
* The login role can either be of USER or ADMIN. 
* A user token is required as authentication for the remaining APIs. Whereas, an admin token is required to APPROVE a loan.

POST: /v1/login

Request:
```
{
    "username": "Aspire",
    "password": "Aspire123"
}
```

Response:
```
{
    "token": "jwt_token"
}
```

### Create Loan

POST: /v1/loan

Request:
```
{
   "amount": 100,
   "term": 2
}
```

Response:
```
{
    "loan_id": 7,
    "amount": 100,
    "term": 2,
    "repayments": [
        {
            "repayment_id": 19,
            "amount": 50,
            "status": "PENDING"
        },
        {
            "repayment_id": 20,
            "amount": 50,
            "status": "PENDING"
        }
    ],
    "status": "PENDING"
}
```

### Approve Loan

PUT: /v1/loan/:id

Request:
```
{
    "status": "APPROVED"
}
```

Response:
```
{
    "loan_id": 7,
    "amount": 100,
    "term": 2,
    "repayments": [
        {
            "repayment_id": 19,
            "amount": 50,
            "status": "PENDING"
        },
        {
            "repayment_id": 20,
            "amount": 50,
            "status": "PENDING"
        }
    ],
    "status": "APPROVED"
}
```


### Retrieve Loan

GET: /v1/loan/:id

Request:
```
{
    "status": "APPROVED"
}
```

Response:
```
{
    "loan_id": 7,
    "amount": 100,
    "term": 2,
    "repayments": [
        {
            "repayment_id": 19,
            "amount": 50,
            "status": "PENDING"
        },
        {
            "repayment_id": 20,
            "amount": 50,
            "status": "PENDING"
        }
    ],
    "status": "APPROVED"
}
```


### Repay Loan

POST: /v1/loan/:id/repay/:id

Request:
```
{
    "amount": 50
}
```

Response:
```
{
    "loan_id": 7,
    "amount": 100,
    "term": 2,
    "repayments": [
        {
            "repayment_id": 19,
            "amount": 50,
            "status": "PAID"
        },
        {
            "repayment_id": 20,
            "amount": 50,
            "status": "PENDING"
        }
    ],
    "status": "APPROVED"
}
```
```
{
    "loan_id": 7,
    "amount": 100,
    "term": 2,
    "repayments": [
        {
            "repayment_id": 19,
            "amount": 50,
            "status": "PAID"
        },
        {
            "repayment_id": 20,
            "amount": 50,
            "status": "PAID"
        }
    ],
    "status": "PAID"
}
```