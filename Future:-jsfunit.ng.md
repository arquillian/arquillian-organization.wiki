The goal is to enhance Arquillian with ability to enrich and invoke assertions during request lifecycle.

The tested application deployment is first enhanced with Arquillian enricher and set custom of listeners (plugable) which are registered in application configuration (web.xml, ...) including request filter.

The concept counts with generic client, which emits request.

This request is enriched with the Assertion object (1), that is serialized Java instance. (Read more on how to enrich the request bellow).

Once the request comes to server, the filter is applied and Assertion object is extracted (2) from the request and registered (3).

Then the request can proceed the request lifecycle. During the lifecycle, custom listeners can be invoked, which will cause enrichment of Assertion object (3) by Arquillian and then invocation of Assertion object method.

Once the request ends, Assertion object is serialized and added to the response (4) and sent to the client (5).

## Diagram

![Server Round-Trip](http://www.fryc.eu/server-round-trip.png)

## How to enrich request on the client

Following means of adding Assertion object to the request can be considered:

1. The client can send requests through proxy, which is controlled by test, each request is hold by proxy before it is enriched and can be sent to server
2. The client's communication API (AJAX, WebSockets) is intercepted and the Assertion object is added directly to the request before it is sent to server
3. Each request is paused on the filter, and filter needs to be contacted by the test before it can proceed with its lifecycle

