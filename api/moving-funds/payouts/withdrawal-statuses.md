---
description: Withdrawal processing statuses
---

# Withdrawal statuses

1. You create a withdrawal. Your **balance goes down** by the withdrawal amount plus fee.\
   `INITIALISED`
   1. We might internally review the transaction.\
      `INITIALISED`-> <mark style="color:orange;">`REVIEWING`</mark>
   2. If review goes well it will become pending.\
      <mark style="color:orange;">`REVIEWING`</mark>→ `PENDING`
   3. Otherwise it gets cancelled.\
      <mark style="color:orange;">`REVIEWING`</mark>→ `CANCELLED`
   4. Our automated checks can also cancel it at once, with no review.\
      `INITIALISED` → `CANCELLED`
2. The transaction is sent to the recipient bank for processing.\
   `INITIALISED` → `PENDING`&#x20;
   * If the recipient account is with Flash Payments, for example the virtual account of another Flash client, no other bank is involved. The payout completes at once (`INITIALISED` → `CONFIRMED`), without the `PENDING` status and without the `withdrawal_pending` webhook.
3. `PENDING` →
   * `CONFIRMED` - _the recipient bank has the money now_. Does not mean the beneficiary account number was credited though. Mostly _**FINAL status**_. Except when bank decides to return the funds, the withdrawal gets refunded (see step 4).
   * `FAILED` - NOT FINAL status. Depending on the processing error we have three scenarios now.
     * `REFUNDED` - see step 4 below.
     * `CANCELLED` - manual action. Your **balance goes up** by the amount, Flash Payments keeps the fee. _**FINAL status.**_
     * `PENDING` - rare case, only when our operations team re-submits the payout by hand after fixing the cause. We never do this automatically, and we contact you first. See the [Payouts FAQ](payouts-faq.md#q-does-flash-ever-move-a-payout-from-failed-back-to-pending).
4.  The recipient bank rejected the payout or accepted it and later returned it.

    * `PENDING` → `FAILED` → `REFUNDED` (rejected)
    * `PENDING` → `CONFIRMED` → `FAILED` → `REFUNDED`  (first accepted then later returned)

    Either case results in an automatic refund. Your **balance goes up** by the refunded amount, usually the full withdrawal amount. The `withdrawal_refunded` webhook gives it in `refundAmount`. Flash Payments keeps the fee. _**FINAL status.**_

{% hint style="warning" %}
The <mark style="color:orange;">REVIEWING</mark> is an **optional** action by Flash Payments Compliance team. Occasionally we pick some transactions for extended AML/CT review. Most transactions do not ever get into the <mark style="color:orange;">REVIEWING</mark> status.
{% endhint %}

### Most common status transitions

#### The happiest path

The payout passed our automated compliance checks and was processed successfully:

`INITIALISED`→`PENDING`→`CONFIRMED`

#### Happy path

The payout was successfully processed after a manual compliance review:

`INITIALISED`→<mark style="color:orange;">`REVIEWING`</mark><mark style="color:orange;">→</mark>`PENDING`→`CONFIRMED`

#### Unhappy paths

Recipient bank accepts the payout but then returns it:

`INITIALISED`→`PENDING`→`CONFIRMED`→`FAILED`→`REFUNDED`

Recipient bank rejects the payout:

`INITIALISED`→`PENDING`→`FAILED`→`REFUNDED`

Flash Payments Compliance team rejects the payout:

`INITIALISED`→<mark style="color:orange;">`REVIEWING`</mark>→`CANCELLED`
