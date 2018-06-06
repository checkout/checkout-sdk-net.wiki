The Checkout.com SDK for .NET makes it easy for .NET developers to consume Checkout.com APIs from their .NET Framework and .NET Core applications.

We have tried to make the SDK as intuitive as possible, staying as close to our [API specification](https://docs.checkout.com/reference) as possible.

## Installing the SDK

The SDK can be installed from [NuGet](https://www.nuget.org/packages/CheckoutSDK). We also publish unstable builds to [MyGet](https://www.myget.org/feed/checkout/package/nuget/CheckoutSDK).

## Quickstart

To start making API requests you need to create an instance of `CheckoutApi` providing your Checkout.com secret API key:

```c#
var api = CheckoutApi.Create("sk_70d144d5-92bd-4040-83cf-faeb978b3d75", true);
```

The second parameter determines whether the SDK will use our Sandbox API (default) or Production. For testing purposes you should use Sandbox.

See [[Configuration]] for more details on how to configure the SDK.

`CheckoutApi` provides access to each of our API resources, for example:

```c#
var tokenResponse = await api.Tokens.RequestAsync(...);
var paymentResponse = await api.Payments.RequestAsync(...);
``` 

## General Usage

All API operations return an `ApiResponse` or `ApiResponse<TResult>` that provides access to the underlying HTTP status code and result object where applicable.

To make the SDK as intuitive as possible, each API operation will typically have a corresponding request and response type. For example:

```c#
var refundRequest = new RefundRequest { Amount = 100 };
ApiResponse<RefundResponse> response = await api.Payments.RefundAsync("pay_xxx", refundRequest);
var actionId = response.Result.ActionId;
```

All parameters required by our API must be passed in the request object constructor. All optional parameters are set using property setters.

For detailed examples, please see [[API Resources]].

### Error Handling

If you send invalid data to our APIs we return a `HTTP 422` response with a JSON error similar to the following:

```json
{
  "request_id": "b20f81ac-e6e7-40a2-b048-92e319da030c",
  "error_type": "request_invalid",
  "error_codes": [
    "payment_source_required"
  ]
}
```

The error details can be accessed from `ApiResponse.Error` or `ApiResponse<TResult>.Error`. We recommend you check `HasError` on the response before proceeding with any other processing.

```c#
var apiResponse = await api.Payments.RequestAsync(paymentRequest);
if (apiResponse.HasError)
    return ShowError(apiResponse.Error.ErrorCodes);

// proceed
```

