Here you can find a list of known issues that we are aware of.


## General

### Pickware
In some rare scenarios, it can happen that somehow the stock of a cancelled or refunded item gets reset twice.
This will then lead to a negative article stock in Shopware.

We are currently investigating the issue.
rst one who has successfully found it.


### Total Amount not matching
We have the rare circumstance that some checkouts fail with an error like 

> Total amount of order does not match the total amount of the line items

This is a known error that should only happen with the following conditions 

* B2B Online Shop
* Prices are maintained as NET prices (NET B2B Shop)
* Cart is either with higher quantities >= 10, or multiple different line items.

This is a known issue, and we are working on solving this as soon as possible.
For now, a solution would be to set "Create Transactions only" in the plugin configuration.
That option would remove the hard validation checks of Mollie.

> Please note, if activated, you will only get transactions and no orders in Mollie.
> Verifiy your business needs first.
> Also, this is not possible for any Klarna payments.
> 