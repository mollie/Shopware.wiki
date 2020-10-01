Klarna Pay Later allows your customers to order in your shop, and pay the amount later.


- [Configuration](#Configuration)
- [Workflow](#Workflow)
- [Shipping an order](#Shipping-an-order)
    - [1. Manual Shipping](#1.-Manual-Shipping)
    - [2. Order Status Transition (Single Order)](#2.-Order-Status-Transition-(Single-Order))
    - [3. Order Status Transition (Batch Processing)](#3.-Order-Status-Transition-(Batch-Processing))
    - [4. CLI Command](#4.-CLI-Command)



## Configuration
Klarna Pay Later is integrated like every other payment method in Shopware.
So you can set anything you would also configure for other payments.

So start by activating the payment method in Shopware.


## Workflow
When a user starts a checkout with Klarna, the Mollie Plugin will send the whole order information (customer + line items) to Klarna for further verification.

This means, there is a chance, that Klarna declines the customer due to some risk and identity checks!

If the customer and order is approved by Klarna, your Shopware shop will get the status "authorized" for the payment.

**So why "authorized" and not "paid"?**

Klarna works a bit different.

It starts with "authorized". 

To get the money as a merchant from Klarna, you need to mark your order as "shipped". 
This will trigger the rest of the payment workflow which includes the transitioning to "paid" and that you get your money.


## Shipping an order
We learned that you need to mark your order as "shipped" to continue with the order flow.
There are different ways to mark the order as "shipped".
Depending on your setup, you might want to either do it manually or have a custom script or process
that does this for you.

### 1. Manual Shipping
The most convenient way to mark an order as "shipped" is to use the corresponding action in the Shopware backend orders list.
If you take a close look, you will see a column for Mollie actions.
This column contains a "truck" icon, that helps you to ship your order.
As soon as this is executed, your order will transition to "paid" within your Mollie dashboard.


[<img src="https://raw.githubusercontent.com/wiki/mollie/Shopware/img/klarna/manual_shipping.png">]()



### 2. Order Status Transition (Single Order)

- we're sorry, this documentation will follow

### 3. Order Status Transition (Batch Processing)

- we're sorry, this documentation will follow

### 4. CLI Command

- we're sorry, this documentation will follow


