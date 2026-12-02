---
title: Stripe Managed Payments
description: The Stripe Managed Payments add-on (merchant of record) — which carts it takes, the Checkout Session flow, the webhook pipeline, tax reconciliation, refunds, subscriptions, the customer portal, its hooks, the core touch points it needs, and the known gaps.
---

# Stripe Managed Payments <Badge type="warning" text="Add-on" />

The `stripe-managed-payments-for-fluent-cart` add-on registers a payment method with the slug `stripe_managed_payments`. It sends the buyer to a Stripe Checkout Session with Managed Payments turned on. Stripe then acts as the merchant of record: it calculates and remits the sales tax, VAT and GST, handles disputes, and sends its own receipts.

Stripe Managed Payments sells digital products only. The add-on therefore offers the method only for carts that hold no physical or service items, and it hides standard Stripe for those carts. Physical goods keep selling through standard Stripe, PayPal and the other gateways.

All add-on references on this page are to `origin/develop` at `109f41d`, relative to the add-on root (`includes/MOR/...`), plus the uncommitted label and version-check edits in the add-on checkout (marked *working tree*). Core references are relative to the `fluent-cart` plugin root on the `stripe-mor` branch. Pro references are relative to `fluent-cart-pro`.

::: tip At a glance
| Concern | Where |
|---|---|
| Gateway class | `includes/MOR/StripeMor.php` (`SLUG = 'stripe_managed_payments'`, :30) |
| Which carts it takes | `StripeMor::isEligibleForCart()` (:200) · `isOnlyMethodForCart()` (:242) |
| Checkout list filter | `Hooks::filterCheckoutMethods()` (`includes/MOR/Hooks.php:45`) |
| Checkout Session | `MorProcessor::handleHostedCheckout()` (`includes/MOR/MorProcessor.php:50`) |
| Payment confirmation | `Confirmations::confirmByCheckoutSession()` (`includes/MOR/Confirmations.php:155`) |
| Tax write-back | `Reconciler::reconcile()` (`includes/MOR/Reconciler.php:32`) |
| Webhook entry | `IPN::verifyAndProcess()` (`includes/MOR/IPN.php:24`) |
| Event allow-list | `Webhook::EVENTS` (`includes/MOR/Webhook.php:17`) |
| Refunds | `MorRefunds` (`includes/MOR/MorRefunds.php`) |
| Renewals | `Renewals` (`includes/MOR/Renewals.php`) |
| Subscriptions | `StripeMorSubscriptions` (`includes/MOR/StripeMorSubscriptions.php`) |
| Stripe API version | `2025-03-31.basil` (`includes/MOR/API.php:13`) |
| Labels | `StripeMor::meta()` (:95): checkout title "Stripe managed payments", admin title "Stripe Managed Payments" (*working tree*) |
| Core it needs | FluentCart 2.3.4+ with `AbstractPaymentGateway::collectsTaxForCart()` (core `stripe-mor` branch) |
:::

## Requirements

