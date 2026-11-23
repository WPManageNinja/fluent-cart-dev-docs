---
title: Why New Customers Don't Confirm Their Email Twice
date: 2026-11-23
author: Shahjahan Jewel
authorTitle: Founder & Lead Developer
tags: [customer-portal, architecture]
description: A guest buys, registers a week later, and sees their orders at once. Here is how FluentCart decides which account emails to trust, why registration counts as proof, and the one rule a site must keep for that to hold.
---

A customer buys an ebook as a guest. A week later they register on the store, set a password from the WordPress email, and open **My Account**. The ebook is there. They clicked one link, and that link came from WordPress.

We built it that way on purpose. This post explains the decision: which account emails FluentCart trusts, which ones it checks, and the one rule a site must keep for the design to hold.

<!-- more -->

## Guest orders belong to an email

FluentCart lets people buy without an account. A guest order goes on a customer record that has an email address and no WordPress user.

Many of those guests create an account later. When they do, they expect to see what they already paid for: orders, downloads, license keys, subscriptions. So the first time an account opens the customer portal, FluentCart looks for a guest record with the same email and links it to the account.

That link is the whole question. Linking is easy. The real question is when FluentCart may trust that the account's email belongs to the person who signed in.

## The friction we refused to add

The cautious answer is "never trust it, always confirm". Picture what that does to the most common customer, a real buyer coming back:

- **Step 1.** They register on the site.
- **Step 2.** They set a password from the email WordPress sends.
- **Step 3.** They open **My Account** and see no orders.
- **Step 4.** They get a second email, from FluentCart, and click a second link.
- **Step 5.** Only then do they see their orders.

Steps 3 and 4 add nothing. Step 2 already proved that this person reads the inbox: WordPress core registration sets no password, so the account cannot sign in until its owner uses the mailed link. A second confirmation proves the same thing again. It also costs the store a support ticket: "I bought this, why is my account empty?"

So we chose the other answer: **trust the email that WordPress proved, check the email that nobody proved.**

## Where the real risk is

In WordPress, one common path saves an email with no proof at all: a signed-in person changes their own address. A front-end profile form or the REST API saves the new address, and nothing checks the new inbox.

That is where FluentCart puts the check. When the account holder changes the email without an inbox check, FluentCart marks the account as **unconfirmed**. An unconfirmed account cannot link guest records. The portal asks the holder to confirm the new address first.

Here is the full rule:

| How the account got its email | Trusted | Why |
|---|---|---|
| WordPress core registration | Yes | No password is set. Only the inbox owner can sign in, through the mailed link. |
| FluentCart created the account after a purchase | Yes | FluentCart generates the password and mails the set-password link. It signs the buyer in at once only for their first order on that email. |
| An admin or staff member set the email | Yes | A person with authority over the account chose the address. |
| The holder changed it through WordPress's confirmation link | Yes | WordPress mailed that link to the new address. |
| The holder changed it with no inbox check | **No** | Anybody can type any address. |
| The linked customer email differs from the account email | **No** | The change skipped every hook, for example a direct database edit. |

## Four cases

**A customer changes their own email.** Alex changes `alex@old.com` to `alex@new.com` in a profile form. FluentCart marks the account unconfirmed, and the portal asks Alex to confirm `alex@new.com`. After Alex clicks the link, FluentCart moves the contact email and links any guest orders for the new address.

**Someone types another person's email.** Jo signs in and changes the profile email to Sam's address. FluentCart marks Jo's account unconfirmed. Jo does not see Sam's orders, because the confirmation link goes to Sam's inbox.

**Staff fix a typo.** A customer writes to support: "I typed my email wrong." A staff member corrects it in WordPress admin. FluentCart trusts the change, and the customer sees their orders with no link to click.

**The account already has a customer record.** FluentCart links guest records automatically only when the account has none yet. If the account already has one and more guest records exist for the same email, the portal offers a confirmation link. FluentCart merges those records only after the customer clicks it.

## How we handle email changes and unconfirmed emails

Trusting registration is the easy half. Most of the code is about the other half: what happens when an email changes, and what an unconfirmed account can do while it waits.

### We catch the change before WordPress saves it

FluentCart listens to `wp_pre_insert_user_data`. That filter runs before WordPress writes the new email to the database. If the change is not trusted, FluentCart records the unconfirmed mark first.

The order matters. If we recorded the mark after the save, a second request could arrive in the gap, read the new email with no mark, and link guest records. A second check on `profile_update` catches any change that the first one missed.

### We ask who made the change

Two kinds of change are trusted, and they apply at once:

- **Staff made it.** The person who changed the email is not the account holder and can `edit_user` on that account. Staff authority stands in for inbox proof. A confirmation link would only lock the customer out of their own orders until they answered it.
- **WordPress confirmed it.** The holder changed the email through WordPress's own confirmation link (`newuseremail`), and FluentCart checks the hash against WordPress's pending change.

For a trusted change, the customer's contact email follows the account email immediately. Every other change gets the unconfirmed mark.

