---
description: >-
  Send money from your Flash Payments balances to Australian bank accounts or
  internationally per your approved use case.
---

# Withdraw funds

To make a withdrawal, you need to execute the `createWithdrawal` mutation as below.

{% hint style="info" %}
You must have enough [balance](../../accounts/master-balance/) in your account for the chosen `currency` to make a withdrawal.
{% endhint %}

{% tabs %}
{% tab title="JavaScript" %}
<pre class="language-javascript"><code class="lang-javascript"><strong>const bodyJSON = {
</strong>  variables: {
    input: {
      amount: 1000,
      currency: "AUD",
      sender: {
        companyName: "Acme LLC",
        address: {
          street: "1 Jon St PORTLAND VA 54321",
          country: "US",
        },
      },
      recipient: {
        bsb: "802919",
        accountNo: "123123123",
        companyName: "Acme Pty Ltd",
        currency: "AUD",
        accountIdType: "BSB",
        address: {
          street: "1 Main St SYDNEY NSW 2000",
          country: "AU",
        },
      },
      externalReference: "invoice #1234",
      externalId: "12344321",
      idempotencyKey: "12344321",
    },
  },
  query: `
 mutation ($input: CreateWithdrawalInput!) { 
  createWithdrawal(input: $input) { 
    success code message withdrawal { 
      id status amount currency 
    } 
  } 
}`,
};  
</code></pre>
{% endtab %}

{% tab title="GraphQL Query" %}
```graphql
mutation($input: CreateWithdrawalInput!) {
  createWithdrawal(input: $input) {
    success
    code
    message
    withdrawal {
      id
      status
      amount
      currency
    }
  }
}
```
{% endtab %}

{% tab title="Variables" %}
```javascript
{
  "input": {
    "amount": 1000,
    "currency": "AUD",
    "sender": {
      "companyName": "Acme LLC",
      "address": {
        "street": "1 Jon St PORTLAND VA 54321",
        "country": "US"
      }
    },
    "recipient": {
      "bsb": "802919",
      "accountNo": "123123123",
      "companyName": "Acme Pty Ltd",
      "currency": "AUD",
      "accountIdType": "BSB",
      "address": {
        "street": "1 Main St SYDNEY NSW 2000",
        "country": "AU"
      }
    },
    "externalReference": "invoice #1234",
    "externalId": "12344321",
    "idempotencyKey": "12344321"
  }
}
```
{% endtab %}

