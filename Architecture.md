Our goal is to give developers a "super happy path" to consuming the Checkout.com APIs. As such only your Checkout.com API key is required to get started and we configure all of the SDK's dependencies automatically.

If you require more control over how the SDK works you can override any of its internal dependencies, either by skipping our factory methods and constructing the `CheckoutApi` yourself or by using dependency injection.

## SDK structure

The SDK is organized according to our top level [API resources](https://docs.checkout.com/reference):

```
- Payments
- Tokens
- Webhooks
- Events 
- etc.
```

Each API resource has a corresponding resource client, for example `PaymentsClient`. To avoid having to initialize each of these individual clients and to aid discovery, all of these clients are available from `CheckoutApi`:

```c#
var api = CheckoutApi.Create("sk_70d144d5-92bd-4040-83cf-faeb978b3d75", sandbox: true);

var paymentRequest = new PaymentRequest<TokenSource>(new TokenSource("tok_ubfj2q76miwundwlk72vxt2i7q"), Currency.USD, 999);
var apiResponse = await api.Payments.RequestAsync(paymentRequest);
```

As we introduce new APIs, `CheckoutApi` will be extended to provide access to the corresponding client operations.

Each resource client is really a thin wrapper around an internal class responsible for actually making the API requests and deserializing responses, `ApiClient`. When initializing the `CheckoutApi`, a new instance of `ApiClient` is created and shared by all resource clients. 

## Mocking and Dependency Injection

All of our services are backed by an interface making them both mock and DI friendly. We recommend to depend on the interfaces rather than concrete types in your code, i.e. `ICheckoutApi` rather than `CheckoutApi`. This makes it easier for you to swap out the implementation or override dependencies if necessary.

If you are using the SDK in a .NET Core application you can use the [CheckoutSDK.Microsoft.Extensions](https://www.nuget.org/packages/CheckoutSDK.Microsoft.Extensions) package to register the SDK with the built-in DI container. [[Read more|.NET Core]].

## Serialization

The SDK uses [JSON.NET](https://github.com/JamesNK/Newtonsoft.Json) for serializing requests and deserializing responses. We abstract this serialization behind an `ISerializer` interface should you need to hook into any aspect of serialization. The default implementation of this `JsonSerializer` allows a configuration action to be provided if you wish to change some of JSON.NET's serialization settings.

The example below demonstrates how to override the default serialization settings and build a `CheckoutApi` instance from scratch:

```c#
var serializer = new JsonSerializer(settings => 
{
    settings.Converters.Add(new StringEnumConverter());
});

var configuration = new CheckoutConfiguration("sk_xxx", true);
var apiClient = new ApiClient(configuration, serializer);
var checkoutApi = new CheckoutApi(apiClient, configuration);
```

## HttpClient

For performance reasons, Microsoft recommend the same `HttpClient` instance be shared by code making outgoing HTTP requests. The Checkout.com SDK for .NET provides `IHttpClientFactory` to allow control over the lifetime of `HttpClient` instances. The default implementation (`DefaultHttpClientFactory`) initializes a new `HttpClient` instance that will be used by all API calls made by the SDK. You can optionally provide your own instance if necessary:

```c#
var httpClientFactory = new DefaultHttpClientFactory(Global.HttpClient);
var configuration = new CheckoutConfiguration("sk_xxx", true);
var apiClient = new ApiClient(configuration, httpClientFactory);
var checkoutApi = new CheckoutApi(apiClient, configuration);
```

### .NET Core 2.1+

For .NET Core applications you can make use of Microsoft's [HttpClientFactory](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/implement-resilient-applications/use-httpclientfactory-to-implement-resilient-http-requests) which addresses some of the issues with reusing `HttpClient` instances.

An example can be found in the Sample application.