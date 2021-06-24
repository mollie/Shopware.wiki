Here you can find a list of known issues that we are aware of.


## General

At the moment, there are no known issues.


### Shipping Problem "field URL not valid"
In some rare cases, it could be that the shipping of orders is affected.
This happens if the Tracking Code is filled + if the URL template of the shipping method has a non-supported variable in it.

Mollie 1.8.5 does a check if the URL is valid before sending it to Mollie.
But if a different variable than the one from the documention ([Shipments](Shipments)) is used, then it might be a valid URL but Mollie still denies it.

The solution would be to remove the tracking URL from the shipping method until solved with an upcoming plugin release.



### Order Mollie Details Deeplink not working
The order details in the Shopware backend contains a Mollie Details area with live data of Mollie.
This includes a button that acts as a "deep link". If you click it, you'll get directly to the payment inside the Mollie Dashboard if logged in.

That deep link works not for "orders" at the moment (ord_xyz).
This is due to a problem in the Mollie Dashboard. Once this is resolved, the link will automatically work for you without an update of the plugin.
