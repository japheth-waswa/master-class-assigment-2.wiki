## Introduction

This API endpoint creates and destroys tokens that consequently manage user sessions.
Before using this endpoint atleast one user must have been created.

## 1. Endpoint

```tokens``` (Endpoint)

```POST``` (Method)

Creates a token for a user session.
   
**Headers**

```NONE```

**Required parameters**

```email```

```password```

**Optional parameters**

```NONE```

**Request success**

Status code : ```200```

```javascript
{
    "id": "v7atgcafpz2ohu0cmkmr",
    "email": "johndoe@example.com",
    "expires": 1544163852970
}
```

```id``` Represents the token id and will be set in headers to access restricted resources.

```expires``` Represents unix timestamp during  which the token is valid.


## 2. Endpoint

```tokens``` (Endpoint)

```GET``` (Method)

Gets a specific token

**Headers**

```NONE```

**Required Parameters**

```id``` This is the token id created in ```Endpoint 1 above```

**Optinal Parameters**

```NONE```

**Request Success**

Status Code: ```200```

```javascript
{
    "id": "v7atgcafpz2ohu0cmkmr",
    "email": "johndoe@example.com",
    "expires": 1544163852970
}
```


## 3. Endpoint

```tokens``` (Endpoint)

```PUT``` (Method)

Extends the time that a token is valid or refreshes a token

**Headers**

```NONE```

**Required Parameters**

```id``` Token id created in ```Endpoint 1 above```

```extend``` with a boolean value of ```true```

**Optional Parameters**

```NONE```

**Request Success**

Status Code: ```200```

```javascript
{}
```


## 4. Endpoint

```tokens``` (Endpoint)

```DELETE``` (Method)

Destroys user token which consequently destroys a user session

**Headers**

```NONE```

**Required Parameters**

```id``` Token id created in ```Endpoint 1 above```

**Optional Parameters**

```NONE```

**Request Success**

Status Code: ```200```

```javascript
{
    "Message": "successfuly deleted"
}
```

[Next Users](Users)
