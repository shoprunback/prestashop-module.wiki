# ShopRunBack's PrestaShop module

# Elements

The elements the admin can manage are: 
* **Brands** (called manufacturers in PrestaShop)
* **Products**
* **Orders**
* **Returns** (can also be called shipbacks)

They each have their own tab on the **ShopRunBack's page**.

Those products must be synchronized by the admin. Synchronizing an Element means giving this Element's infos to the ShopRunBack's database in order to have the same updated data on both sides. 

When an element is synchronized, its nested elements are also synchronized just before synchronizing the parent element. (ex: when synchronizing a product, its brand is synchronized, then the product itself is synchronized)

To see which elements have automatic synchronizations, please read the [Hooks](https://github.com/shoprunback/prestashop-module/wiki/Hooks) section.

## Synchronizable elements

The Brands, Products and Orders can be synchronized at any time by the admin. To be recognized, they have a reference used to be identified in both databases. 

* **Brand** uses its name with "-" instead of spaces as linking reference. 
* **Product** uses as linking reference its own attribute reference with "-" instead of spaces if it is set and unique. If it is not set, the linking reference will be the product's name with "-" instead of spaces. If the chosen attribute isn't unique, then the linking reference will be the product's ID on PrestaShop's database. 
* **Order** uses its order number as linking reference.

The admin can synchronize them one by one, or all at once, or all the not synchronized yet at once.

A synchronized element has a row concerning him in the `shoprunback_mapper` table. This row contains the element's ID on ShopRunBack's database, the element's ID on PrestaShop's database, the type of the element and its last synchronization date.

A synchronized element shows its last synchronization's date and has an external link the admin can click on to see the Element on the ShopRunBack's dashboard. 

## Returns

The returns are the return request made by the clients. 

The link to create them is in the order's details on the front-office. When a client clicks on it, a warning is displayed to tell him he will be redirected to the ShopRunBack's website to fill its return demand. He can refuse or accept to be redirected. The shipback is then created by an asynchronous query (we need the shipback's ID to redirect the client, and to have it, we need the shipback to be created), and we redirect the client to the ShopRunBack's web form. 

The returns can only be edited by the module itself, not the admin. It is done thanks to a webhook system. 

The webhook's URL is automatically set in the admin's ShopRunBack's account when the admin sets his token in the module's Configuration page. 