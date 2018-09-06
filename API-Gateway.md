**API Gateway**


An API Gateway is a server that is the single entry point into the system. The API Gateway encapsulates the internal system architecture and provides an API that is tailored to each client.
The API Gateway is responsible for request routing, composition, and protocol translation.
All requests from clients first go through the API Gateway.
It then routes requests to the appropriate microservice. The API Gateway will often handle a request by invoking multiple microservices and aggregating the results.
It can translate between web protocols such as HTTP and WebSockets and web unfriendly protocols that are used internally.




![API Gateway Architecture](https://lh6.googleusercontent.com/l0fR27u-7CadD1G4OtBDENjyIVeL7miiDj2WOfRvrsILzl0yBRu7K8Des4c1aHUALWnL9NYzV0Ewf541xC-UhRtlG7THKqtiTgchB0mTIJUDRN4CVxGRGIA_bO0-eFFBEQsrrBBz)