# ShopRunBack's PrestaShop module

When the client is on the modules management page and clicks on the "Configure" button for the ShopRunBack's module, he is redirected to the ShopRunBack's page's configuration tab.

# Configuration tab

The admin can set his ShopRunBack's API token. On set, it does an API call to set the [webhook](https://github.com/shoprunback/prestashop-module/wiki/Elements#returns) URL to the admin's ShopRunBack's account in order to manage the [returns](https://github.com/shoprunback/prestashop-module/wiki/Elements#returns)' changes from ShopRunBack.

If it is not set, a link redirecting the admin to the ShopRunBack's dashboard is displayed. 

If it is set, the admin can now export the last 100 logs of the module and switch its environment (by default, the environment is Sandbox). 

If the admin switches environment or changes its token, the [3 ShopRunBack's tables](https://github.com/shoprunback/prestashop-module/wiki/Installation-&-Uninstallation) are reset. 