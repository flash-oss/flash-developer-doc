---
description: Ensuring bank details are correct
---

# Bank information

Use the `bankInfo` query to find the bank behind a bank code or an account number. The query returns `null` if no bank is found.

{% hint style="warning" %}
Before you use `bankInfo`, accept the Bank Info disclaimer in Flash Connect. If you do not accept it, the query returns the `BANK_INFO_API_DISABLED` error.
{% endhint %}

### Codes you can look up

Send exactly one of these fields in `input`. Send the code with no spaces and with capital letters.

| Field   | Code                             | Format                                                          | Example                  |
| ------- | -------------------------------- | --------------------------------------------------------------- | ------------------------ |
| `bsb`   | Australian BSB                   | 6 digits                                                        | `082024`                 |
| `bic`   | BIC (SWIFT code)                 | 8 or 11 letters and digits                                      | `DEUTDEFF`               |
| `iban`  | IBAN                             | 15 to 34 letters and digits                                     | `GB82WEST12345698765432` |
| `ifsc`  | Indian IFSC                      | 4 letters, a zero, then 6 letters or digits                     | `HDFC0000001`            |
| `clabe` | Mexican CLABE                    | 18 digits                                                       | `002010077777777771`     |
| `ncc`   | New Zealand bank and branch code | 6 digits: 2 for the bank, 4 for the branch                      | `010001`                 |
| `rtn`   | US ABA routing number            | 9 digits                                                        | `021000021`              |
| `crn`   | Canadian routing number          | `XXXXX-YYY` (transit, then institution) or 9 digits `0YYYXXXXX` | `00011-001`              |

### Billing

* BSB lookups are free.
* Other lookups are billable. The first 1,000 each month are free.
* A repeat lookup of the same code on the same day (UTC) is not billed.

### Response

`BankInfo` has the bank `name`, its `bic`, its `address` and the `branch` name. You get `branch` only if the code identifies a branch, e.g. a BSB or an IFSC.

### Examples

Validate BSB

{% tabs %}
{% tab title="JavaScript" %}
```javascript
const bodyJSON = {
  variables: {
    input: {
      bsb: "012622",
    },
  }, 
  query: `
query ($input: BankInfoQueryInput!) {
  bankInfo(input: $input) {
    name 
    address {
      building street suburb state country postcode
    }
  }
}`,
};
```
{% endtab %}

{% tab title="GraphQL Query" %}
```graphql
query($input: BankInfoQueryInput!){
  bankInfo(input: $input) {
    name
    address {
      building
      street
      suburb
      state
      country
      postcode
    }
  }
}
```
{% endtab %}

{% tab title="Variables" %}
```javascript
 {
  "input": {
    "bsb": "012622"
  }
}
```
{% endtab %}

{% tab title="Response" %}
```javascript
{
  "data": {
    "bankInfo": {
      "name": "ANZ",
      "address": {
        "building": null,
        "street": "Shop 1  Westfield Shopping Ctr",
        "suburb": "Figtree",
        "state": "NSW",
        "country": "AU",
        "postcode": "2525"
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

Validate BIC

{% tabs %}
{% tab title="JavaScript" %}
```javascript
const bodyJSON = {
  variables: {
    input: {
      bic: "BARCGB22",
    },
  }, 
  query: `
query ($input: BankInfoQueryInput!) {
  bankInfo(input: $input) {
    name 
    address {
      building street suburb state country postcode
    }
  }
}`,
};
```
{% endtab %}

{% tab title="GraphQL Query" %}
```graphql
query($input: BankInfoQueryInput!){
  bankInfo(input: $input) {
    name
    address {
      building
      street
      suburb
      state
      country
      postcode
    }
  }
}
```
{% endtab %}

{% tab title="Variables" %}
```javascript
 {
  "input": {
    "bic": "BARCGB22"
  }
}
```
{% endtab %}

{% tab title="Response" %}
```javascript
{
  "data": {
    "bankInfo": {
      "name": "BARCLAYS BANK PLC",
      "address": {
        "building": null,
        "street": "1 CHURCHILL PLACE, CANARY WHARF London",
        "suburb": "London",
        "state": null,
        "country": "GB",
        "postcode": "E14 5HP"
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

Validate IBAN

{% tabs %}
{% tab title="JavaScript" %}
```javascript
const bodyJSON = {
  variables: {
    input: {
      iban: "DE59500105178646768962",
    },
  }, 
  query: `
query ($input: BankInfoQueryInput!) {
  bankInfo(input: $input) {
    name 
    address {
      building street suburb state country postcode
    }
  }
}`,
};
```
{% endtab %}

{% tab title="GraphQL Query" %}
```graphql
query($input: BankInfoQueryInput!){
  bankInfo(input: $input) {
    name
    address {
      building
      street
      suburb
      state
      country
      postcode
    }
  }
}
```
{% endtab %}

{% tab title="Variables" %}
```javascript
 {
  "input": {
    "iban": "DE59500105178646768962"
  }
}
```
{% endtab %}

{% tab title="Response" %}
```javascript
{
  "data": {
    "bankInfo": {
      "name": "ING-DIBA AG (RETAIL BANKING)",
      "address": {
        "building": null,
        "street": "THEODOR-HEUSS-ALLEE 2 Frankfurt Am Main",
        "suburb": "Frankfurt Am Main",
        "state": null,
        "country": "DE",
        "postcode": "60486"
      }
    }
  }
}
```
{% endtab %}
{% endtabs %}

