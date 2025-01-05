_Edit Orders_ is easy to use; the interface looks similar to the _Customers->Orders_ processing that is built into Zen Cart. Once the plugin is installed, navigate to _Customers->Orders_ and click the "edit" button to view the editable details of the order.

Starting with v4.3.0 of _EO_, a checkbox input ("Reset totals prior to update?") appears next to the upper **update** button. Its default value is controlled by _Configuration->Edit Orders->Reset Totals on Update — Default_. If an order includes order-total modules (like _Group Pricing_) that affect both the order's total and tax values, you might need to tick that box to have _EO_ correctly calculate any updated order.

**Note:** We do not recommend clicking "edit" on completed orders. When you edit an order, **all** order-totals are recalculated including tax, sub-total and total. Editing a completed order may result in undesired changes!

## Change an Address
Once you've opened an order for editing, you can edit the customer, billing and/or shipping addresses as needed:

1.  You must enter a valid country name (and state) registered in the store's Zen Cart database. Failure to do so may result in incorrect calculation of taxes and order totals, warnings in the Zen Cart debug logs or potentially more serious errors resulting in the display of a "blank page" or the inability to correctly load or edit the order.
2.  Edit the phone number associated with the order as needed.
3.  Edit the payment method as needed. If you edit the "CC number" associated with the order, _EO_ will sanitize that value in the database, removing portions of the value for PCI compliance.
4.  To save the changes, click the "update" button.
![image](https://github.com/lat9/edit_orders/assets/2685585/b2c2e7e8-3a58-4714-b515-8e09e8664069)

## Add a Product
To add a product to the order, start by clicking the "Add Products" button near the center of the page and

1.  Narrow down the list of products by either selecting a category from the list or entering a search term and pressing the "enter" key on your keyboard.
2.  Choose a product from the list.
3.  Choose any product options / attributes as needed.
4.  Select quantity and pricing options.
    1.  Enter the desired quantity. This field will be subject to the product's min / max configured settings. Inventory numbers will be adjusted for the selected product in the database.
    2.  Choose whether to use any configured store specials or sales price for the product or to only use the full product price.

Once you've made your selections, click the "Add now" button.
![image](https://github.com/lat9/edit_orders/assets/2685585/7affc887-bf11-485a-a1b4-2944d62bbb13)

## Update Product(s)
You can update (edit) each product's quantity, name, model, price, one-time charges, tax-rate and product options.  When you're finished, click the "update" button to save your changes.
![image](https://github.com/lat9/edit_orders/assets/2685585/c697a2c7-5fe0-4c2e-82b6-e8a82d602707)

## Change Order-Totals
Price calculations for order-totals are processed by the order-total modules directly and not _Edit Orders_. This helps prevent math errors and ensure consistency. Not all 3rd party order-total modules were written with the capability to be loaded and run against an order from the Zen Cart admin interface.

Many of the common order-total modules are automatically calculated for the order based upon store settings and information present in the order. Automatically calculated order-totals such as ot\_tax, ot\_loworderfee, ot\_subtotal and ot\_total **_cannot be edited or removed_** from an order.

### Add an Order-Total

To add an order-total to the active order's calculations:

1.  Select the order-total module to be added; if you select `shipping`, you need to also choose a specific shipping-module name.
2.  Enter the textual name that is displayed to the customer (and admins) when viewing the to-be-updated order — note that some order-total modules will automatically change this name!
3.  Add the desired order-total cost. Note that while _Gift Certificates and Vouchers_ costs can be entered as either a positive or negative value, the value is displayed as a negative number after the order is updated.
4.  Click the "update" button to save the changes.

### Remove an Order-Total

To remove an order-total from the active order's calculations:

1.  Clear the order-total "name" and cost fields.
2.  Click the "update" button to save the changes.

### Update an Order-Total
To update an order-total for the active order's calculations:

1.  If you are editing the _Shipping_ order-total (ot_shipping), you can change the shipping-module by selecting the desired module from the drop-down list.
2.  Update the order-total's name as displayed to the customer, noting that some order-total modules automatically update the name.
3.  Update the order-total's cost to reflect the desired amount.
4.  Click the "update" button to save the changes.

**Note:** Prices are displayed with or without tax based upon the _storefront_ settings not the admin settings, in an attempt to emulate the environment in which the order-totals are calculated. Most of the order-total modules are designed to run from the storefront only. Refer to the Zen Cart configuration setting `DISPLAY_PRICE_WITH_TAX`.
![image](https://github.com/lat9/edit_orders/assets/2685585/a2dbf487-02ac-4d09-b07d-46b44ad9fb7e)

## Change Status
To change an order's status and/or add a comment to the order, follow the procedure you use within the built-in _Customers :: Orders_ processing and click the "update" button to apply the changes to the order.
![image](https://github.com/lat9/edit_orders/assets/2685585/d9b66e79-df9d-45eb-92d0-2949498412e4)
