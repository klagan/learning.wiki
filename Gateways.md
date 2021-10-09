# What are some different gateways?

## Load balancer (transport layer 4)

- pretty dumb
- works at TCP/UDP level
- passes data on but never looks at it

## Load balancer

- Used to load balance on the transport layer (layer 4 eg: 192.168.0.1:8080 -> backend pool 1)
- NAT for public access
- preserves source IP and details
- acts more like a switch by not interacting with the payloads
- test health with health probes and pull bad nodes out of cycle

## Traffic Manager

- load balancer at a global level
- layer 4 (IP, ports etc)
- evenly distributes the load
- routes but does not interact with the data passing through (so no termination or handoff)
- load balances virtual machines
- can route over microsoft network

## Application Gateway

- used to load balance on the application layer (layer 7 eg: /api/videos -> backend pool 1, /web/images/ -> backend pool 2).
- single point of contact acting like a reverse proxy routing traffic to back end pools
- single point of contact (ip address) can host 100 domain names and route requests based on domain name
- global version of an application gateway
- application gateway can **not** work cross region as it resides in a vnet
  - layer 7 (http)
  - (supports) TLS termination but supports end to end tls (?)
  - web application firewall capability
  - protects against OWASP vulnerabilities
  - load balancing capability
  - vnet integration
  - logging
  - supports handoff and termination
  - no support for authentication which must be managed by backend pool
  - promotes availability
  - supports scalability/elasticity
  - route over microsoft network

## API Gateway

- azure doesn't have a dedicated one - it is wrapped up in APIM
- secure and scale APIs
- orchestrator between requests and backend services (map/reduce)

## Azure specific gateways

### API Management Service

- layer 7
- three parts
  - api gateway
  - admin portal
  - developer portal
- NO load balancing
- self - hosted gateways allow local transport routing - but requires agents installed on backend
- modify requests
- modify responses
- routing to backend
- quota management (rate limiting)
- caching
- validate jwt
- authn and authz
- black/white list IPs

### Front door/application gateway (application layer 7)

- intelligent
- works at HTTP/HTTPS level
- can hand off ssl and make routing decisions based on data

### Azure Front Door vs Azure Traffic Manager

- `Front Door` is to `Traffic Manager` what `Load Balancer` is to `Application Gateway`
- both are layer 7

## What is DNS routing

- doesn't see the traffic
- works with DNS requests from the client to redirect traffic
- helps client determine which IP address to resolve to based on rules

## Examples of software api gateways: nginx, HAProxy, Ocelot (.net core native)

[Link 1](https://docs.microsoft.com/azure/api-management/api-management-howto-integrate-internal-vnet-appgateway)  
[Link 2](https://techcommunity.microsoft.com/t5/azure-paas-blog/integrating-api-management-with-app-gateway-v2/ba-p/1241650)  
[Link 3](https://www.linkdevelopment.com/blog/Technology/azure-application-gateway-with-an-internal-apim)  
[Link 4](https://docs.microsoft.com/azure/architecture/reference-architectures/apis/protect-apis)  
[Link 5](https://www.red-gate.com/simple-talk/cloud/azure/azure-api-management-part-2-safeguarding-your-api/)  
[Link 6](https://markheath.net/post/securing-backend-appservice-webapps)  
[Link 7](https://work.haufegroup.io/securing-backends-azure-apim/)  
[Link 8](https://docs.microsoft.com/azure/application-gateway/create-ssl-portal)
