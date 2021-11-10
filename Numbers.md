
- [Mollie Transaction Details](#mollie-transaction-details)


## Mollie Transaction Details

Did you ever ask yourself why your Mollie transaction details show different texts and numbers?

This is due to different plugin configurations and different use cases.

Here is an overview with reasons why a transaction might have a certain number format.

| Mollie Transaction | Reason |
| --- | --- |
| Order/Transaction 200028 | Mollie shows Shopware order number. Before v1.8.10 this did only apply on orders being created before the payment. | 
| Order/Transaction 1313124142142 | Mollie shows custom unique number when orders are being created before the payment in Shopware. So when creating the Mollie payment, the Shopware order is not yet existing, thus a unique identifier is used. Once the payment is complete, both order and transaction labels are updated to show the Shopware order number. Only failed/expired/cancelled payments might stick with the temporary number. |


