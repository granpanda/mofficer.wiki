# API

Our API is divided in two resources: UserConfig (the sender information) and EmailInfo (the email information).

## UserConfig

The following is the UserConfig resource represented as JSON:

    {
        "emailHost": "smtp.gmail.com",
        "emailPort": 587,
        "senderUsername": "username",
        "senderPassword": "password",
        "senderEmail": "username@gmail.com",
        "senderId": "username"
    }

We can execute two operations over the resource UserConfig: 

### 1. Create UserConfig

**Request:**

HTTP Method: POST <br>
URL: http://localhost:9022/mofficer/api/user-configs <br>
Payload: 

    {
        "emailHost": "smtp.gmail.com",
        "emailPort": 587,
        "senderUsername": "username",
        "senderPassword": "password",
        "senderEmail": "username@gmail.com",
        "senderId": "senderId"
    }

**Response:**

Status code: 201 <br>
Entity: 

    {
        "emailHost": "smtp.gmail.com",
        "emailPort": 587,
        "senderUsername": "username",
        "senderPassword": "password",
        "senderEmail": "username@gmail.com",
        "senderId": "senderId"
    }

### 2. Get UserConfig by sender username

**Request:**

HTTP Method: GET <br>
URL: http://localhost:9022/mofficer/api/user-configs/senderId

**Response:**

Status code: 200 <br>
Entity: 

     {
            "emailHost": "smtp.gmail.com",
            "emailPort": 587,
            "senderUsername": "username",
            "senderPassword": "password",
            "senderEmail": "username@gmail.com",
            "senderId": "senderId"
        }

## EmailInfo

The following is the EmailInfo resource represented as JSON:

    {
        "senderEmail": "username@gmail.com",
        "recipients": ["qwe@gmail.com", "asd@hotmail.com", "zxc@fb.com"],
        "subject": "Welcome",
        "body": "Welcome to mofficer!"
    }

We can execute two operations over the resource EmailInfo: 

### 1. Send an email

**Request:**

HTTP Method: POST <br>
URL: http://localhost:9022/mofficer/api/emails/senderId <br>
Payload: 

    {
        "senderEmail": "username@gmail.com",
        "recipients": ["qwe@gmail.com", "asd@hotmail.com", "zxc@fb.com"],
        "subject": "Welcome",
        "body": "Welcome to mofficer!"
    }

**Response:**

Status code: 202 <br>
Entity: 

    {
        "errorMessage": null,
        "successAnswer": {
            "code": 0,
            "error": "SUCCESS",
            "message": "messages sent"
        }
    }