### What an unconfirmed account can and cannot do

While the mark is on the account:

- **It cannot link guest records.** FluentCart does not link a guest record that holds the new address. It also does not create a fresh customer record for that address, which would hide the guest history behind a new record.
- **The portal waits.** With **Customer email verification** set to **Required**, the portal and the customer API hide customer data, and checkout does not prefill saved addresses. The portal shows one action: confirm the address.
- **Old links stop working.** Recording the mark cancels any confirmation link that was already sent, and any merge still in progress. Changing the email away and back again still needs fresh proof.
- **The mark stays until proof arrives.** FluentCart does not compare the mark with the current email. If two requests change the email at the same time and leave the mark naming a different address, the account still counts as unconfirmed.

### The confirmation link is tied to one account

The portal mails a link to the new address. The link is built so that reading the inbox alone is not enough:

- The link is signed. It names the account, the customer record, the old address and the new address.
- It expires after 24 hours.
- Only the newest link works. Asking for a new link cancels the old one, and using a link consumes it.
- The customer must click it **while signed in to the same account**. A forwarded link does nothing in another person's hands.
- The portal limits how many links one account can request, and how many links one inbox can receive from any number of accounts. That stops an account from using FluentCart to flood somebody else's inbox.
- If another account already owns a customer record with that address, FluentCart sends no link. Staff resolve that conflict. It is never decided by whoever asks first.

### What confirming does

When the customer clicks a valid link, FluentCart does the work in one database transaction, with the account row locked:

- **First**, it checks the link again inside the lock, then consumes it.
- **Then** it merges every unlinked guest record that holds the address into the account's customer record: orders, subscriptions, download permissions, licenses, carts, addresses, labels and activity.
- **Then** it moves the contact email to the new address and fires `fluent_cart/customer_email_changed`.
- **Last**, it recounts the customer's stats and removes the unconfirmed mark.

A customer with many guest records does not wait on a slow page. FluentCart merges up to five records during the click. If there are more, it moves the rest to a background job, which works in batches and retries a failed batch up to three times.

### Other ways to prove the inbox

The confirmation link is one of four proofs:

- **A WordPress password reset.** FluentCart reads the reset key before WordPress consumes it and checks that the key is valid for this account. It accepts the proof only if the email is unchanged and the password actually changed.
- **A FluentAuth magic link or email code.** FluentAuth fires `fluent_auth/email_verified`, and FluentCart accepts it.
- **A change made by staff.**
- **The portal's confirmation link**, described above.

### A backstop for changes we never saw

A direct database edit, or a plugin that writes to the users table without hooks, skips all of the above. So FluentCart also compares the account email with the linked customer's contact email. If they differ, the account counts as unconfirmed, and the portal offers the confirmation link.

### The store setting

**Settings → Store Settings → Compliance → Customer email verification** controls what the portal shows while the customer has not confirmed yet. With **Required** (the default), the portal hides customer data until the customer confirms. With **Not required**, it shows the data already linked to the account. With either option, an unconfirmed email never links guest orders.

## The one rule the design relies on

FluentCart trusts a new account's email because WordPress makes sure that only the inbox owner can sign in to a new account. WordPress core keeps that rule, and so does every account that FluentCart creates.

Some registration forms in other plugins do not keep it. They let the visitor choose a password and sign in at once, with no email check. On such a form, a person can register with an address they do not own, and no plugin on the site can tell that account apart from the real owner's. Every feature that trusts the account email is affected, not only FluentCart.

If your site uses such a form, you have two options.

**Option 1: turn on email confirmation in that plugin.** Most membership and registration plugins have the option. This is the best fix, because it protects every plugin on the site.

**Option 2: tell FluentCart to ask for proof on new signups.** Add this to a small custom plugin or to your theme's `functions.php`:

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

The `Customer` check skips FluentCart's own account creation after a purchase. FluentCart links that buyer's record at `PHP_INT_MIN`, before this hook runs, so the buyer is not asked to confirm. A customer who sets the password from the WordPress email has already proved the inbox, so the mark clears with no extra step. The code uses FluentCart's internal classes, so check it after you update FluentCart.

## Hooks

**`fluent_cart/customer/trust_staff_email_change`** (filter). Returns `true` when another user who can `edit_user` made the email change. Return `true` to trust changes from your own tools. WP-CLI and cron run with no current user, so FluentCart does not trust them by default.

**`fluent_cart/customer/enable_email_claim`** (filter). Default `true`. Return `false` to turn off the portal's confirmation link. Unconfirmed accounts then stay unlinked until staff act.

**`fluent_auth/email_verified`** (FluentAuth action). FluentCart listens to it and accepts it as inbox proof.

## The trade-off, in one line

We check the email that nobody proved, and we do not make a real customer prove the same inbox twice. The design depends on one WordPress rule: a new account cannot sign in until its owner confirms the inbox. Keep that rule on your registration forms, and guest orders reach the right account with no extra friction.
