## Introduction

This API Endpoint creates,update and deletes a cart and cart items

## 1. Endpoint

```cart``` (Endpoint)

```POST``` (Method)

Gets a specific user's details.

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

