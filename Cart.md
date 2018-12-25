## Introduction

This API Endpoint creates,update and deletes a cart and cart items

## 1. Endpoint

```cart``` (Endpoint)

```POST``` (Method)

Adds or increments item in cart.

**Headers**

```token``` Please refer [here](Tokens)  on how to create a token

**Required Parameters**

```email```

```productId```

**Optional Parameters**

```cartId```

**NOTE** if ```cartId is provided``` the quantity of the product will increment if it 

already exists in the cart,otherwise it will be added to the cart. 

**Request success**

Status code : ```200```

```javascript
{
    "Message": "Item added to cart successfuly",
    "cartId": "johndoe@example_com_1544433177739",
    "cartItems": {
        "3-4-5-1-2": {
            "product": {
                "productid": "3-4-5-1-2",
                "productname": "Grandma Slice Pizza",
                "price": 100,
                "currency": "kes"
            },
            "quantity": 1
        },
        "1-2-3-4-5": {
            "product": {
                "productid": "1-2-3-4-5",
                "productname": "French Bed Pizza",
                "price": 300,
                "currency": "kes"
            },
            "quantity": 2
        }
    }
}
```


## 2. Endpoint

```cart``` (Endpoint)

```PUT``` (Method)

Increments quantity of item in cart or deletes an item from the cart.

**Headers**

```token``` Please refer [here](Tokens)  on how to create a token

**Required Parameters**

```email```

```productId```

```cartId```

```quantity```

**NOTE** if ```quantity is set to 0``` the item will be removed from the cart

**Optional Parameters**

```NONE```

**Request Success**

Status code: ```200```

```javascript
{
    "Message": "Item added to cart successfuly",
    "cartId": "johndoe@example_com_1544433177739",
    "cartItems": {
        "3-4-5-1-2": {
            "product": {
                "productid": "3-4-5-1-2",
                "productname": "Grandma Slice Pizza",
                "price": 100,
                "currency": "kes"
            },
            "quantity": 30
        },
        "1-2-3-4-5": {
            "product": {
                "productid": "1-2-3-4-5",
                "productname": "French Bed Pizza",
                "price": 300,
                "currency": "kes"
            },
            "quantity": 230
        }
    }
}
```


## 3. Enpoint

```cart``` (Endpoint)

```GET``` (Method)

Gets all items in a specified cart.

**Headers**

```token``` Please refer [here](Tokens)  on how to create a token

**Required Parameters**

```email```

```cartId```

**Optional Parameters**

```NONE```

**Request success**

Status code: ```200```

```javascript
{
    "3-4-5-1-2": {
        "product": {
            "productid": "3-4-5-1-2",
            "productname": "Grandma Slice Pizza",
            "price": 100,
            "currency": "kes"
        },
        "quantity": 3
    },
    "1-2-3-4-5": {
        "product": {
            "productid": "1-2-3-4-5",
            "productname": "French Bed Pizza",
            "price": 300,
            "currency": "kes"
        },
        "quantity": 2
    }
}
```


## 4. Enpoint

```cart``` (Endpoint)

```delete``` (Method)

Deletes a cart and all its contents

**Headers**

```token``` Please refer [here](Tokens)  on how to create a token

**Required Parameters**

```email```

```cartId```

**Optional Parameters**

```NONE```

**Request success**

Status code: ```200```

```javascript
{}
```


[Next Checkout](Checkout)
