# ShopRunBack's PrestaShop module

When the client is on the modules management page and clicks on the "Configure" button for the ShopRunBack's module, he is redirected to the ShopRunBack's page's configuration tab.

# Configuration tab

The admin can set his ShopRunBack's API token on this page. It is mandatory to do almost all ShopRunBack's API calls. If you have a ShopRunBack account, you can find it [here](https://dashboard.shoprunback.com/fr/tokens).

When the admin sets his token, we check if this token exists. If it is a valid token, we make an API call to set the [webhook](https://github.com/shoprunback/prestashop-module/wiki/Elements#returns) URL to the admin's ShopRunBack's account in order to manage the [returns'](https://github.com/shoprunback/prestashop-module/wiki/Elements#returns) changes from ShopRunBack.

While a token is not set, a link redirecting the admin to the ShopRunBack's dashboard is displayed. 

While a token is set, the admin can export the last 100 logs of the module and switch its environment. By default, the environment is the Sandbox. 

If the admin switches environment or changes its token, the [3 ShopRunBack's tables](https://github.com/shoprunback/prestashop-module/wiki/Installation-&-Uninstallation) are reset. 