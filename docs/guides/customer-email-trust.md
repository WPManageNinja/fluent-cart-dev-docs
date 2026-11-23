---
title: Customer Email Trust
description: How FluentCart connects guest purchases to customer accounts with no extra confirmation step, which account emails it trusts, and what a registration plugin must do.
---

# Customer Email Trust

FluentCart lets people buy without an account. Many of them create an account later. When they do, they expect to see the orders they already paid for. FluentCart shows those orders at once, with no extra "confirm your email" step.

This page explains how that works, why we built it this way, and what a site must keep true for it to stay safe.

[[toc]]

## The short version

- A guest order belongs to an **email address**, not to an account.
- When a WordPress account with the same email opens the customer portal, FluentCart **connects the guest orders to that account**.
- FluentCart does this without a confirmation email, **because WordPress already proved the email** when it created the account. A new WordPress account cannot sign in until its owner uses the link that WordPress mails to that address.
- FluentCart **does ask for proof** in one case: when the account holder changes their email themselves and nothing checked the new inbox.
- If your site has a registration form that lets people sign in **before** they confirm their email, turn on email confirmation in that form. See [What a registration plugin must do](#what-a-registration-plugin-must-do).

## Why we chose this design

This is a product decision. We chose low friction for the normal customer, and we put the check where the real risk is.

**The normal case.** Most people who create an account after a guest purchase are that same customer. If we asked every new customer to confirm their email a second time, they would:

1. Register on the site.
2. Set a password from the email that WordPress sends.
3. Open "My Account" and see no orders.
4. Get a second email from FluentCart, and click a second link.
5. Only then see their orders.

Steps 3 and 4 add no protection. Step 2 already proved that this person reads the inbox. A second confirmation only adds a support ticket ("I bought this, why is my account empty?").

**The risky case.** The risk is an email address that nobody checked. In WordPress, that happens when a signed-in person changes their own email in a profile form or through the REST API. WordPress saves the new address and sends no check to it. FluentCart watches for this change and asks for proof before it connects any guest order to that account.

So the design is: **trust the email that WordPress proved, check the email that nobody proved.**

## How FluentCart connects a guest purchase

1. A visitor checks out as a guest with `sam@example.com`. FluentCart saves a customer record with that email and no WordPress user.
2. Later, a WordPress account with the email `sam@example.com` signs in and opens the customer portal.
3. FluentCart looks for a customer record that is linked to this account. It finds none.
4. FluentCart checks whether it trusts the account's email (see [the trust rule](#the-trust-rule)).
5. If it trusts the email, it links the guest customer record to the account. The portal shows the orders, downloads, licenses and subscriptions at once.
6. If it does not trust the email, it links nothing. The portal asks the customer to confirm the address first.

FluentCart links automatically only when the account has **no** customer record yet. If the account already has a record and more guest records exist for the same email, the portal offers a confirmation link. FluentCart merges those records only after the customer clicks it.

## The trust rule

FluentCart trusts an account email **unless** the account holder changed it without an inbox check.

| How the account got its email | Trusted | Why |
|---|---|---|
| WordPress core registration (`wp-login.php?action=register`) | Yes | WordPress sets no password. It mails a set-password link, so only the inbox owner can sign in. |
| Account that FluentCart created after a purchase | Yes | FluentCart generates the password and mails the set-password link. It signs the buyer in at once only for their first order on that email. |
| An admin or staff member created the account or changed its email | Yes | A person with authority over the account chose the address. |
| The holder changed the email through WordPress's confirmation link (`newuseremail`) | Yes | WordPress mailed that link to the new address. |
| The holder changed the email with no inbox check (REST API, a front-end profile form) | **No** | Anybody can type any address. |
| The linked customer email differs from the account email (for example, a direct database edit) | **No** | The change skipped every hook, so FluentCart cannot tell who made it. |

## Examples

### A guest comes back and registers

Sam buys an ebook as a guest. A week later Sam registers on the site. WordPress mails Sam a set-password link. Sam sets a password, signs in and opens "My Account". **The ebook is there.** Sam got one email, from WordPress.

### A buyer gets an account at checkout

The store creates accounts for buyers. Priya checks out as a guest for the first time. FluentCart creates her account, links her order, and signs her in. **She sees her order at once.** If Priya already had earlier guest orders on that email, FluentCart does not sign her in. She uses the set-password email first, and then she sees all her orders.

### A customer changes their own email

Alex has an account with `alex@old.com`. Alex changes it to `alex@new.com` in a front-end profile form. WordPress saves the new address and does not check it. FluentCart marks the account as **unconfirmed**. The portal asks Alex to confirm `alex@new.com`. After Alex clicks the link, FluentCart moves the contact email and connects any guest orders for `alex@new.com`.

### Someone types another person's email into their profile

Jo signs in and changes the profile email to `sam@example.com`, which is Sam's email. FluentCart marks Jo's account as unconfirmed. **Jo does not see Sam's orders.** The confirmation link goes to Sam's inbox, which Jo cannot read.

### Staff fix a customer's email

A customer writes to support: "I typed my email wrong". A staff member changes the account email in WordPress admin. FluentCart trusts this change. **The customer sees the orders at once**, with no link to click.

## How a customer confirms an email

When FluentCart asks for proof, any of these removes the unconfirmed mark:

- Click the confirmation link that the customer portal mails to the address. The link expires after 24 hours, and the portal limits how many links one account or one address can request.
- Complete a WordPress password reset for the address.
- Sign in through FluentAuth with a magic link or an email code. FluentAuth fires `fluent_auth/email_verified`, and FluentCart accepts it as proof.
- Ask staff to set the address.

## Store setting

**Settings → Store Settings → Compliance → Customer email verification**

| Option | What the portal does for an unconfirmed account |
|---|---|
| **Required** (default) | Hides customer data until the customer confirms the email. |
| **Not required** | Shows the data already linked to the account. |

With either option, an unconfirmed email **never** connects guest orders. The setting only controls what the portal shows while the customer has not confirmed yet.

## What a registration plugin must do

FluentCart trusts a new account's email because WordPress makes sure that only the inbox owner can sign in to a new account. That is true for WordPress core registration and for every account that FluentCart creates.

Some registration forms in other plugins work differently. They let the visitor choose a password and sign in at once, with no email check. On such a form, a person can register with an email they do not own. FluentCart cannot tell that account apart from a real customer.

If your site uses such a form, do one of these:

1. **Turn on email confirmation in that plugin.** Most membership and registration plugins have this option. The new account then cannot sign in until its owner confirms the inbox. This is the best fix, because it also protects every other plugin on the site that trusts the account email.
2. **Tell FluentCart to ask for proof on new signups.** Add this code to a small custom plugin or your theme's `functions.php`. The customer then confirms the inbox from the portal before guest orders connect.

```php
add_action('user_register', function ($userId) {
    // Staff created this account, so the email is trusted.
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

Notes on the code:

- The `Customer` check skips FluentCart's own account creation after a purchase. FluentCart links that buyer's record at `PHP_INT_MIN`, before this hook runs, so the buyer is not asked to confirm.
- A customer who sets the password from the WordPress email has already proved the inbox, so the mark clears with no extra step.
- The code uses FluentCart's internal classes. Check it after you update FluentCart.

## Frequently asked questions

### Is this a security issue?

No. It is a choice about where to check an email. FluentCart checks every email that nobody proved, and trusts the email that WordPress proved at registration. It relies on one rule that WordPress core keeps: a new account cannot sign in until its owner uses the mailed link. A plugin that breaks that rule weakens every feature on the site that trusts the account email, not only FluentCart. The fix belongs in that plugin's settings, as [described above](#what-a-registration-plugin-must-do).

### Why not ask every new customer to confirm their email?

Because the customer already did. The WordPress set-password email is the confirmation. A second one makes the customer's first visit worse and does not add protection.

### Does a guest need an account to see their orders?

No. Guests get their receipt by email. The receipt includes download links and license keys when the order has them. An account adds the customer portal: order history, downloads, licenses and subscription management in one place.

### What if two accounts claim the same guest email?

FluentCart links a guest record only when no other account owns it. If a record with that email is already linked to another account, the portal offers nothing. Staff resolve the conflict from the admin screens.

### Can an admin see which accounts are unconfirmed?

Yes. The customer and order screens in the admin show the account email as unconfirmed until the customer confirms it.

## Developer reference

| Hook | Type | Default | Use |
|---|---|---|---|
| `fluent_cart/customer/trust_staff_email_change` | Filter | `true` when another user who can `edit_user` made the change | Trust email changes from your own tools. WP-CLI and cron run with no current user, so they are not trusted by default. |
| `fluent_cart/customer/enable_email_claim` | Filter | `true` | Turn off the portal's confirmation link. Unconfirmed accounts then stay unlinked until staff act. |
| `fluent_auth/email_verified` | Action (FluentAuth) | — | FluentCart listens to it and accepts it as inbox proof. |
