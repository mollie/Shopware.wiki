Using payment plugins when developing your shop is not always the easiest part.

We know that it can be a hassle and thus we're trying to also make the plugin a good companion for all shop developers out there.

Here is a list of developer features we provide.

- [Webhooks locally](#webhooks-locally)
- [Apple Pay Direct locally](#apple-pay-direct-locally)


## Webhooks locally
It's possible to receive real webhooks from Mollie, even if you develop locally.

This is especially useful when developing features that trigger workflows after a webhook has been received.

The Mollie plugin allows you to add a custom shop domain, 
which will then be used when building webhook URLs for a payment.

This domain should forward requests to your local development environment.
So Mollie will push data to this domain, which is then received by your local instance.

We highly recommend services like NGROK for this.

Sign up for an account, download NGROK and run a command such as this:

```ruby 
./ngrok http --host-header=rewrite my-local-shopware-domain:443
```

This will start the NGROK service that forwards all requests to your local HTTPS port
and rewrites the headers to match the one from your local Shopware shop configuration.

It gives you a public URL such as this: https://123456789.ngrok.io

All you need to do, is to add that domain to the root Shopware `config.php`

```ruby 
<?php return array(
    'db' ...
    'custom' => array(
        'mollie' => array(
            'shop_domain' => '123456789.ngrok.io'
        )
    ),
);
```

Now simply create a new order in your local Shopware shop, and you will see that
webhooks are received immediately.

If you open the Mollie dashboard, you will recognize that your NGROK domain has been used for the Webhook URL.

You can also skip this for most use cases, but only do it, when you want to receive webhooks for a specific task you have.
So no need, to have NGROK running all the time.

> Please keep in mind, that your local environment will be public with this approach.
> NGROK has different authorization options, such as Basic Auth, IP restrictions and more.
> In this guide, we distance ourselves from security settings, as well as from promoting NGROK, 
> due to the option to also use other services.


## Apple Pay Direct locally
It's also possible to develop with Apple Pay Direct locally.

The main problem with that payment method is, that Apple needs to verify your domain while the checkout is in process.
This verification requires a file which is automatically downloaded by the Mollie plugin into a "/.well-known" folder in your DocRoot.
That file needs to be accessed by Apple.

If you have read the instructions above, you might already be familiar with NGROK.

In this case, we do not modify our webhook domains. 
Instead we have to move our complete shop domain to the public domain from NGROK.

Thus, please start NGROK without any header rewrites:

```ruby 
./ngrok http 443
```


You can now access your local environment with the generated NGROK url.

The next thing is, we need to configure your local Shopware shop to use this domain.
Please run this MySQL command or modify the shop settings directly in the Shopware backend.

```ruby 
UPDATE s_core_shops SET host='123456789.ngrok.io', hosts='123456789.ngrok.io', secure = 1;
```

After clearing your cache, your Shopware shop should be fully available using the generated NGROK domain.

The rest of the configuration is just the basic setup of Apple Pay Direct and its requirements.

Apple Pay Direct, as well as webhooks should immediately work with your local setup.
