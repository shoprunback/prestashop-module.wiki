# ShopRunBack's PrestaShop module

### Legend

Admin: The possessor of the PrestaShop's site

Client: One of the admin's customers

# External libraries

Use the ShopRunBack's PHP library. It uses its classes by inheritance. 

# Configuration tab

The admin can set his ShopRunBack's API token. On set, it sets the webhook to the admin's ShopRunBack's account.

If it is not set, a link redirecting the admin to the ShopRunBack's dashboard is displayed. 

If it is set, the admin can now export the last 100 logs of the module and switch its environment (by default, the environment is Sandbox). 

If the admin switches environment or changes its token, the 3 ShopRunBack's tables are reset. 

# Elements

The elements the admin can manage are: 
* **Brands** (called manufacturers in PrestaShop)
* **Products**
* **Orders**
* **Returns** (can also be called shipbacks)

They each have their own tab on the **ShopRunBack's page**.

Those products must be synchronized by the admin. Synchronizing an Element means giving this Element's infos to the ShopRunBack's database in order to have the same updated data on both sides. 

When an element is synchronized, its nested elements are also synchronized just before synchronizing the parent element. (ex: when synchronizing a product, its brand is synchronized, then the product itself is synchronized)

## Synchronizable elements

The Brands, Products and Orders can be synchronized at any time by the admin. To be recognized, they have a reference used to be identified in both databases. 

* **Brand** uses its name with "-" instead of spaces as linking reference. 
* **Product** uses as linking reference its own attribute reference with "-" instead of spaces as reference if it is set and unique. If it is not set, it uses its name with "-" instead of spaces. If the one chosen isn't unique, then the reference will be the product's ID on PrestaShop's database. 
* **Order** uses its order number as linking reference.

The admin can synchronize them one by one, or all at once, or all the not synchronized yet at once.

A synchronized element has a row concerning him in the `shoprunback_mapper` table. This row contains the element's ID on ShopRunBack's database, the element's ID on PrestaShop's database, the type of the element and its last synchronization date.

A synchronized element shows its last synchronization's date and has an external link the admin can click on to see the Element on the ShopRunBack's dashboard. 

## Returns

The returns are the return request made by the clients. 

The link to create them is in the order's details. When a client clicks on it, a warning is displayed to tell him he will be redirected to the ShopRunBack's website to fill its return demand. He can refuse or accept to be redirected. The shipback is then created by an asynchronous query (we need the shipback's public URL to redirect the client, and to have it, we need the shipback to be created), and we redirect the client to the appropriate ShopRunBack's web form. 

The returns can only be edited by the module itself, not the admin. It is done thanks to a webhook system. 

The webhook's URL is automatically set in the admin's ShopRunBack's account when the admin sets his token in the module's Configuration page. 

# Hooks

The hooks are code portions the module registers in the PrestaShop site. They are meant to be called at precise events to add an action, like for example for this module synchronizing a product when it has been updated by the admin.

## Products' hooks

When a product is created, updated or deleted, it is synchronized. 

When a product is duplicated, the new one is saved with a new reference on the PrestaShop's database and is then synchronized (to avoid having products with the same reference, which must be unique on ShopRunBack's database).

## Orders' hooks

When an order is created or updated, it is synchronized.

## Display hooks

A section is added to the order details. It displays a link to create a return demand on ShopRunBack's website. If a return demand has already been created for this order, the link simply redirects the client to his return demand on ShopRunBack's website.

# Logs

Most actions of the module are logged and the admin can read them in Advanced Parameters -> Logs.

All the ShopRunBack's logs' messages begin with **[ShopRunBack]**.

# Notifications

If the admin does something that creates an error, a notification is inserted in the `shoprunback_notification` table. The notifications are then displayed on the **ShopRunBack's page** and the admin can mark them as read. 

Notifications marked as read will not be displayed to the admin, but they will still exist in the `shoprunback_notification` table.

When a notification is created, it is also logged so the admin can still see the error. 

Error example: A product that has already been ordered at least once cannot be deleted on ShopRunBack's database, but can be deleted by the client on the PrestaShop's database.