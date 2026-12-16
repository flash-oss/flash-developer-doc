---
description: >-
  Test common payout outcomes in UAT, as you build and exercise your integration
  solution against the full range of real-life withdrawal flows, statuses and
  webhooks before going live.
---

# Withdrawal outcomes simulation

To trigger a happy or unhappy path scenario, put the corresponding keyword in the `externalReference` field when you submit a withdrawal. The keyword instructs our system to automatically simulate that outcome instead of routing the withdrawal through the standard compliance and payout pipelines, which may require manual intervention by a compliance analyst.

{% hint style="warning" %}
**Recipient bank details in UAT**

Because UAT never moves real money, any valid [Australian BSB](https://bank.codes/australia-bsb-number/bank/) and account number will suffice for a successful payout simulation.

The one exception is a Flash Payments BSB, for example, 370-370. A payout to any Flash BSB is treated as a transfer to another Flash account, so that account **must exist** in UAT. If it does not, the payout is failed and refunded with the reason `Account not found` , and you receive `withdrawal_failed` followed by `withdrawal_refunded` instead of the outcome you were simulating.&#x20;
{% endhint %}

Typically, you want to adapt your system to handle the following common withdrawal scenarios:&#x20;

#### 1. Too long in the <mark style="color:orange;">REVIEWING</mark> status

If your withdrawal is in this status this means that we are doing an internal review of it. It happens occasionally when you trigger our monitoring rules. Sometimes we also send you a [Request for Information (RFI)](../../compliance/request-for-information/) by email and with the `rfi_created` webhook. If you get an RFI, answer it so that the review can continue. In other words, if there is a delay - it's on you. Because Flash Payments delivers all your transactions in real-time 24/7.

{% hint style="info" %}
Please always provide accurate [sender](../senders/#create-a-sender) and [recipient](../recipients/#create-a-recipient) information, including the full address, to prevent delays associated with internal compliance reviews on our side.

Sender and recipient addresses are automatically validated when a transaction is created. If the address cannot be verified, the transaction will be flagged for review by our Compliance team, resulting in processing delays. To help ensure smooth and timely processing, please always provide complete and accurate address details.
{% endhint %}

You can simulate the behaviour. Your `externalReference` must include this text: `HALT_AML`. For example: `"testing HALT_AML attempt 2"`. The withdrawal will get stuck in <mark style="color:orange;">`REVIEWING`</mark> forever.

#### 2. Fails AML and gets cancelled

We checked the data you sent us for withdrawal. We didn't like it. So we cancel it immediately.

You can simulate the behaviour. Your `externalReference` must include this text: `FAIL_AML`. For example: `"testing FAIL_AML attempt 4"`. The withdrawal will be cancelled next moment after you submit it.

#### 3. Passes AML and gets processed&#x20;

If our smart AML/TM checks stop your withdrawal for manual review, you can have it automatically pushed forward by including `PUSH_AML` in the `externalReference`. For example: `"testing PUSH_AML attempt 5"`.\
\
This enables the transaction to continue as if it were approved by the compliance analyst. It can be particularly useful during your integration testing activities and also help with UAT regression testing later.

If our checks stop the payout for review, the status becomes <mark style="color:orange;">`REVIEWING`</mark>, and you receive `withdrawal_reviewing`. If our checks do not stop the payout, `PUSH_AML` has no effect.

#### 4. Request for Information (RFI) is initiated by the Flash Compliance Team

Whenever our Compliance team needs more details about specific withdrawal, you’ll receive an email with a link to the RFI form. The withdrawal will sit in <mark style="color:orange;">`REVIEWING`</mark> until you respond to the RFI via the link in the email and a compliance analyst marks it satisfactory.

You can simulate the behaviour by including `SEND_RFI` text into the `externalReference` For example: `"testing SEND_RFI attempt 3"`.  The withdrawal stays in <mark style="color:orange;">`REVIEWING`</mark> until you respond to the RFI. You receive `rfi_created`, but not `withdrawal_reviewing`. At that point, we will review your submission and provide feedback, and then manually push the transaction forward. The primary goal of this test is to familiarize your team with our RFI process and address any questions beforehand, ensuring a smooth transition to production.

{% hint style="info" %}
Requires at least one active member with the `compliance` access role on your account. Otherwise we do not create an RFI. We cancel the withdrawal with the `TECHNICAL_ISSUE` code, and you receive `withdrawal_cancelled`.
{% endhint %}

#### 5. Recipient bank rejects the money

A common scenario in the Australian domestic payment system involves a transaction that appears successful initially, but is later reversed by the recipient’s bank—sometimes days after processing. This can happen for various reasons, such as an invalid or closed account number, an account in the wrong currency, or other account-related issues.

You can simulate the behaviour. Your `externalReference` must include this text: `FAIL_ACC`. For example: `"testing FAIL_ACC attempt 8"`. The status becomes `PENDING`, then `FAILED` and `REFUNDED`. You receive `withdrawal_pending`, `withdrawal_failed` and `withdrawal_refunded`, but not `withdrawal_completed`.
