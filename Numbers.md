
- [Mollie Transaction Details](#mollie-transaction-details)


## Mollie Transaction Details

Did you ever ask yourself why your Mollie transaction details show different texts and numbers?

This is due to different plugin configurations and different use cases.

Here is an overview with reasons why a transaction might have a certain number format.

| Mollie Transaction | Reason |
| --- | --- |
| Order 200028 | Mollie shows Shopware order number. Order in Shopware is created before the payment. No matter if transactions or orders are created | 
| Order 1313124142142 | Mollie shows custom unique number. Order in Shopware is created after the payment. This is only if orders are also created on top of transactions in Mollie |
| Transaction 1313124142142 | Mollie shows custom unique number. Order in Shopware is created after the payment. This is if only transactions are created in Mollie | 

