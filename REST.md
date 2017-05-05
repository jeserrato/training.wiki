# Representational State Transfer

> Throughout the HTTP standardization process, I was called on to defend the design choices of the Web. That is an extremely difficult thing to do within a process that accepts proposals from anyone on a topic that was rapidly becoming the center of an entire industry. I had comments from well over 500 developers, many of whom were distinguished engineers with decades of experience, and I had to explain everything from the most abstract notions of Web interaction to the finest details of HTTP syntax. That process honed my model down to **a core set of principles, properties, and constraints that are now called REST**.

REpresentational State Transfer (REST) - [Roy Fielding's Dissertation](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)

## REST Architectural Style

* Modern Web architecture

### Deriving REST

1. Starting with the null style
2. Client-Server
3. Stateless
4. Cache
5. Uniform Interface
6. Layered System
7. Code-On-Demand (Optional)

### REST Architectural Elements

### Data Elements

1. Resource
2. Resource Identifier
3. Resource metadata
4. Representation
5. Representation metadata
6. Control data

* Resources and resource indentifiers
* Representations

### Connectors

1. Client
2. Server
3. Cache
4. Resolver
5. Tunnel

### Components

1. User agent
2. Origin server
3. Gateway
4. Proxy 

## REST over HTTP

* REST is not protocol specific

* REST principles can be used to build distributed services and model service - oriented architectures (SOAs)

### Adressability
Resources are addressable via URIs  
scheme://host:port/path?queryString#fragment

### Uniform Constrained Interface
Finite set of operations ([HTTP methods](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html))
  1. **GET** 
  2. **PUT**
  3. **POST**
  4. **DELETE**
  5. HEAD  
  6. OPTIONS
  7. TRACE
  8. CONNECT

### Representation
* [JSON](http://www.json.org/)
* XML
* YAML
* Any format you can come up with