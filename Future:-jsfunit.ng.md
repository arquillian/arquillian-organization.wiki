The goal is to enhance Arquillian with ability to enrich and invoke assertions during request lifecycle.

The tested application deployment is first enhanced with Arquillian enricher and set custom of listeners (plugable) which are registered in application configuration (web.xml, ...) including request filter.

The concept counts with generic client, which emits request.

This request is enriched with the Assertion object (1), that is serialized Java instance. (Read more on how to enrich the request bellow).

Once the request comes to server, the filter is applied and Assertion object is extracted (2) from the request and registered (3).

Then the request can proceed the request lifecycle. During the lifecycle, custom listeners can be invoked, which will cause enrichment of Assertion object (3) by Arquillian and then invocation of Assertion object method.

Once the request ends, Assertion object is serialized and added to the response (4) and sent to the client (5).

## Diagram: Client-to-Server Round-Trip

![Round-Trip](https://github.com/lfryc/jsfunitng/raw/master/wiki/server-round-trip.png)

## Diagram: Enrichment, Internals, Events

![Internals](https://github.com/lfryc/jsfunitng/raw/master/wiki/enrichment.png)

## How to enrich client request

Following means of adding Assertion object to the request can be considered:

1. The client can send requests through **HTTP proxy**, which is controlled by test, each request is hold by proxy before it is enriched and can be sent to server
    * client-technology agnostic
    * easy to implement
    * works nice with HTTP and XHR requests
    * doesn't work with WebSockets, since they can't be [intercepted by HTTP proxy](http://stackoverflow.com/questions/2201317/why-dont-current-websocket-client-implementations-support-proxies)
2. The **client's communication API** (AJAX, WebSockets, form submission) is **intercepted** and the Assertion object is added directly to the request before it is sent to server
    * works only in situations where client-code can be intercepted (e.g. Selenium, Sahi?)
    * algorithm for [intercepting AJAX submission](https://github.com/arquillian/arquillian-graphene/blob/master/impl/src/main/javascript/page-extensions/XMLHttpRequest-proxy.js) (should work similarly for WS)
    * algorithm for intercepting form submission:
        1. [block form submission](http://geekswithblogs.net/renso/archive/2009/09/09/intercept-a-form-submit-with-jquery-and-prevent-or-allow.aspx)
        2. detect which form has been submitted
        3. add hidden input with serialized Assertion
        4. submit form
        5. remove hidden input
3. Each **request is paused on the filter**, and filter needs to be contacted by the test before it can proceed with its lifecycle
    * algorithm (3.1)
        1. additional servlet (A) and filter (B) added to tested deployment (serves for reversed server-client communication using comet / long-polling)
        2. test opens long-polling connection (C) to servlet (A)
        3. once any request (D) reaches filter (B), it is blocked
        4. servlet (A) is contacted to resume long-polling request (C)
        5. test receives response from long-polling request (C)
        6. test sends new long-polling request with Assertion object (or None object - "No Assertion")
        7. servlet (A) receives Assertion object
        8. servlet (A) hands off Assertion object to filter (B)
        9. filter (B) registers Assertion object
        10. filter (B) resumes with filter processing
    * same algorithm works for sending Assertion object back to test once response is generated

All of the protocols above can be implemented in final solution.

But following requirements needs to be considered:

### Requirements for enriching a client request

* handling blocking/unblocking of the client request
* support for communication protocols and mechanisms (HTTP, XMLHttpRequest, WebSockets)

### Brain-storming WebSocket integration

* how to filter WS communication?
    * [Java API for WebSocket](http://jcp.org/en/jsr/detail?id=356) is baking
    * implementation-specific (Atmosphere) - SPI for defining own interceptors should help here
* look for WS proxy implementation which would add payload?
* how to add payload to arbitrary WS data?