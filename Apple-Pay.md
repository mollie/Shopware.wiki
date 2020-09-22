Apple Pay allows the customer to simply pay using his assigned credit card in the Apple system.
Thus a payment can be done easily using either password input, Touch ID or even Face ID.


## Configuration
The Apple Pay payment method can be enabled in the Shopware payment methods.
Just activate it and you're good to go. (you might need to clear your caches).

## Usage
If enabled and selected by the user, a redirect to the Mollie payment page will happen as soon as the order is being placed.
The external payment page will then start verifying and executing the payment with Apple Pay.

Please keep in mind, that this payment method cannot detect whether Apple Pay is possible or not for the customer.
If it's not possible, an error will be displayed and the customer is being redirected back to the confirm page.

> Attention - if you want to use Apple Pay as express checkout directly within your shop, please read [Apple Pay Direct](Apple-Pay-Direct).