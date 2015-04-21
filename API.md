# API
* [Subcribers](https://github.com/OpenToolbox/MuLetter/wiki/api/#subscribers)
* [Posts](https://github.com/OpenToolbox/MuLetter/wiki/api/#posts)
* [Signin](https://github.com/OpenToolbox/MuLetter/wiki/api/#signin)
* [Settings](https://github.com/OpenToolbox/MuLetter/wiki/api/#settings)

<a name="subscribers" id="subscribers"></a>
## /subscribers

### Public
- **Add a subscriber**

  *Request*

      POST  /subscribers/me@domain.com

  *Errors*

  - **409** Already exists

### Admin
- **Get the susbscribers list from *i* to *i+10*, the newest to the oldest**

  if the parameter **i** is empty, it will be set to *0* by default

  *Request*

      GET /subscribers/i

  *Return*

      {
          "data": [
            "kim@gmail.com",
            "sam@outlook.com",
            "seif785@yahoo.com",
            ...
          ]
      }



- **Insert new subscribers**

  *Request*

      POST /subscribers/

  *Parameters*

      {
        "data" : [
          "kim@gmail.com",
          "sam@outlook.com",
          "seif785@yahoo.com",
          ...
        ]
      }


- **Delete a subscriber**

  *Request*

        DELETE /subscribers/subscriber@domain.com

  *Errors*

    - **409** Does not exist
