Mollie does now also allow you to configure different options directly for a payment method.
These can be found in the details of a payment method.

[<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware/img/configuration/payment-config.png">]()


### Order Expiration Date (Days)
This allows you to specify how long an order should exist before it expires in case it gets not paid.
It's a great feature in combination with the display of the "checkout url" in an order in Shopware backend.
You can simply send out this to a customer to remind him to pay, until the order itself is expired.

When an order is expired, a notification is sent from Mollie to Shopware, which will trigger
a cancellation and other things that are configured in your plugin configuration.