---
description: How to secure your callback endpoints
---

# Ad hoc webhooks

When [sending a payment](../../fx/payments/send-funds.md), [creating a local withdrawal](../../moving-funds/payouts/withdraw-funds.md) or [ordering a conversion](../../fx/conversions/) you can provide us a webhook (callback) URI - `callbackUri`. Use an `https://` address. We call it when the status of the payment, withdrawal or conversion changes. If your endpoint does not reply with a 2xx status, we try again after 6, 60 and 600 seconds, like regular webhooks. Then we stop.

### Signature and headers

Every call to your `callbackUri` carries the same headers as a regular webhook:

| Header               | Description                                                                                   |
| -------------------- | --------------------------------------------------------------------------------------------- |
| `flashfx-signature`  | HMAC-SHA256 of the raw request body, Base64-encoded, using the secret of your ad hoc webhook. |
| `flashfx-request-id` | A unique ID of this event. Each retry has the same ID.                                        |

The body is the same as the body of a regular webhook. See the examples in [Webhooks](./). If you also have a regular webhook for the event, you receive both.

Find the secret in Flash Connect → Webhooks, in the "Ad hoc webhooks (callbackUri)" record. We create the record when we send your first ad hoc webhook, so the secret is not available before that. The record lists the attempts and the response code of your server. It cannot be edited.\
\
If you delete the record, the retries that are pending stop and its attempts are no longer shown. The next ad hoc webhook creates a new record with a new secret.

Verify the signature the same way as for [regular webhooks](regular-webhooks.md). The `callbackUri` must resolve to a public IPv4 address.

### Your own signature (optional)

You can also generate and add your own `?signature=ASecretPerPaymentKey` query to your `callbackUri` to make sure it's Flash Payments calling your webhook endpoint. For example:

```
https://my-webhooks.example.com/flash-payments?signature=oZaDlmfXbdXSKCnuWrvos2ImVBFX2Ru5
```

To avoid storing the signatures in a database we recommend generating them on the fly using a strong hash function or any kind of cryptography.\
\
The attempts in Flash Connect show the full `callbackUri`, with your `signature` value.

#### Example

{% hint style="info" %}
This is just an example. Feel free to sign your URLs the way you want.
{% endhint %}

You would need to implement two functions.

1. Function to generate "signature".
2. Function to verify the "signature".

#### Generating signatures

Node.js pseudo code to generate a signature in your integration code.

```javascript
const secret = "abcdefg";
function generateSignature(string) {
  return require("node:crypto")
    .createHmac("sha256", secret) // your secret key
    .update(string)
    .digest("hex"); // Base64 can contain "+", and a URL query reads "+" as a space
}

const signature = generateSignature(stringIdFromMyDatabase);
const callbackUri = 
  "https://my-webhooks.example.com/flashfx?signature=" + signature;
const externalId = stringIdFromMyDatabase;

// Use both callbackUri and externalId when creating transfers with Flash Payments API
```

The code above creates a `callbackUri` and `externalId` variables. Use both of them when creating a transfer in Flash Payments API.

#### Verifying signatures

Node.js pseudo code of your webhook HTTP request handler.

```javascript
function myCallbackEndpointHandler(req, res) {
  const signature = req.query.signature;
  const stringIdFromMyDatabase = req.body.externalId;
  
  if (generateSignature(stringIdFromMyDatabase) !== signature) {
    console.error("Security warning! Webhook endpoint received bad data", req);
    res.sendStatus(500);
    return;
  }
  
   res.sendStatus(200);
   
  // continue with the webhook processing
}
```
