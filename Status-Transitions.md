This page shows you what Mollie status leads to what Shopware status.

Please keep in mind, you can always modify the behaviour by using the corresponding [Showare Events](Dev-Events) of the Mollie plugin.

## Update Order Status (Feature)

If you configure the plugin to automatically take over the status from Mollie for an order, it will also update the **Order Status** in addition to the payment **Payment Status**.

This is just an optional feature that you might not need. But if you do, please see the configuration on the [Plugin Configuration](Plugin-Configuration) page.

## Standard Transitions

| Mollie Status | Shopware Payment Status | Shopware Order Status (optional) |
| --- | --- | --- |
| OPEN | OPEN | OPEN | 
| PENDING | DELAYED | - | 
| AUTHORIZED | AUTHORIZED (Payment has been ordered....) | - | 
| PAID | PAID | COMPLETED | 
| COMPLETED | PAID | COMPLETED | 
| CANCELED | CANCELED | CANCELLED/REJECTED | 
| FAILED | CANCELED | CANCELLED/REJECTED | 
| EXPIRED | CANCELED | CANCELLED/REJECTED | 
| REFUNDED | RE_CREDITING | - | 
| REFUNDED (PARTIALLY) | RE_CREDITING | - | 

