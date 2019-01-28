You can retrieve the details of an existing payment by providing either the payment ID or Session IDs that are provided as a query string parameter in redirects back to your site for redirect payment methods such as 3D-Secure and Alternative Payment Methods (APMs):

#### Using Payment ID

```c#
GetPaymentResponse payment = await _api.Payments.GetAsync("pay_y3oqhf46pyzuxjbcn2giaqnb44");
```

#### Using Session ID

```c#
GetPaymentResponse payment = await _api.Payments.GetAsync("sid_ubfj2q76miwundwlk72vxt2i7q");
```

## Handling the response

The response includes the full details of the payment including its current status and an `Approved` flag indicating whether the Authorization or Capture was successful. This should always be used to determine the success of a payment rather than building any logic around response codes. 

If the payment source is _reusable_, such as a card, the response will include a source ID that can be used for subsequent payments. 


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

### Handling declines

With non-redirect payment methods, the initial payment response includes the response code and summary indicating the reason for decline. 

For redirect payment methods such as 3D-Secure payments, using the Session ID to obtain the details of the payment  will include the Authorization action details:

```c#
GetPaymentResponse payment = await _checkoutApi.Payments.GetAsync(sessionId);
if (!payment.Approved)
{
    var declineReason = payment.GetAuthorizationAction().ResponseSummary;
}
```