{% tab title="Response" %}
```javascript
{
  "data": {
    "createWithdrawal": {
      "success": true,
      "code": "SUCCESS",
      "message": "Withdrawal was created",
      "withdrawal": {
        "id": "6904332f42b934e1954a734e",
        "status": "INITIALISED",
        "amount": 1000,
        "currency": "AUD"
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

### Payment reference - `externalReference`

Arbitrary text, which will be seen in the ultimate recipient's bank statement. E.g. `"invoice #123"`. Will be eventually truncated to `18` ASCII chars if delivered via Australia's old (DE, Direct Entry) payment system. However, if you choose to use the real-time NPP network, then the maximum length is `280` chars.

### Recipient - `recipient` object or `recipientId`

You can either [pre-create recipients](../recipients/#create-a-recipient) and provide us with the `recipientId` or submit a valid `recipient` object directly to `createWithdrawal` as shown in the above example. We recommend the latter where possible, as you won’t need to send an extra HTTP request. Please note that a new recipient record won’t be created in this case.

{% hint style="info" %}
Please also note that the recipient's Australian `accountIdType` must be either `BSB` or `PAYID`
{% endhint %}

### Sender - `sender` object, `senderId`, `subClientId` , or neither

Just like submitting recipient information, you can either [pre-create a sender](../senders/#create-a-sender) and provide us with the `senderId` or directly submit a valid `sender` object to `createWithdrawal` as shown in the above example. Please note that a new sender record won’t be created in the latter case.

A `sender` object submitted this way cannot carry principals either. To attach [principals](../senders/sender-principals.md) to a company sender, create it with `createSender` first and pass its `senderId`.\
\
Alternatively, if your account is configured to disburse funds **on behalf of** your [sub-clients](../../accounts/virtual-account-numbers/), you may provide us with the `subClientId` and the withdrawal created will be linked to that sub-client. In this case the sub-client will be used as the sender and reported to the government.

To use `subClientId` as the sender for your withdrawal, please execute the `createWithdrawal` mutation as below.

{% tabs %}
{% tab title="JavaScript" %}
```javascript
const bodyJSON = {
  variables: {
    input: {
      amount: 1000, 
      currency: "AUD",
      externalReference: "invoice #1234",
      recipient: {
        bsb: "802919",
        accountNo: "123123123",
        companyName: "Acme Pty Ltd",
        currency: "AUD",
        accountIdType: "BSB",
        address: {
          street: "1 Main St SYDNEY NSW 2000",
          country: "AU",
        },
      },
      subClientId: "3fbj71b1dc328d56g94g9375",
      externalId: "123443212",
      idempotencyKey: "123443212",
    },
  }, 
  query: ` 
mutation ($input: CreateWithdrawalInput!) {
  createWithdrawal(input: $input) {
    success code message    
    withdrawal {
      id status amount currency    
    }  
  }
}`,
};
```
{% endtab %}

{% tab title="GraphQL Query" %}
```graphql
 mutation($input: CreateWithdrawalInput!) {
  createWithdrawal(input: $input) {
    success
    code
    message
    withdrawal {
      id
      status
      amount
      currency
    }
  }
}
```
{% endtab %}

{% tab title="Variables" %}
```javascript
 { 
    "input": {
      "amount": 1000,
      "currency": "AUD",
      "externalReference": "invoice #1234",
      "recipient": {
        "bsb": "802919",
        "accountNo": "123123123",
        "companyName": "Acme Pty Ltd",
        "currency": "AUD",
        "accountIdType": "BSB",
          "address": {
            "street": "1 Main St SYDNEY NSW 2000",
            "country": "AU"
          }
       },
      "subClientId": "3fbj71b1dc328d56g94g9375",
      "externalId": "123443212",
      "idempotencyKey": "123443212"
    }
}
```
{% endtab %}

{% tab title="Response" %}
```javascript
{
  "data": {
    "createWithdrawal": {
      "success": true,
      "code": "SUCCESS",
      "message": "Withdrawal was created",
      "withdrawal": {
        "id": "60711af8c078ba061f623531",
        "status": "INITIALISED",
        "amount": 1000,
        "currency": "AUD"
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
We are legally obliged to collect the actual sender and beneficiary details. Please do not send us intermediate organisation details such as exchanges, banks, gateways, etc.

If it is an intermediate, see [Instructing Institutions](withdraw-funds.md#instructing-institutions) below instead.

Please always send us the ultimate sender and recipient. If sending funds to yourself, please provide your own details. See the schema in [Playground](https://api.uat.flash-payments.com.au/) for other recipient details options.

If sending funds from yourself, there's an option to use your company's Flash account details as sender by default. Please consider the example below.
{% endhint %}

If your company is the ultimate sender for a withdrawal, you can skip both the `senderId` (or `sender` object) and `subClientId`. In this situation, we will use your company’s Flash account as the sender for the transaction. Please note that a new sender record will not be created in this case.

Please execute the following `createWithdrawal` mutation to use your company's Flash account details as sender.

{% tabs %}
{% tab title="JavaScript" %}
```javascript
const bodyJSON = {
  variables: {
    input: {
      amount: 500, 
      currency: "AUD",
      externalReference: "invoice #123",
      recipient: {
        bsb: "802919",
        accountNo: "123123123",
        companyName: "Acme Pty Ltd",
        currency: "AUD",
        accountIdType: "BSB",
        address: {
          street: "1 Main St SYDNEY NSW 2000",
          country: "AU",
        },
      },
      externalId: "1234567890",
      idempotencyKey: "0987654321",
    },
  }, 
  query: ` 
mutation ($input: CreateWithdrawalInput!) {
  createWithdrawal(input: $input) {
    success code message    
    withdrawal {
      id status amount currency
      sender {
        firstName lastName companyName    
      }  
    }
  }
}`,
};
```
{% endtab %}

{% tab title="GraphQL Query" %}
```graphql
 mutation($input: CreateWithdrawalInput!) {
  createWithdrawal(input: $input) {
    success
    code
    message
    withdrawal {
      id
      status
      amount
      currency
      sender {
        firstName 
        lastName 
        companyName    
      }
    }
  }
}
```
{% endtab %}

{% tab title="Variables" %}
```javascript
 { 
    "input": {
      "amount": 500,
      "currency": "AUD",
      "externalReference": "invoice #123",
      "recipient": {
        "bsb": "802919",
        "accountNo": "123123123",
        "companyName": "Acme Pty Ltd",
        "currency": "AUD",
        "accountIdType": "BSB",
          "address": {
            "street": "1 Main St SYDNEY NSW 2000",
            "country": "AU"
          }
       },
      "externalId": "1234567890",
      "idempotencyKey": "0987654321"
    }
}
```
{% endtab %}

{% tab title="Response" %}
```javascript
{
  "data": {
    "createWithdrawal": {
      "success": true,
      "code": "SUCCESS",
      "message": "Withdrawal was created",
      "withdrawal": {
        "id": "67cb69f2ee6c254315bb1c3d",
        "status": "INITIALISED",
        "amount": 500,
        "currency": "AUD",
        "sender": {
          "firstName": "John",
          "lastName": "Smith",
          "companyName": "Smith Consulting Pty Ltd"
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

### Withdrawals for joint sub-clients <a href="#user-content-joint-sub-clients" id="user-content-joint-sub-clients"></a>

For a [`JOINT` sub-client,](../../accounts/virtual-account-numbers/create-sub-clients/joint-vans.md) you can also tell us which account holder is sending the money. Send the `sender` object together with the `subClientId`, with the `firstName` and `lastName` of that holder, the same as in `accountHolders`. If two account holders have the same names, also send the `email` or the `mobile` of that holder. We use the details we already have for that holder, so you do not need to send them again. Without `sender`, the joint sub-client itself is the sender.

If `sender` does not match an account holder, no withdrawal is created and the reply has the code `ACCOUNT_HOLDER_NOT_FOUND`. If the names match more than one account holder, and you sent no `email` or `mobile` that matches one of them, the code is `MULTIPLE_ACCOUNT_HOLDERS`.

In the example below, Emily Smith withdraws AUD 1,000. She is one of the two account holders of a joint sub-client.

{% tabs %}
{% tab title="JavaScript" %}
```javascript
const bodyJSON = {
  variables: {
    input: {
      amount: 1000,
      currency: "AUD",
      externalReference: "invoice #1234",
      recipientId: "60711a5ec078ba061f62352b",
      subClientId: "690862b1c4f2a93d7e5f1a20",
      sender: {
        firstName: "Emily",
        lastName: "Smith",
      },
      externalId: "123443212",
      idempotencyKey: "123443212",
    },
  },
  query: `
mutation ($input: CreateWithdrawalInput!) {
  createWithdrawal(input: $input) {
    success code message
    withdrawal {
      id status amount currency
      sender {
        firstName middleName lastName dob accountName email mobile
        address {
          building street suburb state postcode country
        }
      }
      subClient {
        id fullName clientType
      }
    }
  }
}`,
};
```
{% endtab %}

{% tab title="GraphQL Query" %}
```graphql
 mutation($input: CreateWithdrawalInput!) {
  createWithdrawal(input: $input) {
    success
    code
    message
    withdrawal {
      id
      status
      amount
      currency
      sender {
        firstName
        middleName
        lastName
        dob
        accountName
        email
        mobile
        address {
          building
          street
          suburb
          state
          postcode
          country
        }
        # more properties available, see API schema
      }
      subClient {
        id
        fullName
        clientType
      }
    }
  }
}
```
{% endtab %}

{% tab title="Variables" %}
```javascript
 {
  "input": {
    "amount": 1000,
    "currency": "AUD",
    "externalReference": "invoice #1234",
    "recipientId": "60711a5ec078ba061f62352b",
    "subClientId": "690862b1c4f2a93d7e5f1a20",
    "sender": {
      "firstName": "Emily",
      "lastName": "Smith"
    },
    "externalId": "123443212",
    "idempotencyKey": "123443212"
  }
}
```
{% endtab %}

{% tab title="Response" %}
```javascript
{
  "data": {
    "createWithdrawal": {
      "success": true,
      "code": "SUCCESS",
      "message": "Withdrawal was created",
      "withdrawal": {
        "id": "60711af8c078ba061f623531",
        "status": "INITIALISED",
        "amount": 1000,
        "currency": "AUD",
        "sender": {
          "firstName": "Emily",
          "middleName": null,
          "lastName": "Smith",
          "dob": "1981-03-04",
          "accountName": "Duncan Brian Smith and Emily Smith",
          "email": "emily.smith@example.com",
          "mobile": "+61 422 832 842",
          "address": {
            "building": "25",
            "street": "Moore St",
            "suburb": "Waterloo",
            "state": "NSW",
            "postcode": "2017",
            "country": "AU"
          }
        },
        "subClient": {
          "id": "690862b1c4f2a93d7e5f1a20",
          "fullName": "Duncan Brian Smith and Emily Smith",
          "clientType": "JOINT"
        }
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

### Instructing Institutions

An 'instructing institution' is another payment agent that instructed you to make this withdrawal. Send it whenever you make the withdrawal on behalf of such an institution. See [Institutions](../institutions.md) for how to create, update and query them.

{% hint style="info" %}
An instructing institution can be identified by its `bic` or its `lei`. Please add at least one of them to every institution you use. See [BIC and LEI](../institutions.md#user-content-bic-and-lei).
{% endhint %}

#### Using existing institutions `instructingInstitutionId`

Send the `id` of an institution you created earlier in Flash Connect or with [`createInstitution`](../institutions.md#creating-institutions). The withdrawal is rejected with `INSTITUTION_NOT_FOUND` when none of your institutions has this `id`, and with `BANNED_INSTITUTION` when the institution does not meet our compliance requirements.

#### Create institutions on the fly using the `instructingInstitution` field

Send the institution details inside the withdrawal instead of creating the institution first. Before we create it, we look for one of yours that already matches:

* by `instructingInstitution.externalId`
* by `instructingInstitution.businessNumber` and `instructingInstitution.address.country`
* by `instructingInstitution.legalName` and `instructingInstitution.address.country`

When we find one, we use it for the withdrawal and apply the details you sent to it in the background, at most once a day per institution. This is also a way to add a `bic` or `lei` to an institution you already have.

The `instructingInstitution` object accepts the same fields as [`createInstitution`](../institutions.md#creating-institution-example).

```javascript
const bodyJSON = {
  variables: {
    input: {
      amount: 1000,
      currency: "AUD",
      // ...recipient, sender, and the other withdrawal fields...
      instructingInstitution: {
        legalName: "Intermediate Institution Ltd",
        lei: "5493001KJTIIGC8Y1R12",
        website: "example.com",
        businessNumber: "A39477669937",
        address: {
          street: "203 Business Street",
          suburb: "Sydney",
          state: "NSW",
          postcode: "2000",
          country: "AU",
        },
      },
    },
  },
  query: `
mutation ($input: CreateWithdrawalInput!) {
  createWithdrawal(input: $input) {
    success code message
    withdrawal {
      id status amount currency
    }
  }
}`,
};
```

### Callback (aka [Webhook](../../basics/webhooks/adhoc-webhooks.md)) URI

We recommend against continuous polling for withdrawal status changes. Instead, please use `callbackUri`.

The optional `callbackUri` will be invoked several times during the processing of a withdrawal. These callbacks will usually occur soon (within several seconds) after the initial create withdrawal call - but may be delayed in some cases. The example JSON payloads can be found on the [Webhooks page](../../basics/webhooks/#example-payloads).

{% hint style="danger" %}
**Security note**

The callback (aka [webhook](../../basics/webhooks/adhoc-webhooks.md)) endpoint URI can be invoked by anyone on the internet. Thus opening up a potential attack vector. See [Webhooks](../../basics/webhooks/adhoc-webhooks.md) page to secure your data properly.
{% endhint %}
