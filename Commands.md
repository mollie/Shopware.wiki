This is a list of all available CLI commands.

To start a command please execute it like with the following line (sample command)

<code>php bin/console mollie:my-command...</code>


| Command                                                | Description                                                                                                                                                  |
|--------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <code>mollie:applepay:download-verification</code>     | Download the latest Apple Pay Domain Verification File of Mollie.: [Apple Pay Direct](Apple-Pay-Direct)                                                      |
| <code>mollie:payments:import</code>                    | Imports and updates all Mollie Payment Methods from the connected Mollie Account. Please see more here: [Payment Methods](Payment-Methods)                   |
| <code>mollie:ship:orders</code>                        | Marks all "ord_xyz" orders as "shipped" if the condition for this is met. Please see more here: [Shipments](Shipments)                                       |
| <code>mollie:ship:klarna</code>                        | Marks all Klarna orders as "shipped" if the condition for this is met. Please see more here: [Shipments](Shipments)                                          |
| <code>mollie:orders:refund orderNumber [amount]</code> | Starts a refund for the provided order number. Optionally you can do a partial refund by providing a custom amount. Please see more here: [Refunds](Refunds) |


