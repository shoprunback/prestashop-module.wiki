# ShopRunBack's PrestaShop module

### Legend

Admin: The possessor of the PrestaShop's site

Client: One of the admin's customers

# External libraries

Use the ShopRunBack's PHP library. It uses its classes by inheritance. 

# Logs

Most actions of the module are logged and the admin can read them in Advanced Parameters -> Logs.

All the ShopRunBack's logs' messages begin with **[ShopRunBack]**.

# Notifications

If the admin does something that creates an error, a notification is inserted in the `shoprunback_notification` table. The notifications are then displayed on the **ShopRunBack's page** and the admin can mark them as read. 

Notifications marked as read will not be displayed to the admin, but they will still exist in the `shoprunback_notification` table.

When a notification is created, it is also logged so the admin can still see the error. 

Error example: A product that has already been ordered at least once cannot be deleted on ShopRunBack's database, but can be deleted by the client on the PrestaShop's database.