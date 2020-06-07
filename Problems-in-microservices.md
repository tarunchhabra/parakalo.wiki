# 1) the issue of communication between the different services that the system


2 ways to communicate between micro-services. They are Point to Point (P2P)/Synchronous Communication, and Publish-Subscribe (Pub-Sub)/Asynchronous Communication.

## What is the differences between those two?

P2P as it’s called Synchronous Communication, we know that one app will directly communicate to other app, using HTTP protocol, which is the app does require immediate get response directly from the server.


P2P as it’s called Synchronous Communication, we know that one app will directly communicate to other app, using HTTP protocol, which is the app does require immediate get response directly from the server.
Pub-Sub as it’s called asynchronous communication, we know that it’s does not required immediate response from the server, and the message that sent will be placed to a message queue (or known as Event Queue in Enterprise Messaging System).


## 2) Distributed transactions 


3) Complex Observability

Distributed tracing tool- Zipkin (open source), HoneyComb, Jaeger(used by UBER)
- Use correlationID to track the flow among multiple services.
