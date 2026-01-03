# Online Shop
## Project Structure
The system consists of the following main classes:\
```Product```\
```Item```\
```ItemCart```\
```ShoppingCart```\
```Customer```\
```Seller```\
```Shop```\
Each class represents a real-world concept in an online shop.
# Class Descriptions
## Product
Represents a product available in the shop.\
Properties:
|Name|Type|Descriptions|
|----|----|------------|
|```name```|str|Name of the product|
|```descriptions```|str|Description of the product|
|```product_ID```|int|Unique identifier of the product|

Method:
|name|descriptions|
|----|------------|
|```__init__```|Initializes product information|
|```_str__```|Returns product information as string|
## Item
Represents a sellable item with quantity and price.\
Properties:
|Name|Type|Descriptions|
|----|----|------------|
|```products```|Product|Reference to a Product|
|```count```|int|Quantity of the product|
|```price```|float|Price per unit|

Method:
|name|descriptions|
|----|------------|
|```__init__```|Initializes item data|
|```__str__```|Returns item details as string|
## ItemCart(inherits from Item)
Represents an item inside a shopping cart,linked to a seller.\
Properties:
|Name|Type|Descriptions|
|----|----|------------|
|```products```|Product|Inherited from Item|
|```count```|int|Inherited from Item|
|```price```|float|Inherited from Item|
|```seller```|Seller|Seller of the product|
- Notes:
This class demonstrates inheritance from the Item class.

Method:
|name|descriptions|
|----|------------|
|```__init__```|Initializes cart item|
|```__str__```|Returns cart item information|
## ShoppingCart
Represents a shopping cart containing multiple items.\
Properties:
|Name|Type|Descriptions|
|----|----|------------|
|```items```|list[ItemCart]|List of items in the cart|
|```date```|str|Date of the shopping cart creation|

Method:
|name|descriptions|
|----|------------|
|```__init__```|Initializes shopping cart|
|```__str__```|Returns cart information|
## Customer
Represents a customer of the shop.\
Properties:
|Name|Type|Descriptions|
|----|----|------------|
|```name```|str|Customer name|
|```username```|str|Customer username|
|```phone_number```|int|Phone number|
|```E_mail_address```|str|Phone number|
|```favorite_list```|list[Product]|List of favorite products|
|```cart```|ShoppingCart|Current shopping cart|
|history|list[ShoppingCart]|Purchase history|

Method:
|name|descriptions|
|----|------------|
|```__init__```|Initializes customer information|
|```__str__```|Returns customer information|
## Seller
Represents a seller in the shop.\
Properties:
|Name|Type|Descriptions|
|----|----|------------|
|```name```|str|Seller name|
|```username```|str|Seller username|
|```phone_number```|int|Phone number|
|```E_mail_address```|str|Email address|
|```items```|list[Item]|List of items sold by the seller|

Method:
|name|descriptions|
|----|------------|
|```__init__```|Initializes seller information|
|```__str__```|Returns seller information as string|
## Shop
Represents the main shop system.\
Properties:
|Name|Type|Descriptions|
|----|----|------------|
|```customers```|list[Customer]|registered customers|
|```sellers```|list[Seller]|registered sellers|
|```products```|list[Product]|available products|

Method:
|name|descriptions|
|----|------------|
|```__init__```|Initializes shop system|
|```__str__```|Returns shop information|