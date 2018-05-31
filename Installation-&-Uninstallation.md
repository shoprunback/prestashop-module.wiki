# ShopRunBack's PrestaShop module

# On installation

3 tables are created on the admin's server (all preceded by the admin's PrestaShop's _DB_PREFIX_): 
* `shoprunback_mapper`: Links the synchronized data in PrestaShop's database to the ShopRunBack's database.
* `shoprunback_notification`: Logs error messages we cannot display directly to the admin, so we can display them on the **ShopRunBack's page**.
* `shoprunback_shipbacks`: Represents the return demands' asked by the clients. 

To run queries faster in the `shoprunback_mapper`, we create an index using the `id_item` and the `type`.

A tab is added in PrestaShop's menu. 
This tab navigates to the **ShopRunBack's page** containing 5 tabs: 1 for each element the admin can manage and 1 for the module's configuration. 

When the client is on the modules management and clicks on "Configure" on the ShopRunBack's module, he is redirected to the ShopRunBack's page's configuration tab.

By security, the admin's ShopRunBack's API token is deleted and the environment is set to the sandbox to avoid editing the admin's data directly. 

The admin's token is registered in the PrestaShop's Configuration table.

# On uninstallation

The 3 tables **and their data** are deleted. 

The ShopRunBack's tab in the menu and all the [hooks](https://github.com/shoprunback/prestashop-module/wiki/Hooks) are removed. 

The admin's ShopRunBack's API token is deleted from PrestaShop's Configuration table.