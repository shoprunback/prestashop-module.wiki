# ShopRunBack's PrestaShop module

# Hooks

The hooks are code portions the module registers in the PrestaShop site. They are meant to be called at precise events to add an action, like for example for this module synchronizing a product when it has been updated by the admin.

## Products' hooks

When a product is created, updated or deleted, it is synchronized. 

If a product that has been ordered at least once is being deleted, it will not be deleted on ShopRunBack's database and the admin will receive a [notification](https://github.com/shoprunback/prestashop-module/wiki/Logs-&-Notifications) about it. 

When a product or a brand is duplicated or has the same reference or name as another, the linking reference of both products/brands will be their ID on PrestaShop's database (to avoid having products/brands with the same reference, which must be unique on ShopRunBack's database).

## Orders' hooks

When an order is created or updated, it is synchronized.

## Display hooks

A section is added to the order details. It displays a link to create a return demand on ShopRunBack's website. If a return demand has already been created for this order, the link simply redirects the client to his return demand on ShopRunBack's website.