# ShopRunBack's PrestaShop module

### Legend

Admin: The possessor of the PrestaShop's site

Client: One of the admin's customers

# Hooks

The hooks are code portions the module registers in the PrestaShop site. They are meant to be called at precise events to add an action, like for example for this module synchronizing a product when it has been updated by the admin.

## Products' hooks

When a product is created, updated or deleted, it is synchronized. 

When a product is duplicated, the new one is saved with a new reference on the PrestaShop's database and is then synchronized (to avoid having products with the same reference, which must be unique on ShopRunBack's database).

## Orders' hooks

When an order is created or updated, it is synchronized.

## Display hooks

A section is added to the order details. It displays a link to create a return demand on ShopRunBack's website. If a return demand has already been created for this order, the link simply redirects the client to his return demand on ShopRunBack's website.