## Public Requests - JSON REST
### Add a subscriber

**Request**

    POST  /subscribers/someone@domain.com

**Errors**

**409** Already exists

### Sign Up / Log In Step 1 - Email

**Request**

    GET /signin/me@domain.com

**Errors**

**409** Already signed in

### Sign Up / Log In Step 2 - Password

**Request**

    POST  /signin

**Parameters**

    {
      "email": me@domain.com,
      "pwd": password
    }


**Return**

    {
      "data": {
        "session": {
          "id": hash
          "expires": timeExpirationDate
        }
      }
    }


**Errors**

**409** Wrong email or password



## Auth Requests - JSON WebSockets

### Get susbscribers
From **i** to **i+10**, the newest to the oldest. If the parameter **i** is empty, it will be set to **0** by default.

**Request**

    GET /subscribers/i

To search a specific email, **i** is required

    GET /subscribers/subscriber@domain.com/i

**Return**

    {
          "data": [
            "kim@gmail.com",
            "sam@outlook.com",
            "seif785@yahoo.com",
            ...
          ]
    }

### Export the susbscribers list

**Request**

    GET /subscribers/export

**Return**

subscribers.txt

    kim@gmail.com
    sam@outlook.com
    seif785@yahoo.com
    ...

### Insert new subscribers

**Request**

      POST /subscribers/

**Parameters**

      {
        "subscribers" : [
          "kim@gmail.com",
          "sam@outlook.com",
          "seif785@yahoo.com",
          ...
        ]
      }


### Delete a subscriber

**Request**

      DELETE /subscribers/subscriber@domain.com

**Errors**

**409** Does not exist


## Errors
**Return**

    {
      "statusCode": statusCode, // Only for JSON WebSockets
      "data": {
        "code": CodeError,
        "message": message
      }
    }

**StatusCode / Code**

**401** UnauthorizedError

**404** NotFoundError

**409** ConflictError
