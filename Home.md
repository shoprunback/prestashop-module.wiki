# ShopRunBack's PrestaShop module

### Legend

Admin: The possessor of the PrestaShop's site

Client: One of the admin's customers

# External libraries

Use the ShopRunBack's PHP library. It uses its classes by inheritance. 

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