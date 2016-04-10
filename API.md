## Public
### Add a new subscriber

**Request**

    POST  /new

**Parameters**

    {
      "email": "user@domail.com"
    }

**Errors**

**409** Already exists


## Signed

Required key for each request signed, it must match with the key in config.js

    {
      "key": "mykey"
    }


### Export the subscribers list

**Request**

    POST /export

**Return**

    {
       "export": "kim@gmail.com\nsam@outlook.com\nseif785@yahoo.com\n..."
    }

### Import new subscribers

It will remove all subscribers older than the last export date

**Request**

      POST /import

**Parameters**

    {
      "import":  "kim@gmail.com\nsam@outlook.com\nseif785@yahoo.com\n..."
    }


### Delete all subscribers

**Request**

    POST /empty

**Return**

    {
      "deleted": numberDeleted
    }


## Errors
**Return**

    {
      "data": {
        "code": CodeError,
        "message": message
      }
    }

**StatusCode / Code**

**401** UnauthorizedError

**404** NotFoundError

**409** ConflictError
