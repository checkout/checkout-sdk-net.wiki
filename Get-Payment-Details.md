You can retrieve the details of an existing payment by providing either the payment ID or Session IDs that are provided as a query string parameter in redirects back to your site for redirect payment methods such as 3D-Secure and Alternative Payment Methods (APMs):

#### Using Payment ID

```c#
GetPaymentResponse payment = await _api.Payments.GetAsync("pay_y3oqhf46pyzuxjbcn2giaqnb44");
```

#### Using Session ID

```c#
GetPaymentResponse payment = await _api.Payments.GetAsync("sid_ubfj2q76miwundwlk72vxt2i7q");
```

## Get Payment Response

The response includes the full details of the payment including its current status. If the payment source is _reusable_, such as a card, the response will include a source ID that can be used for subsequent payments. 

As the source type can vary you will need to cast to the appropriate type to obtain full details. Extension methods are provided for this purpose:

**Cards**

```c#
var card = payment.Source.AsCard();
SaveCardDetails(card.Id, card.Scheme, card.Last4, card.Fingerprint, card.ExpiryMonth, card.ExpiryYear);
```

**Alternative Payment Methods**

Since the response fields can vary for Alternative Payment Methods they are exposed as a dictionary type using the field names as per the [API Reference](https://api-reference.checkout.com).

```c#
var apm = payment.Source.AsApm();
SaveApmDetails(apm.Id, apm.Type, apm["iban"], apm["sofort_id"]);
```


### Obtaining Source Details

When a payment is successfully processed the response will include the payment source details. If the source is _reusable_, such as a card, the response will include a source ID that can be used for subsequent payments. 

Given the source type can vary you will need to cast to the appropriate type to obtain full details. Extension methods are provided for this purpose:

**Cards**

```c#
var card = paymentResponse.Payment.Source.AsCard();
SaveCardDetails(card.Id, card.Scheme, card.Last4, card.Fingerprint, card.ExpiryMonth, card.ExpiryYear);
```

**Alternative Payment Methods**

Since the response fields can vary for Alternative Payment Methods they are exposed as a dictionary type using the field names as per the [API Reference](https://api-reference.checkout.com).

```c#
var apm = paymentResponse.Payment.Source.AsApm();
SaveApmDetails(apm.Id, apm.Type, apm["iban"], apm["sofort_id"]);
```

