## Security
* No SSO

## Fees
* Double and Triple charges on everything

## Metadata
* Can't see most metadata in the UI

## Metered Billing Subscriptions
* Make sure to do a manual authorization for every payment method when added or else the card might not work at the end of the month.
* Make sure to specify a predictable timestamp to use for idempotency because Stripe gives no way to retrieve the value you used. So also write that value down.
* Is not visible at all under ARR/MRR dashboards, because according to them "It isn't ARR"

## Subscriptions
* No way to change pricing for `Prices`
* No way to change metered configuration for Plans
* No way to have description on the subscription invoice for your customers to know what account they are using.
  * This means that if a customer has multiple subscriptions there is no way to put that information on the invoice, they will never know which invoice is for which subscription.

## Payment Methods
* Declined cards are not marked that way, you need to keep track of that yourself if you want to show that to your users.

## Support
* Their whole support uses an LLM, most answers will be meaningless, just keep trying, you might actually get to talk to a person after 10 emails to their LLM bot.
* They will try to call you on every single support request