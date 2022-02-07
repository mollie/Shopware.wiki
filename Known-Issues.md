Here you can find a list of known issues that we are aware of.



### Warning, Mollie is paid but no order exists in Shopware for transaction xxxx (Fixed in 1.8.10)
With the latest version 1.8.8 it could be that you might see this error in your logs.
We don't know yet why this happens, but it's somehow related to a cache.

```ruby 
...."error": "Order with number: not found!",....
```

The solution is, to deactivate and activate the plugin again.
Please also clear your caches, then it should work as expected.



### Order Mollie Details Deeplink not working
The order details in the Shopware backend contains a Mollie Details area with live data of Mollie.
This includes a button that acts as a "deep link". If you click it, you'll get directly to the payment inside the Mollie Dashboard if logged in.

That deep link works not for "orders" at the moment (ord_xyz).
This is due to a problem in the Mollie Dashboard. Once this is resolved, the link will automatically work for you without an update of the plugin.
