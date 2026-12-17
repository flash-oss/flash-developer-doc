---
description: Deposit processing statuses
---

# Deposit statuses

Upon detecting a deposit in a Flash Payments Virtual Account Number (VAN), we immediately record it as a deposit in our system.

The status of a successful deposit goes through the following lifecycle

`INITIALISED`-><mark style="color:orange;">`REVIEWING`</mark><mark style="color:orange;">→</mark>`CONFIRMED`

If you choose to reject a deposit, its status goes through the following lifecycle instead:

`INITIALISED`-><mark style="color:orange;">`REVIEWING`</mark><mark style="color:orange;">→</mark>`CONFIRMED`→`REFUNDING`→`REFUNDED`

{% hint style="warning" %}
The <mark style="color:orange;">REVIEWING</mark> is an **optional** action by Flash Payments Compliance team. Occasionally we pick some transactions for extended AML/CT review. Most transactions do not ever get into the <mark style="color:orange;">REVIEWING</mark> status.
{% endhint %}

If Flash Payments Compliance choose to reject a deposit, its status lifecycle goes through following stages:

`INITIALISED`→<mark style="color:orange;">`REVIEWING`</mark>→`REFUNDING`→`REFUNDED`&#x20;

If Flash Payments Compliance cancels a deposit, its status goes through these stages instead. This also happens when you decline the RFI of the deposit, or do not answer it before its `deadline`. We send the `deposit_cancelled` webhook:

`INITIALISED`→<mark style="color:orange;">`REVIEWING`</mark>→`CANCELLED`

If the bank rejects a refund, the status becomes `FAILED`, and the amount goes back to your balance. We do not send a webhook for `FAILED`, so check refunds with the [deposit](query-deposits.md#query-deposit-by-id) query.

`REFUNDING`→`FAILED`

Some deposits are `CONFIRMED` at once, for example a deposit from another Flash account. For these deposits, you receive only `deposit_cleared`.
