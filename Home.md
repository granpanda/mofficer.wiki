# Mofficer

Mofficer (for Mail Officer) is a lightweight and small system responsible for one thing and one thing only: send emails. It offers an API that allows other systems to send emails programmatically. We use Mofficer at BlackSip to notify different kind of events.

## Philosophy

We created Mofficer driven by two basic ideas:

1. Minimal configuration.
1. Easy to understand and consume API.

In order to send an email, the least amount of information you need is: the sender information and the email information. That's the only data you need to tell Mofficer and that can be done via API.

## How to use

If you don't have Leiningen installed please install it (1 minute): http://leiningen.org/#install. And then type these 4 steps in your terminal.

Simple!

1. git clone git@github.com:granpanda/mofficer.git
1. cd mofficer/scripts
1. sh build.sh
1. sh start.sh

### How to send an Email?

Create a UserConfig (the sender information).

HTTP Method: POST
URL: http://localhost:9022/mofficer/api/user-configs
Payload: 

    {
        "emailHost": "smtp.gmail.com",
        "emailPort": 587,
        "senderUsername": "username",
        "senderPassword": "password",
        "senderEmail": "username@gmail.com",
        "senderId": "senderId"
    }

Send an email (the email information).

HTTP Method: POST
URL: http://localhost:9022/mofficer/api/emails/senderId
Payload: 

    {
        "senderEmail": "username@gmail.com",
        "recipients": ["qwe@gmail.com", "asd@hotmail.com", "zxc@fb.com"],
        "subject": "Welcome",
        "body": "Welcome to mofficer!"
    }

For the full API docs please follow this link.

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

HTTP Method: POST
URL: http://localhost:9022/mofficer/api/user-configs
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

Status code: 201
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

HTTP Method: GET
URL: http://localhost:9022/mofficer/api/user-configs/senderId

**Response:**

Status code: 200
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

HTTP Method: POST
URL: http://localhost:9022/mofficer/api/emails/senderId
Payload: 

    {
        "senderEmail": "username@gmail.com",
        "recipients": ["qwe@gmail.com", "asd@hotmail.com", "zxc@fb.com"],
        "subject": "Welcome",
        "body": "Welcome to mofficer!"
    }

**Response:**

Status code: 202
Entity: 

    {
        "errorMessage": null,
        "successAnswer": {
            "code": 0,
            "error": "SUCCESS",
            "message": "messages sent"
        }
    }
