## Introduction

This API Endpoint creates,updates and deletes system users.

## 1. Endpoint

```users``` (Endpoint)

```POst``` (Method)

Creates a user

**Headers**
```NONE```

**Required Parameters**

```email``` eg ```johndoe@example.com```

```name``` eg ```John Doe```

```street``` eg ```Kingstone Road```

```password``` eg ```1234```

**Optional Parameters**

```NONE```

**Request success**

Status code : ```200```

```javascript
{
    "Message": "User successfuly created."
}
```


## 2. Endpoint

```users``` (Endpoint)

```GET``` (Method)

Gets a specific user's details.

**Headers**

```token``` Please refer [here](Tokens)  on how to create a token

**Required Parameters**

```email```
 
**Optional Parameters**

```NONE```

**Request success**

Status code : ```200```

```javascript
{
    "email": "johndoe@example.com",
    "name": "John Doe",
    "street": "Kingstone Road"
}
```


## 3. Endpoint

```users``` (Endpoint)

```PUT``` (Method)

Updates user details

**Headers**

```token``` Please refer [here](Tokens)  on how to create a token

**Required Parameters**

```email```

**Optional Parameters**

```name```

```street```

**Request success**

Status code : ```200```

```javascript
{
    "Message": "successfuly updated the user"
}
```


## 4. Endpoint

```users``` (Endpoint)

```delete``` (Method)

Deletes a user

**Headers**

```token``` Please refer [here](Tokens)  on how to create a token

**Required Parameters**

```email```

**Optional Parameters**

```NONE```

**Request success**

Status code: ```200```

```javascript
{}
```


[Next Menus](Menus)
