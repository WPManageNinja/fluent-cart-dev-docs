---
title: Customer Email Trust
description: How FluentCart decides which WordPress account owns a guest customer's orders, which account emails it trusts, and what a registration plugin must do.
---

# Customer Email Trust

A guest buys with an email address and no account. FluentCart stores the order on a customer record with no WordPress user. Later, a WordPress account with the same email opens the customer portal. FluentCart then links the guest record to that account, and the account sees the guest orders, downloads, licenses and subscriptions.

This page explains when FluentCart trusts an account email enough to do that link. The behavior is by design. It removes a confirmation step for the normal case, a real customer who creates an account after a guest purchase.

## The rule

FluentCart trusts an account email unless the account holder changed it without an inbox check.

| How the account got its email | Trusted | Why |
|---|---|---|
| WordPress core registration (`wp-login.php?action=register`) | Yes | WordPress sets no password. It mails a set-password link, so only the inbox owner can sign in. |
| Account created by FluentCart after a purchase | Yes | FluentCart generates the password and mails the set-password link. It signs the buyer in only for their first order. |
| Admin or staff created the account, or changed its email | Yes | A person with authority over the account set the address. |
| The holder changed the email through WordPress's confirmation link (`newuseremail`) | Yes | WordPress mailed the link to the new address. |
| The holder changed the email with no inbox check (REST API, a front-end profile form) | **No** | Anybody can type any address. |
| The linked customer email differs from the account email (a raw database edit) | **No** | The change skipped every hook, so FluentCart cannot tell who made it. |

An untrusted account cannot link guest records. With **Customer email verification** set to **Required** (the default), the portal also hides customer data until the holder proves the inbox.

## How a holder proves the inbox

Any of these removes the untrusted mark:

- Click the confirmation link that the customer portal mails to the address.
- Complete a WordPress password reset for the address.
- Sign in through FluentAuth's magic link or email code, which fires `fluent_auth/email_verified`.
- Have staff set the address.

## What a registration plugin must do

FluentCart treats an account email as the inbox owner's. WordPress core keeps that promise because a new account cannot sign in until its owner uses the mailed link.

Some registration forms break that promise. They let the visitor choose a password and sign in at once, with no email check. On such a form, a stranger can register with a customer's email and sign in. FluentCart then links that customer's guest orders to the stranger's account.

If your site uses such a form, do one of these:

1. Turn on email verification in that plugin, so a new account cannot sign in before the owner confirms the inbox.
2. Mark the new account as unverified in FluentCart. The holder then confirms the inbox from the portal before guest orders link:

```php
add_action('user_register', function ($userId) {
    // Only for accounts made by your open signup form, not by staff.
    if (get_current_user_id()) {
        return;
    }
    // FluentCart's own post-purchase account is already linked to its buyer.
    if (\FluentCart\App\Models\Customer::query()->where('user_id', $userId)->exists()) {
        return;
    }
    $user = get_userdata($userId);
    if ($user && $user->user_email) {
        \FluentCart\App\Services\CustomerIdentity\EmailVerificationService::markUnverified(
            (int) $userId,
            $user->user_email
        );
    }
}, 20);
```

The `Customer` check skips FluentCart's own account creation after a purchase. FluentCart links that buyer's record at `PHP_INT_MIN`, before this hook runs, so the buyer is not gated.

## Related filters

| Filter | Default | Use |
|---|---|---|
| `fluent_cart/customer/trust_staff_email_change` | `true` when another user who can `edit_user` made the change | Trust email changes from your own tools. WP-CLI and cron run with no current user, so they are not trusted by default. |
| `fluent_cart/customer/enable_email_claim` | `true` | Turn off the portal's confirmation link. Untrusted accounts then stay unlinked until staff act. |
