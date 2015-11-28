# API Reference
The gaccounting API is based on [REST][rest] specification. It uses HTTP response codes to indicate errors and support cross-origin resource sharing ([CORS][cors]). All responses are in [JSON][json] format, including errors.

## Topics
* [Authentication](auth)
* [Errors](errors)
* [Pagination](pagination)

## Core Resources
* [Accounts](accounts)
* [Entries](entries)

## Thanks To
* [Best Practices for Designing a Pragmatic RESTful API][vinay_sahni]
* [Stripe API Reference][stripe_ref]

[rest]: http://en.wikipedia.org/wiki/Representational_State_Transfer
[cors]: http://en.wikipedia.org/wiki/Cross-origin_resource_sharing
[json]: http://www.json.org/
[vinay_sahni]: http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api
[stripe_ref]: https://stripe.com/docs/api/curl