- **FluentCart 2.3.4 or newer.** The add-on checks `version_compare(FLUENTCART_VERSION, '2.3.4', '<')` at `stripe-managed-payments-for-fluent-cart.php:51` (*working tree*; `109f41d` checked `method_exists(AbstractPaymentGateway::class, 'collectsTaxForCart')` instead) and shows "requires FluentCart version 2.3.4 or higher". The core `stripe-mor` checkout defines `FLUENTCART_VERSION` `2.3.4` (uncommitted bump). The version check does not test for `collectsTaxForCart()` (`app/Modules/PaymentMethods/Core/AbstractPaymentGateway.php:287`), so a 2.3.4 core without the `stripe-mor` changes passes it.
- **FluentCart Pro is optional.** Without Pro the gateway sells one-time products and plain subscriptions. See [With and without Pro](#with-and-without-pro).
- **Stripe account with Managed Payments active.** See [Stripe account setup](#stripe-account-setup).
- **A Stripe tax code chosen in the settings.** With no eligible code, `isCurrencySupported()` returns false (`StripeMor.php:381-384`), so the method is not offered at all.
- **Gateway subscription billing.** Store-managed renewal billing hides the method for every cart, one-time carts included (`StripeMor.php:202`).

## Stripe account setup

The add-on works only after Stripe has activated Managed Payments on the account. Nothing in FluentCart can replace this step.

### Eligibility

- **Review.** Stripe: "Stripe determines access to Managed Payments based on an eligibility review that considers factors such as business type and geography." ([Eligibility](https://docs.stripe.com/payments/managed-payments/eligibility))
- **Business location.** Stripe: "Your business must be based in one of the supported business locations." The page lists CA, US, most EU/EEA countries, CH, GB, NO, LI, AU, HK, JP and SG.
- **Direct accounts only.** Stripe: "Managed Payments supports direct integrations only." Connect platforms and connected accounts are excluded.
- **Products.** Stripe: "Managed Payments supports the sale of digital products." Physical goods, professional services and live in-person events are excluded, and so is a service with human involvement.
- **Risk.** Stripe: "Stripe requires a low historical dispute rate and no prior risk issues."
- **Existing subscriptions.** Stripe: "Existing subscriptions aren't eligible." ([Update Checkout](https://docs.stripe.com/payments/managed-payments/update-checkout))

### Activation

1. Open **Settings → Managed Payments** (`dashboard.stripe.com/settings/managed-payments`) and activate it. Stripe: "Activate Managed Payments in your Dashboard." ([Set up](https://docs.stripe.com/payments/managed-payments/set-up))
2. Set the support email. Stripe: "Stripe uses this email address for all customer support escalations." ([How it works](https://docs.stripe.com/payments/managed-payments/how-it-works))
3. Create one eligible product in Stripe with a tax code labelled "Eligible for Managed Payments". Stripe: "You must select a tax code that's eligible for Managed Payments." (Set up)
4. Wait until Stripe shows Managed Payments as ready. Only then enable the gateway in FluentCart.

Stripe's docs do not describe the ready, pending or rejected states, or how long the review takes. The one-product step comes from the merchant's own account setup, not from Stripe's docs.

### One product is enough

The merchant does not add the catalogue to Stripe. FluentCart creates each product in Stripe at its first checkout. `MorProcessor::storedProductId()` (`includes/MOR/MorProcessor.php:702`):

- builds the id `fct_{site prefix}_mor_product_{post_id}` (:709);
- reads it from Stripe (:717);
- on a 404, creates it with the store-wide tax code and `metadata.fct_product_id` (:728-736);
- on a later checkout, sets the tax code only when the product has none, or overwrites it when the tax source is FluentCart with the tax module on (:752), and syncs the name (:755-756).

A product the merchant created by hand in Stripe is not reused: the add-on looks up only its own `fct_..._mor_product_{post_id}` id. Stripe allows this: "If you create your products inline when creating your Checkout Session, include `tax_code` in the `product_data` object." (Update Checkout)

Stripe's tax code rule applies to every product sold this way: "You must assign an eligible tax code from the supported digital goods categories below for each product sold with Managed Payments." (Eligibility)

### When activation is missing

The add-on never checks activation. The connection test (`StripeMor::testConnection()`, `StripeMor.php:594`) calls only `GET /v1/balance`, which passes on any valid key, and `managed_payments[enabled] = true` goes out on every Checkout Session (`MorProcessor.php:134`). So an account that is not ready fails when the customer clicks Pay, not in the settings. Stripe's docs do not give the error text; it is not traced.

### Test mode

Stripe's docs do not say whether test mode or a sandbox needs its own activation. Its test flow uses test-mode Dashboard links and the `4242 4242 4242 4242` card (Set up).

## Which carts it takes

`StripeMor::isEligibleForCart()` (`StripeMor.php:200-240`) reads stored state and the cart only, because it runs on every tax and payment-list pass. It returns `false` when any of these holds:

| Check | Line |
|---|---|
| Subscription management is store-managed | :202 |
| The cart upgrades a subscription that another gateway bills | :206-208 |
| The cart renews a subscription that another gateway bills | :211-213 |
| The cart's order already has another payment method | :216-218 |
| The cart charges nothing now and nothing recurring | :221 (`chargesNothing()`, :292) |
| The billing country is restricted (`AC, CN, CU, IR, XK, KP, RU, SY, TA`, :33) | :225-228 |
| Any item or child variant has `fulfillment_type` `physical`, `service` or `mixed` | :230-237 |

A free trial (nothing due today, recurring amount above zero) passes `chargesNothing()`.

`isOnlyMethodForCart()` (`StripeMor.php:242-256`) makes the method the only choice for a MoR-to-MoR upgrade that moves money, a renewal or reactivation of a MoR subscription, and a locked cart whose order already uses MoR.

`Hooks::filterCheckoutMethods()` (`Hooks.php:45-74`, filter `fluent_cart/checkout_active_payment_methods` at priority 99) applies the result:

| Cart | Methods shown |
|---|---|
| Not eligible, MoR must be the only method | none |
| Not eligible | every method except MoR |
| Eligible, MoR must be the only method | MoR only |
| Eligible, MoR offered | every method except `stripe` and Pro's saved card `fct_saved_card` (:64-66) |
| Only standard Stripe or a saved card left, and MoR is offered | none (:69-71) |

`Hooks::beforePaymentMethods()` (:76) also removes Pro's saved-card selector when MoR is offered. The other `Hooks` callbacks keep the list correct while the buyer edits the checkout: `rememberOfferedMethods()` (:114), `refreshOnBillingCountry()` (:126) re-renders the methods when the billing country changes, and `replaceUnofferedSelection()` (:141) swaps a selected method that is no longer offered. `Hooks` registers only while the gateway is active (`StripeMor.php:85-87`).

This gives the store layout the add-on is built for:

| Store setup | Digital cart | Cart with a physical item |
|---|---|---|
| MoR + standard Stripe + others | MoR and the others, not standard Stripe | Standard Stripe and the others |
| MoR + others, no standard Stripe | MoR and the others | The others |

## Checkout Session flow

`MorProcessor::handleHostedCheckout()` (`MorProcessor.php:50`) builds one Checkout Session per transaction:

1. Rejects an order with shipping (`shipping_not_supported`, :56-58), a missing transaction, and a three-decimal currency.
2. Reads the tax code (:74) and the tax behaviour (:80) from settings.
3. Calls `guardPreviousSession()` (:86, :262) so a buyer who retries does not open a second session for a payment that may still settle.
4. Builds line items. One-time lines: `buildLineItems()` (:390). Subscription lines: `buildSubscriptionLineItems()` (:523). A cart above `MAX_HOSTED_LINE_ITEMS` (90, :20) is collapsed by `aggregateLineItems()` (:657).
5. Sends `client_reference_id` and `metadata.fct_ref_id` as the order UUID (:124, :130), `mode` `payment` or `subscription` (:133, :147), `managed_payments[enabled]=true` (:134) and the hosted return URL (:135, `getHostedReturnUrl()` :28). A trial sets `subscription_data.trial_period_days` (:154-155).
6. Posts with an `Idempotency-Key` built from the payment-instance seed and a fingerprint of the session data (`idempotencyHeader()` :353, `sessionFingerprint()` :366).

Each FluentCart product maps to one Stripe product with the id `fct_{site prefix}_mor_product_{post_id}` (`storedProductId()`, :702). The product is created with the store-wide tax code. When it already exists, its tax code is overwritten only when `$overwriteTaxCode` is true (:752); otherwise the code is set only when the product has none. `$overwriteTaxCode` is `$taxBehavior !== ''` (:440, :544), which is true only when the tax source is FluentCart and the FluentCart tax module is on (`StripeMorSettings::getTaxBehavior()`, `includes/MOR/StripeMorSettings.php:91-103`).

The buyer returns to `fluent_cart_action_fct_stripe_managed_payments_hosted` (`StripeMor.php:63`). `Confirmations::handleHostedReturn()` (`Confirmations.php:41`) and the `checkout.session.completed` webhook (:75) both call `confirmByCheckoutSession()` (:155). That method checks the session against the order (`sessionMismatch()`, :603), records the transaction, writes the tax through `Reconciler`, and activates the subscription (`activateSubscription()`, :364).

`StripeMor::blockWhilePaymentSettles()` (`StripeMor.php:168`, filter `fluent_cart/checkout/validate_before_process`) stops a new checkout on a cart whose MoR payment is still in flight.

## Tax

### Settings

| Setting | Values | Effect |
|---|---|---|
| Tax code | one of `StripeTaxCodes::CODES` (`includes/MOR/StripeTaxCodes.php:12`) | Store-wide Stripe tax code for every product |
| Tax settings from (`tax_source`) | `stripe` (default) or `fluent_cart` | `stripe`: tax behaviour comes from the Stripe account and existing product tax codes are kept. `fluent_cart` with the tax module on: `tax_behavior` follows FluentCart's "prices include tax" setting, and product tax codes are overwritten |

### Core gate: FluentCart adds no tax

The gateway implements `collectsTaxForCart()` (`StripeMor.php:194-197`): true when a tax code is set and the cart is eligible. Core reads it through `PaymentMethods::cartCollectsOwnTax()` (`api/PaymentMethods.php:160`). When the cart's effective method collects its own tax, `TaxModule` clears FluentCart's tax for the cart (`app/Modules/Tax/TaxModule.php:598-599`). So the checkout shows no FluentCart tax for a MoR cart, and Stripe adds its own on the hosted page.

Stripe: "Managed Payments adds tax on top of the price you set, by default." ([Set up](https://docs.stripe.com/payments/managed-payments/set-up))

### Reconciliation

`Reconciler::reconcile()` (`Reconciler.php:32-117`) compares what Stripe captured (`CapturedAmounts`) with the order and returns one of five outcomes:

| Outcome | When | Order change |
|---|---|---|
| `skipped` | Captured total is 0 | none |
| `currency_unverified` | Captured currency differs from the order (Adaptive Pricing) | none, logged "Paid in another currency" |
| `match` | Captured total equals the order total | tax written as inclusive (`TAX_INSIDE`) when tax was inside the price |
| `raised` | Captured total = order total + tax, tax on top | `total_amount`, `tax_total`, `tax_behavior = 1` updated in one guarded `UPDATE`, item taxes split by line total |
| `unverified` | Anything else | none, mismatch logged |

The `raised` update is conditional on the old `total_amount` (:77-84), so two confirmations of the same session cannot raise the total twice.

On a Pro reactivation, `StripeMorSubscriptions::restoreTaxOnTop()` (`StripeMorSubscriptions.php:444`, on `fluent_cart/subscription_renewal_cart_completed` at priority 20, `Hooks.php:42`) restores the tax-on-top amount kept in the `stripe_mor_tax_on_top` subscription meta (:23).

## Webhooks

### Endpoint and events

The webhook URL is FluentCart's standard IPN listener for the slug. `StripeMor::handleIPN()` (`StripeMor.php:366`) calls `IPN::verifyAndProcess()`. The settings screen lists nine events to subscribe to (`StripeMor::webhookInstruction()`, :507). `Webhook::EVENTS` (`Webhook.php:17-30`) allows twelve:

| Event | Handler |
|---|---|
| `checkout.session.completed` | `Confirmations::handleCheckoutSessionCompleted()` |
| `checkout.session.async_payment_succeeded` | same |
| `checkout.session.async_payment_failed` | `Confirmations::handleCheckoutSessionAsyncPaymentFailed()` |
| `charge.refunded` | `MorRefunds::handleChargeRefunded()` |
| `refund.updated` | `MorRefunds::handleRefundUpdated()` |
| `customer.subscription.updated` | `StripeMorSubscriptions::handleSubscriptionUpdated()` |
| `customer.subscription.deleted` | `StripeMorSubscriptions::handleSubscriptionDeleted()` |
| `invoice.paid` | `Renewals::handleInvoicePaid()` |
| `invoice.payment_failed` | `Renewals::handleInvoicePaymentFailed()` |
| `charge.succeeded`, `charge.dispute.created`, `charge.dispute.closed` | none: allowed, resolved, then answered 200 with no action |

Handlers register in `StripeMor::boot()` (`StripeMor.php:63-75`).

### Pipeline

`IPN::verifyAndProcess()` (`IPN.php:24-135`) runs in this order:

1. **Parse.** An unreadable payload or event answers 400 (:29-32).
2. **Authenticate.** With a webhook signing secret set, the `Stripe-Signature` header is checked (`signatureFailure()`, :140; tolerance 300 s, :17). A secret that cannot be decrypted answers 400 (:46-49). With no secret, the event is fetched back from Stripe by id (`API::getEvent()`, `API.php:120`) and the fetched copy is used (:50-58).
3. **Allow-list.** An event type outside `Webhook::EVENTS` answers 200 and stops (:60-65).
4. **State check.** `Webhook::stateMatchesEvent()` (`Webhook.php:135`) confirms the object's state fits the event (:67-71).
5. **Resolve the local record.** `Webhook::resolveLocalRecord()` (`Webhook.php:37-54`):
   - `checkout.session.*`: order by `client_reference_id`, else `metadata.fct_ref_id`
   - `charge.*`: order by `payment_intent` or charge id, else by order hash
   - dispute and refund: by charge
   - subscription and invoice: by `vendor_subscription_id`
   When nothing resolves (:73-99): an event for a replaced subscription is noted (`noteReplacedPayment()`, :179) and answered 200, or 503 while the replacing `invoice.paid` is not yet recorded (:78); an event from another checkout on the same Stripe account answers 200 (`isStrayFromOtherCheckout()`, `Webhook.php:108`); an event tagged as ours (`isTagged()`, `Webhook.php:60`) answers 503 so Stripe retries; anything else answers 200.
6. **Dispatch.** The hook is `stripe_managed_payments_fc_webhook_` + the event type with dots replaced by underscores (:102-106). No handler answers 200.
7. **Once only.** A MySQL named lock `fct_smp_event_{md5(event id)}` with timeout 0 is taken; a busy lock answers 503 (:108-114). A done marker `fct_smp_event_{event id}` in `wp_options` is read with a raw `SELECT`; when present the event is skipped. The handler runs (`do_action`, :123), then the marker is written with `add_option(..., '1', '', false)`. A failed write clears the options cache and is logged. The lock is released in `finally` (:117-132).

A handler that throws leaves no done marker, so Stripe redelivers. `Renewals` and `StripeMorSubscriptions` use this on purpose: a busy subscription lock (`fct_smp_sub_{md5(subscription id)}`) or an unreadable invoice throws.

## Refunds

`MorRefunds::refund()` (`MorRefunds.php:28-76`), reached through `StripeMor::processRefund()` (`StripeMor.php:90`):

- Full and partial refunds. The amount must be whole in the currency's smallest unit (`Money::isWholeAmount()`, :30-32).
- Refunds by `payment_intent` (the transaction's `vendor_charge_id`, checked with `API::isSafeId()`, :34-37).
- Sends a reason only when it is `duplicate`, `fraudulent` or `requested_by_customer` (:49-52).
- Claims an idempotency key in `wp_options` before the call (`claimIdempotencyKey()`, :240) and releases it only when the outcome is unknown (:64-69).
- A `failed` or `canceled` refund returns `refund_failed` (:71-73).

Refunds made in the Stripe Dashboard arrive through `charge.refunded` (:82) and `refund.updated` (:112). Only succeeded refunds are recorded; a pending one is recorded when `refund.updated` reports it succeeded.

## Subscriptions

| Action | Behaviour |
|---|---|
| Collection method | Always `automatic` (filter `fluent_cart/subscription_collection_method_stripe_managed_payments`, `StripeMor.php:76-78`; read at core `app/Helpers/CheckoutProcessor.php:1063`) |
| Renewal | `invoice.paid` → `Renewals::handleInvoicePaid()` (`Renewals.php:26`) re-reads the invoice, takes the subscription lock and records the renewal. A $0 invoice only moves the period |
| Failed renewal | `invoice.payment_failed` → `Renewals::handleInvoicePaymentFailed()` (:88) |
| Cancel from FluentCart | `StripeMorSubscriptions::cancel()` (`StripeMorSubscriptions.php:72`): immediate cancel deletes the Stripe subscription; otherwise sets `cancel_at_period_end` |
| Cancel in Stripe | `customer.subscription.deleted` → `handleSubscriptionDeleted()` (:215) |
| Sync from gateway | `reSyncSubscriptionFromRemote()` (:306) |
| Next billing date | `getSubscriptionUpdateData()` (:468) |
| Update card | FluentCart customer portal → Stripe billing portal, signed-in customers only (see [Customer portal](#customer-portal)) |
| Pause, resume, switch payment method | Not supported: core defaults stay `false` (`AbstractPaymentGateway.php:272-275`) |

`StripeMor::blockStoreBilledReactivation()` (:133, filter `fluent_cart/subscription/can_reactivate`, core `app/Models/Subscription.php:1105`) and `blockStoreBilledCheckout()` (:147, filter `fluent_cart/checkout/validate_before_process`, core `api/Checkout/CheckoutApi.php:187`) stop a MoR subscription from moving to store billing.

## Customer portal

Managed Payments blocks API writes to the subscription's `default_payment_method` (`StripeMor.php:677`), so the card changes in Stripe's billing portal. The flow:

1. **Link.** `StripeMor::overrideCustomerPortalSubscriptionUrl()` (`StripeMor.php:660`, filter `fluent_cart/customer_portal/subscription_data`, core `app/Http/Controllers/FrontendControllers/CustomerSubscriptionController.php:179`) sets `card_update_url` to `?fluent-cart=fct_stripe_managed_payments_update_card&sub={uuid}&nonce=...` (nonce action `fc_stripe_mor_update_payment_{uuid}`) and `card_update_same_tab`. It runs only when `current_payment_method` is `stripe_managed_payments`.
2. **Dialog.** The core "Update Payment" dialog (`resources/public/customer-profile/Vue/subcriptions/UpdatePaymentInfos/index.vue:60-65`) shows "You will be redirected to complete the update." and a **Continue** button for any method other than `stripe` or `paypal` that has a `card_update_url`. The add-on adds no Vue code. With `card_update_same_tab` the dialog sets `window.location.href` (`index.vue:146-149`).
3. **Redirect.** `handleUpdatePaymentRedirect()` (:678, action `fct_stripe_managed_payments_update_card`) checks, in order: signed in (403 "Log in to update your card."), nonce (403 "This link has expired."), subscription on this gateway (404), order customer's `user_id` is the current user (404), a safe `vendor_customer_id` and a secret key for the order's mode (502, logged on the subscription). It then POSTs `billing_portal/sessions` with `return_url` `?fluent-cart=fct_stripe_managed_payments_card_return&sub={uuid}` and redirects to the session's `https` URL (:718-736).
4. **Return.** `handleCardUpdateReturn()` (:740) repeats the sign-in and owner checks, re-reads `subscriptions/{id}` with `default_payment_method` expanded and calls `StripeMorSubscriptions::syncActivePaymentMethod()` (`StripeMorSubscriptions.php:287`). It updates only the card meta: no invoices are recorded and the status does not change. Then it redirects to the subscription's customer view.
5. **Webhook.** If the customer never returns, `customer.subscription.updated` → `handleSubscriptionUpdated()` (`StripeMorSubscriptions.php:264`) → `reSyncFromRemote()` → `reSyncSubscriptionFromRemote()` (:306) syncs the same card at :331.

The billing portal must be active in the Stripe account (Settings → Billing → Customer portal). It lists every subscription and saved card of that Stripe customer, and offers **Cancel subscription** per subscription; a cancel there arrives as `customer.subscription.deleted` or `customer.subscription.updated`.

- Admin transaction and subscription links go to the Stripe Dashboard (`getTransactionUrl()` :634, `getSubscriptionUrl()` :646).

Stripe shows itself to the buyer as the seller: "The customer sees Link as the merchant of record" ([How it works](https://docs.stripe.com/payments/managed-payments/how-it-works)).

## Emails

Stripe sends the payment receipts. `Confirmations::filterEmailNotification()` (`Confirmations.php:588`, filter `fluent_cart/should_send_email_notification`, core `app/Services/Email/EmailNotificationMailer.php:447`) lets only the mails in `Confirmations::ALLOWED_EMAILS` (:24-39) go out for a MoR order: order paid, renewal, renewal reminder, renewal failed, canceled, plan changed and refunded, each for customer and admin. The add-on filter `stripe_managed_payments_fc_allowed_email_notifications` (:595) changes that list.

Mails outside the list are dropped for MoR orders, including order placed, trial-end reminder, past due, payment method changed and shipping mails.

## With and without Pro

| Feature | Without Pro | With Pro |
|---|---|---|
| One-time digital products | yes | yes |
| Subscriptions, trials | yes | yes |
| Installments, setup fees | no (Pro product UI) | yes, sent to Stripe at checkout |
| Reactivation | no (`Subscription::canReactivate()` is false without Pro) | yes, gateway billing only. Pro builds a locked cart (`app/Hooks/Handlers/SubscriptionRenewalHandler.php:355-373`) and MoR is the only method (`StripeMor.php:250-253`) |
| Early payment of installments | no | yes, through `EarlyPaymentFeature::canPay()` (core `app/Modules/Subscriptions/Services/EarlyPaymentFeature.php:19`) and Pro's `EarlyInstallmentPaymentHandler`. Traced in code, not run |
| Upgrades | no | MoR to MoR only. Pro cancels the old subscription immediately (`app/Hooks/Handlers/UpgradeHandler.php:371-375`) |
| Saved cards | no | hidden while MoR is offered |
| Dynamic pricing | no | a "payment method is Stripe" rule never matches while MoR is offered (`app/Modules/DynamicPricing/Conditions/ConditionResolver.php:326`, `:545`) |

## Hooks

### Fired by the add-on

| Hook | Type | Where | Use |
|---|---|---|---|
| `stripe_managed_payments_fc_webhook_{event}` | action | `IPN.php:102-123` | Handle one webhook event type. Args: `['event' => array, 'order' => ?, 'transaction' => ?, 'subscription' => ?]`. Throw to make Stripe redeliver |
| `stripe_managed_payments_fc_allowed_email_notifications` | filter | `Confirmations.php:595` | Change which FluentCart mails send for MoR orders |

### Core hooks the add-on uses

| Hook | Callback |
|---|---|
| `fluent_cart/checkout_active_payment_methods` (99) | `Hooks::filterCheckoutMethods()` |
| `fluent_cart/before_payment_methods` (1) | `Hooks::beforePaymentMethods()` |
| `fluent_cart/checkout/selected_payment_method` (20) | `Hooks::replaceUnofferedSelection()` |
| `fluent_cart/checkout/before_patch_checkout_data` (20) | `Hooks::rememberOfferedMethods()` |
| `fluent_cart/checkout/after_patch_checkout_data_fragments` (20) | `Hooks::refreshOnBillingCountry()` |
| `fluent_cart/subscription_renewal_cart_completed` (20) | `StripeMorSubscriptions::restoreTaxOnTop()` |
| `fluent_cart/should_send_email_notification` | `Confirmations::filterEmailNotification()` |
| `fluent_cart/subscription_collection_method_stripe_managed_payments` | returns `automatic` |
| `fluent_cart/subscription/can_reactivate` | `StripeMor::blockStoreBilledReactivation()` |
| `fluent_cart/checkout/validate_before_process` | `blockStoreBilledCheckout()`, `blockWhilePaymentSettles()` |
| `fluent_cart/customer_portal/subscription_data` | `StripeMor::overrideCustomerPortalSubscriptionUrl()` |
| `fluent_cart/subscription_billing_period` (applied) | `Plan::interval()` (`includes/MOR/Plan.php:119`) |
| `fluent_cart/register_payment_methods` | registers the gateway (`stripe-managed-payments-for-fluent-cart.php:95`) |

## Core touch points

The add-on needs these core changes from the `stripe-mor` branch:

| Core | What it gives the add-on |
|---|---|
| `AbstractPaymentGateway::collectsTaxForCart()` (`app/Modules/PaymentMethods/Core/AbstractPaymentGateway.php:287`) | The tax contract (the add-on's version check no longer tests it) |
| `PaymentMethods::getCheckoutMethods()` (`api/PaymentMethods.php:93`) | One filtered method list for render, patch and validation |
| `PaymentMethods::cartCollectsOwnTax()` (`api/PaymentMethods.php:160`) | Read by `TaxModule` (`app/Modules/Tax/TaxModule.php:598`, `:888`) and the modal checkout (`app/Services/Renderer/ModalCheckoutRenderer.php:133`) |
| `PaymentHelper::isOfferedForCart()` (`app/Services/Payments/PaymentHelper.php:220`) | Rejects a posted method the cart was not offered |
| `card_update_same_tab` (`resources/public/customer-profile/Vue/subcriptions/UpdatePaymentInfos/index.vue:146`) | Card update opens in the same tab |

## Known limits

- **Digital only.** Products with fulfillment type physical, service or mixed hide the method. Stripe: "Managed Payments only supports digital products, so shipping information is never collected." ([Update Checkout](https://docs.stripe.com/payments/managed-payments/update-checkout))
- **Store-managed renewal billing is not supported.** The method is hidden for every cart in that mode.
- **One store-wide tax code.** Every product and every inline line uses the code from settings.
- **Adaptive Pricing.** Stripe: "Adaptive Pricing is always enabled for Managed Payments." (same page). A payment in another currency is not reconciled (`currency_unverified`).
- **Existing Stripe subscriptions cannot move.** Stripe: "Existing subscriptions aren't eligible." (same page)
- **Disputes are not recorded.** Stripe: "Stripe handles disputes for you." ([How it works](https://docs.stripe.com/payments/managed-payments/how-it-works))
- **Sandbox receipts.** Stripe: "In sandbox mode, you won't receive receipt emails automatically" ([Set up](https://docs.stripe.com/payments/managed-payments/set-up))
- **Card update needs a signed-in customer and Stripe's billing portal.** A guest buyer cannot change the card from FluentCart (`StripeMor.php:681`).
- **Test and live keys follow the store's order mode** (`StripeMorSettings::getMode()`, `StripeMorSettings.php:71-74`), not a gateway setting.
- **Three-decimal currencies and IRR are not supported** (`MorProcessor.php:65-71`, `StripeMor.php:383`).
- **At most 90 lines per session** before lines are aggregated.

## Gaps vs intended scope

| # | Gap | Evidence |
|---|---|---|
| 1 | Readme and settings do not say standard Stripe is hidden for eligible carts | `Hooks.php:64-66` |
| 2 | Store-managed mode hides MoR for one-time carts too, not only subscriptions | `StripeMor.php:202` |
| 3 | Service products are excluded, not only physical | `StripeMor.php:233` |
| 4 | An empty billing country passes the restricted-country check | `StripeMor.php:226` |
| 5 | Settings list 9 events; `Webhook::EVENTS` has 12; `charge.succeeded` and both dispute events have no handler | `StripeMor.php:507`, `Webhook.php:17-30` |
| 6 | Disputes are not recorded on the order | no handler registered in `StripeMor::boot()` |
| 7 | One store-wide tax code; the code's one-time or subscription tag is not checked against the cart | `StripeMorSettings::getTaxCode()`, `StripeTaxCodes::isEligible()` |
| 8 | "An existing Stripe product keeps its tax code" holds only when the tax source is Stripe, or FluentCart with the tax module off | `MorProcessor.php:440`, `:752`; `StripeMorSettings.php:91-103` |
| 9 | No pause, resume or payment-method switch | core defaults, `AbstractPaymentGateway.php:272-275` |
| 10 | Adaptive Pricing payments are not reconciled | `Reconciler.php:42-52` |
| 11 | The 503 for an unresolved event tagged as ours rests on an unrun sandbox item (A1-6) | `Webhook.php:56-59` docblock |
| 12 | The version check tests `FLUENTCART_VERSION` only, not `collectsTaxForCart()`; the 2.3.4 bump is uncommitted in core | `stripe-managed-payments-for-fluent-cart.php:51` (*working tree*) |
| 13 | A Pro dynamic-pricing "Stripe" rule never matches while MoR is offered | Pro `ConditionResolver.php:326`, `:545` |
| 14 | Existing MoR subscriptions after the store switches to store-managed billing | not traced |

## Unproven Stripe behaviour

These depend on Stripe behaviour the docs do not state and no sandbox run has confirmed:

- Account activation and the eligibility review in a sandbox: the ready, pending and rejected states, and whether test mode needs its own activation.
- The checkout error on an account where Managed Payments is not active.
- Setup-mode sessions and free trials with Managed Payments.
- Card update end to end: a sandbox screenshot (2026-12-02) shows the portal opening with a card edit control on MoR subscriptions; saving a new card and the sync back to FluentCart have not been run.
- Whether cancel and plan change in the billing portal behave the same on MoR subscriptions.
- Whether Managed Payments sends extra webhook events not in `Webhook::EVENTS`.
- The tagged-event 503 path (A1-6).
- Early payment of installments end to end: traced in code only.
