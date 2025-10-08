# 300 Questions & Answers: REST API & ASP.NET Core

## Introduction To REST (Questions 1-8)

**1. What does REST stand for?**
REST stands for Representational State Transfer, an architectural style for designing networked applications.

**2. What are the key principles of REST?**
Client-server architecture, statelessness, cacheability, layered system, uniform interface, and optionally code-on-demand.

**3. Why is REST considered stateless?**
Each request from client to server must contain all information needed to understand and process the request. The server doesn't store client context between requests.

**4. What is a resource in REST?**
A resource is any information that can be named and addressed, such as a user, document, or collection of items, typically represented as a noun.

**5. How does REST differ from SOAP?**
REST is an architectural style using standard HTTP methods and is simpler and more flexible, while SOAP is a protocol with strict standards and uses XML messaging.

**6. What is the uniform interface constraint in REST?**
It defines a standardized way to interact with resources using HTTP methods, URIs, and standard representations like JSON or XML.

**7. Can REST APIs be versioned?**
Yes, through URI versioning (/api/v1/users), query parameters (?version=1), custom headers, or content negotiation.

**8. What makes an API RESTful?**
An API is RESTful when it follows REST principles: uses HTTP methods properly, is stateless, uses standard status codes, and represents resources through URIs.

## Introduction To HTTP (Questions 9-16)

**9. What is HTTP?**
HTTP (Hypertext Transfer Protocol) is an application-layer protocol for transmitting hypermedia documents and is the foundation of data communication on the web.

**10. What is the difference between HTTP and HTTPS?**
HTTPS is HTTP with encryption using TLS/SSL, providing secure communication by encrypting data between client and server.

**11. What are HTTP headers?**
Headers are key-value pairs sent in HTTP requests and responses that provide metadata about the message, such as content type, authorization, and caching directives.

**12. What is an HTTP message?**
An HTTP message consists of a start-line (request line or status line), headers, an empty line, and optionally a message body.

**13. What is the structure of an HTTP request?**
An HTTP request contains a request line (method, URI, version), headers, an empty line, and optionally a body with data.

**14. What is the structure of an HTTP response?**
An HTTP response contains a status line (version, status code, reason phrase), headers, an empty line, and optionally a response body.

**15. What are query parameters in HTTP?**
Query parameters are key-value pairs appended to a URL after a question mark (?key=value) used to pass data to the server.

**16. What is the purpose of the Content-Type header?**
Content-Type specifies the media type of the resource or data being sent, such as application/json or text/html.

## HTTP Verbs (Questions 17-28)

**17. What are the main HTTP verbs used in REST?**
GET, POST, PUT, PATCH, DELETE, HEAD, and OPTIONS are the primary HTTP methods used in RESTful APIs.

**18. What is the GET method used for?**
GET retrieves data from a server without modifying it. It should be safe and idempotent.

**19. What is the POST method used for?**
POST submits data to create a new resource on the server. It is neither safe nor idempotent.

**20. What is the difference between PUT and PATCH?**
PUT replaces an entire resource, while PATCH partially updates a resource by modifying specific fields.

**21. What is the DELETE method used for?**
DELETE removes a specified resource from the server. It is idempotent but not safe.

**22. What does idempotent mean?**
An idempotent operation produces the same result regardless of how many times it's executed (e.g., PUT, DELETE, GET).

**23. Is POST idempotent?**
No, POST is not idempotent because multiple identical POST requests may create multiple resources.

**24. What is the HEAD method?**
HEAD is identical to GET but returns only headers without the response body, useful for checking resource metadata.

**25. What is the OPTIONS method?**
OPTIONS returns the HTTP methods supported by a resource, often used in CORS preflight requests.

**26. When should you use PUT vs POST?**
Use PUT when updating an existing resource at a known URI, and POST when creating a new resource or the URI is unknown.

**27. Can GET requests have a body?**
While technically possible, GET requests with bodies are discouraged and often ignored by servers and intermediaries.

**28. What is the PATCH method best suited for?**
PATCH is ideal for partial updates when you want to modify only specific fields of a resource without replacing it entirely.

## HTTP Status Codes (Questions 29-44)

**29. What are HTTP status codes?**
HTTP status codes are three-digit numbers returned by servers indicating the result of a client's request.

**30. What do 1xx status codes represent?**
1xx codes are informational responses indicating that the request was received and is being processed.

**31. What do 2xx status codes represent?**
2xx codes indicate successful requests where the action was received, understood, and accepted.

**32. What is the meaning of 200 OK?**
200 OK indicates the request succeeded and the response contains the requested data.

**33. What is the meaning of 201 Created?**
201 Created indicates a new resource was successfully created, typically in response to a POST request.

**34. What is the meaning of 204 No Content?**
204 No Content indicates the request succeeded but there's no content to return in the response body.

**35. What do 3xx status codes represent?**
3xx codes indicate redirection, meaning further action is needed to complete the request.

**36. What do 4xx status codes represent?**
4xx codes indicate client errors where the request contains bad syntax or cannot be fulfilled.

**37. What is the meaning of 400 Bad Request?**
400 Bad Request indicates the server cannot process the request due to client error, such as malformed syntax.

**38. What is the meaning of 401 Unauthorized?**
401 Unauthorized indicates authentication is required and has failed or not been provided.

**39. What is the meaning of 403 Forbidden?**
403 Forbidden indicates the server understood the request but refuses to authorize it.

**40. What is the meaning of 404 Not Found?**
404 Not Found indicates the requested resource doesn't exist on the server.

**41. What do 5xx status codes represent?**
5xx codes indicate server errors where the server failed to fulfill a valid request.

**42. What is the meaning of 500 Internal Server Error?**
500 Internal Server Error indicates the server encountered an unexpected condition preventing it from fulfilling the request.

**43. What is the meaning of 503 Service Unavailable?**
503 Service Unavailable indicates the server is temporarily unable to handle requests, often due to maintenance or overload.

**44. When should you return 422 Unprocessable Entity?**
422 should be returned when the request is well-formed but contains semantic errors, such as validation failures.

## Exposing and Consuming RESTful API Endpoints (Questions 45-52)

**45. What does it mean to expose an API endpoint?**
Exposing an endpoint means making an API resource accessible at a specific URL path with defined HTTP methods.

**46. What is an API consumer?**
An API consumer is any client application or service that makes requests to an API to retrieve or manipulate data.

**47. What tools can be used to test REST APIs?**
Postman, Insomnia, cURL, REST Client extensions, Swagger UI, and HttpClient are common tools for testing APIs.

**48. What is API documentation?**
API documentation describes available endpoints, methods, parameters, request/response formats, and authentication requirements.

**49. How do you consume a REST API in code?**
Using HTTP client libraries like HttpClient in .NET, fetch in JavaScript, or requests in Python to make HTTP requests.

**50. What is content negotiation?**
Content negotiation is the process where client and server agree on the format of exchanged data using Accept and Content-Type headers.

**51. What is the Accept header used for?**
The Accept header tells the server what media types the client can process in the response.

**52. What is an API client library?**
An API client library is a package that wraps HTTP calls to an API, providing a typed interface for easier consumption.

## HTTP Request Lifecycle (Questions 53-60)

**53. What are the stages of an HTTP request lifecycle?**
DNS resolution, TCP connection, TLS handshake (if HTTPS), sending the request, server processing, and receiving the response.

**54. What is DNS resolution?**
DNS resolution translates a domain name into an IP address so the client knows where to send the request.

**55. What is a TCP handshake?**
A TCP handshake is a three-way process (SYN, SYN-ACK, ACK) establishing a connection between client and server.

**56. What happens during the TLS handshake?**
The TLS handshake negotiates encryption parameters, verifies certificates, and establishes a secure connection for HTTPS.

**57. What is connection pooling?**
Connection pooling reuses existing TCP connections for multiple requests, improving performance by avoiding repeated handshakes.

**58. What is keep-alive in HTTP?**
Keep-alive allows multiple HTTP requests/responses over a single TCP connection instead of opening new connections for each request.

**59. What is HTTP pipelining?**
HTTP pipelining sends multiple requests over a connection without waiting for responses, though it's rarely used due to implementation issues.

**60. What happens when a request times out?**
When a request times out, the client stops waiting for a response and typically returns an error indicating the server didn't respond in time.

## REST Resources and URL Construction (Questions 61-72)

**61. What is a REST resource?**
A REST resource is any object, data, or service that can be accessed via a URI and manipulated using HTTP methods.

**62. How should resource URIs be named?**
URIs should use nouns (not verbs), be plural for collections, hierarchical for relationships, and use lowercase with hyphens.

**63. What is a collection resource?**
A collection resource represents a group of resources, such as /users representing all users.

**64. What is a singleton resource?**
A singleton resource represents a single item, such as /users/123 representing a specific user.

**65. How do you represent hierarchical relationships in URIs?**
Use nested paths like /users/123/orders to represent orders belonging to user 123.

**66. Should you use verbs in REST URIs?**
No, URIs should use nouns to represent resources, while HTTP methods represent actions.

**67. What is the correct format for a REST URI?**
Example: /api/v1/users/123/orders/456 using lowercase, nouns, plural collections, and hierarchical structure.

**68. How do you handle filtering in REST?**
Use query parameters like /products?category=electronics&price_min=100 for filtering collections.

**69. How do you handle pagination in REST?**
Use query parameters like /users?page=2&limit=20 or cursor-based pagination for large datasets.

**70. How do you handle sorting in REST?**
Use query parameters like /products?sort=price&order=desc to specify sorting criteria.

**71. Should URIs have trailing slashes?**
It's best to be consistent. Many APIs treat /users and /users/ as different, so choose one convention.

**72. What is URI parameter vs query parameter?**
URI parameters are part of the path (/users/{id}), while query parameters are appended (/users?role=admin).

## Service Oriented Architecture (Questions 73-80)

**73. What is Service Oriented Architecture (SOA)?**
SOA is an architectural pattern where applications are composed of loosely coupled, reusable services that communicate over a network.

**74. What are the benefits of SOA?**
Reusability, loose coupling, scalability, technology heterogeneity, and easier maintenance and integration.

**75. What is a microservice?**
A microservice is a small, independent service focused on a specific business capability, communicating via APIs.

**76. How does SOA differ from microservices?**
SOA typically involves larger services with shared infrastructure, while microservices are smaller, fully independent, and decentralized.

**77. What is service discovery?**
Service discovery is the automatic detection of services and their network locations in a distributed system.

**78. What is an API gateway?**
An API gateway is a server that acts as a single entry point for multiple backend services, handling routing, authentication, and more.

**79. What is loose coupling in SOA?**
Loose coupling means services have minimal dependencies and can change independently without affecting others.

**80. What is the purpose of a message broker in SOA?**
A message broker facilitates asynchronous communication between services by queuing and routing messages.

## ASP.NET Overview (Questions 81-88)

**81. What is ASP.NET Core?**
ASP.NET Core is a cross-platform, high-performance framework for building modern web applications and APIs.

**82. What is the difference between ASP.NET and ASP.NET Core?**
ASP.NET Core is cross-platform, open-source, modular, and has better performance compared to the Windows-only ASP.NET Framework.

**83. What is Kestrel?**
Kestrel is a cross-platform web server built into ASP.NET Core, optimized for performance.

**84. What is the Program.cs file?**
Program.cs is the entry point of an ASP.NET Core application where the host is configured and built.

**85. What is dependency injection in ASP.NET Core?**
Dependency injection is a built-in pattern for managing dependencies by injecting them into classes rather than creating them internally.

**86. What are the service lifetimes in ASP.NET Core?**
Transient (created each time), Scoped (created once per request), and Singleton (created once for application lifetime).

**87. What is the Startup class used for?**
In older ASP.NET Core versions, Startup.cs configured services and middleware. In .NET 6+, this is done in Program.cs.

**88. What is the request pipeline in ASP.NET Core?**
The request pipeline is a series of middleware components that process HTTP requests and responses in sequence.

## Controllers (Questions 89-100)

**89. What is a controller in ASP.NET Core?**
A controller is a class that handles HTTP requests and returns responses, typically inheriting from ControllerBase or Controller.

**90. What is the difference between Controller and ControllerBase?**
ControllerBase is for APIs without view support, while Controller includes view-related features for MVC applications.

**91. What is an action method?**
An action method is a public method in a controller that handles HTTP requests and returns an IActionResult.

**92. What is the [ApiController] attribute?**
[ApiController] enables automatic model validation, binding source parameter inference, and standardized error responses.

**93. How do you return different HTTP status codes from a controller?**
Use methods like Ok(), NotFound(), BadRequest(), CreatedAtAction(), or StatusCode() to return specific status codes.

**94. What is an IActionResult?**
IActionResult is an interface representing the result of an action method, allowing various response types.

**95. What is ActionResult<T>?**
ActionResult<T> allows returning either a specific type T or an IActionResult, providing flexibility and better API documentation.

**96. How do you define routing in controllers?**
Using [Route] attribute on the controller and action methods, or conventional routing in Program.cs.

**97. What is attribute routing?**
Attribute routing uses attributes like [HttpGet("api/users/{id}")] directly on actions to define routes.

**98. Can a controller have multiple actions with the same name?**
Yes, if they have different HTTP methods ([HttpGet] vs [HttpPost]) or different route templates.

**99. What is the purpose of [FromBody]?**
[FromBody] explicitly tells ASP.NET Core to bind the parameter from the request body, typically for complex objects.

**100. What is the purpose of [FromQuery]?**
[FromQuery] binds a parameter from query string values in the URL.

## Model Binding (Questions 101-108)

**101. What is model binding?**
Model binding is the process of mapping HTTP request data to action method parameters automatically.

**102. What are the sources for model binding?**
Form data, route values, query strings, request headers, and request body (JSON/XML).

**103. What is the [FromRoute] attribute?**
[FromRoute] explicitly binds a parameter from route values in the URL path.

**104. What is the [FromHeader] attribute?**
[FromHeader] binds a parameter from HTTP request headers.

**105. What is the [FromForm] attribute?**
[FromForm] binds a parameter from form data in the request body.

**106. How does model binding handle complex objects?**
Model binding recursively maps request data to properties of complex objects by matching property names.

**107. What happens when model binding fails?**
The parameter receives a default value, and if [ApiController] is used, a 400 Bad Request is automatically returned.

**108. Can you create custom model binders?**
Yes, by implementing IModelBinder and IModelBinderProvider to define custom binding logic.

## Environment and Configuration (Questions 109-116)

**109. What is the purpose of appsettings.json?**
appsettings.json stores application configuration settings like connection strings, API keys, and feature flags.

**110. How do you access configuration values?**
Inject IConfiguration into classes and use indexer syntax or GetSection() to retrieve values.

**111. What are environment-specific configuration files?**
Files like appsettings.Development.json override base settings for specific environments (Development, Staging, Production).

**112. How do you set the environment in ASP.NET Core?**
Set the ASPNETCORE_ENVIRONMENT environment variable to Development, Staging, or Production.

**113. What is the Options pattern?**
The Options pattern binds configuration sections to strongly-typed classes using IOptions<T>, IOptionsSnapshot<T>, or IOptionsMonitor<T>.

**114. What is the difference between IOptions, IOptionsSnapshot, and IOptionsMonitor?**
IOptions is singleton and doesn't reload, IOptionsSnapshot is scoped and reloads per request, IOptionsMonitor is singleton and reloads on changes.

**115. How can you store secrets securely?**
Use User Secrets for development, Azure Key Vault for production, or environment variables for sensitive data.

**116. What is the User Secrets tool?**
User Secrets stores sensitive configuration outside the project directory during development to avoid committing secrets to source control.

## Filters (Questions 117-124)

**117. What are filters in ASP.NET Core?**
Filters are attributes or classes that run code before or after specific stages in the request pipeline.

**118. What types of filters are available?**
Authorization filters, Resource filters, Action filters, Exception filters, and Result filters.

**119. What is an Authorization filter?**
Authorization filters run first and determine whether the user is authorized to access the requested resource.

**120. What is an Action filter?**
Action filters run before and after action method execution, useful for logging, validation, or modifying results.

**121. What is an Exception filter?**
Exception filters handle exceptions thrown during controller or action execution.

**122. How do you create a custom action filter?**
Implement IActionFilter or inherit from ActionFilterAttribute and override OnActionExecuting/OnActionExecuted methods.

**123. What is the order of filter execution?**
Authorization → Resource → Action → Exception (if thrown) → Result → Resource (after).

**124. Can filters be applied globally?**
Yes, add filters to MVC options in Program.cs using options.Filters.Add() to apply them to all actions.

## Middleware (Questions 125-136)

**125. What is middleware in ASP.NET Core?**
Middleware are components that form a pipeline to process HTTP requests and responses sequentially.

**126. How do you add middleware to the pipeline?**
Use app.Use, app.Run, or app.UseMiddleware in Program.cs to add middleware components.

**127. What is the difference between app.Use and app.Run?**
app.Use can call the next middleware in the pipeline, while app.Run is terminal and doesn't call next.

**128. What is the purpose of app.UseRouting()?**
UseRouting adds route matching to the pipeline, determining which endpoint will handle the request.

**129. What is the purpose of app.UseEndpoints()?**
UseEndpoints adds endpoint execution to the pipeline, invoking the matched endpoint (replaced by MapControllers in .NET 6+).

**130. What order should middleware be added?**
Exception handling first, then HTTPS redirection, static files, routing, CORS, authentication, authorization, and finally endpoints.

**131. How do you create custom middleware?**
Create a class with a constructor accepting RequestDelegate and an InvokeAsync method that processes the request.

**132. What is the purpose of UseAuthentication()?**
UseAuthentication adds authentication middleware that validates credentials and populates the user identity.

**133. What is the purpose of UseAuthorization()?**
UseAuthorization adds authorization middleware that determines if the authenticated user has permission to access resources.

**134. Can middleware short-circuit the pipeline?**
Yes, middleware can choose not to call next(), preventing subsequent middleware from executing.

**135. What is app.UseStaticFiles()?**
UseStaticFiles enables serving static files like HTML, CSS, JavaScript, and images from the wwwroot folder.

**136. What is the difference between terminal and non-terminal middleware?**
Terminal middleware doesn't call next and ends the pipeline, while non-terminal middleware passes control to the next component.

## Data Transfer Objects (Questions 137-144)

**137. What is a Data Transfer Object (DTO)?**
A DTO is a simple object that carries data between processes, separating internal models from external API contracts.

**138. Why should you use DTOs in APIs?**
DTOs decouple API contracts from domain models, control exposed data, enable versioning, and improve security.

**139. What is the difference between a DTO and a domain model?**
Domain models represent business logic and database structure, while DTOs represent data specifically for transfer over APIs.

**140. When should you create separate request and response DTOs?**
Create separate DTOs when input and output data differ significantly, improving clarity and validation.

**141. How do you map between DTOs and domain models?**
Use manual mapping, AutoMapper library, or extension methods to convert between DTOs and domain models.

**142. What is AutoMapper?**
AutoMapper is a library that automatically maps properties between objects based on naming conventions and custom configurations.

**143. Should DTOs contain validation logic?**
DTOs typically contain data annotations for validation but not business logic, keeping them simple data containers.

**144. Can you use inheritance with DTOs?**
Yes, but use it sparingly as it can complicate API contracts and versioning strategies.

## Data Annotations (Questions 145-152)

**145. What are data annotations?**
Data annotations are attributes applied to model properties to define validation rules, display names, and data formats.

**146. What is the [Required] attribute?**
[Required] specifies that a property must have a value and cannot be null or empty.

**147. What is the [StringLength] attribute?**
[StringLength] specifies minimum and maximum length constraints for string properties.

**148. What is the [Range] attribute?**
[Range] specifies that a numeric value must fall within a specified minimum and maximum range.

**149. What is the [EmailAddress] attribute?**
[EmailAddress] validates that a string property contains a valid email address format.

**150. What is the [RegularExpression] attribute?**
[RegularExpression] validates that a property value matches a specified regular expression pattern.

**151. How do you create custom validation attributes?**
Inherit from ValidationAttribute and override IsValid method to implement custom validation logic.

**152. What is ModelState in ASP.NET Core?**
ModelState is a dictionary containing validation errors and values for model properties after binding.

## Minimal APIs (Questions 153-160)

**153. What are Minimal APIs?**
Minimal APIs are a lightweight approach to building APIs in ASP.NET Core without controllers, reducing boilerplate code.

**154. How do you create a Minimal API endpoint?**
Use app.MapGet(), app.MapPost(), etc. in Program.cs to define endpoints inline with route handlers.

**155. When should you use Minimal APIs vs Controllers?**
Use Minimal APIs for simple microservices or when you want less ceremony; use Controllers for complex applications with many endpoints.

**156. Can Minimal APIs use filters?**
Yes, Minimal APIs support filters through endpoint filters, though with different syntax than controller filters.

**157. How do you add validation to Minimal APIs?**
Use data annotations on parameter types and check ModelState, or use libraries like FluentValidation with endpoint filters.

**158. Can Minimal APIs return different response types?**
Yes, use Results.Ok(), Results.NotFound(), Results.BadRequest(), or TypedResults for strongly-typed responses.

**159. How do you organize Minimal API endpoints?**
Group related endpoints using extension methods, RouteGroupBuilder, or separate classes with static methods.

**160. Do Minimal APIs support OpenAPI/Swagger?**
Yes, with proper configuration and the Microsoft.AspNetCore.OpenApi package, Minimal APIs generate OpenAPI documentation.

## Integration Testing (Questions 161-168)

**161. What is integration testing?**
Integration testing verifies that multiple components work together correctly, testing the application as a whole.

**162. What is WebApplicationFactory?**
WebApplicationFactory is a class that creates a TestServer for integration testing ASP.NET Core applications.

**163. How do you write integration tests for APIs?**
Create a test project, use WebApplicationFactory to host the API, and use HttpClient to make requests and verify responses.

**164. What is the TestServer?**
TestServer is an in-memory server used for integration testing without requiring actual network calls.

**165. How do you override services in integration tests?**
Use ConfigureTestServices on WebApplicationFactory to replace or mock services in the DI container.

**166. Should you use a real database in integration tests?**
Use either an in-memory database, a test database, or containers for isolation and repeatability.

**167. What is the purpose of IClassFixture?**
IClassFixture in xUnit shares setup and cleanup code across test methods in a class, useful for WebApplicationFactory.

**168. How do you test authenticated endpoints?**
Configure test authentication schemes or add valid authentication headers/tokens to HttpClient requests.

## Caching (Questions 169-176)

**169. What is caching?**
Caching stores frequently accessed data in memory or fast storage to reduce latency and database load.

**170. What types of caching are available in ASP.NET Core?**
In-memory caching, distributed caching (Redis, SQL Server), and response caching.

**171. What is IMemoryCache?**
IMemoryCache is an in-memory cache stored in the application process, suitable for single-server scenarios.

**172. What is distributed caching?**
Distributed caching stores cached data in external systems like Redis, accessible across multiple application instances.

**173. What is the Cache-Control header?**
Cache-Control directs how clients and proxies should cache responses, with values like max-age, no-cache, and private.

**174. What is the [ResponseCache] attribute?**
[ResponseCache] sets caching headers on action responses to control client-side and proxy caching behavior.

**175. When should you use distributed caching?**
Use distributed caching in load-balanced environments or when cache needs to persist across application restarts.

**176. What is cache invalidation?**
Cache invalidation removes or updates cached data when the underlying data changes to prevent serving stale information.

## Open API (Questions 177-184)

**177. What is OpenAPI?**
OpenAPI is a specification for describing RESTful APIs in a machine-readable format, formerly known as Swagger.

**178. What is Swagger?**
Swagger is a set of tools for implementing the OpenAPI specification, including documentation UI and code generation.

**179. How do you add Swagger to ASP.NET Core?**
Install Swashbuckle.AspNetCore package and configure it in Program.cs with AddSwaggerGen and UseSwagger/UseSwaggerUI.

**180. What is the purpose of XML comments in Swagger?**
XML comments on controllers and actions generate descriptions in Swagger documentation for better API understanding.

**181. How do you document response types in Swagger?**
Use [ProducesResponseType] attributes on actions to specify possible response status codes and types.

**182. Can Swagger generate client code?**
Yes, tools like NSwag and OpenAPI Generator create client libraries from OpenAPI specifications.

**183. What is the OpenAPI specification file?**
The specification file (usually swagger.json) describes all API endpoints, parameters, responses, and models in JSON or YAML format.

**184. How do you secure Swagger UI in production?**
Disable Swagger in production, or protect it with authentication and restrict access to authorized users only.

## Routing (Questions 185-192)

**185. What is routing in ASP.NET Core?**
Routing maps incoming HTTP requests to specific endpoints or controller actions based on URL patterns.

**186. What is conventional routing?**
Conventional routing defines routes globally in Program.cs using patterns like "{controller}/{action}/{id?}".

**187. What is attribute routing?**
Attribute routing uses [Route] attributes directly on controllers and actions to define specific route patterns.

**188. Can you mix conventional and attribute routing?**
Yes, though it's recommended to use attribute routing consistently for APIs for better clarity.

**189. What are route constraints?**
Route constraints restrict route matching based on parameter types or patterns, like {id:int} or {slug:minlength(3)}.

**190. What is route parameter binding?**
Route parameters in URL segments are automatically bound to action method parameters by name.

**191. How do you define optional route parameters?**
Use a question mark like {id?} to make route parameters optional.

**192. What is the [Route] attribute precedence?**
Attributes on actions override controller-level routes, and attribute routing takes precedence over conventional routing.

## Cross Origin Resource Sharing (Questions 193-200)

**193. What is CORS?**
CORS (Cross-Origin Resource Sharing) is a security mechanism that allows or restricts resource requests from different origins.

**194. Why is CORS necessary?**
Browsers enforce the same-origin policy by default, blocking requests from different origins for security; CORS configures exceptions.

**195. What is an origin?**
An origin is the combination of scheme (protocol), domain, and port (e.g., https://example.com:443).

**196. How do you enable CORS in ASP.NET Core?**
Add CORS services with AddCors(), define policies, and apply them using UseCors() middleware and [EnableCors] attribute.

**197. What is a CORS preflight request?**
A preflight request is an OPTIONS request sent by browsers before actual requests to check if the cross-origin request is allowed.

**198. What headers are involved in CORS?**
Access-Control-Allow-Origin, Access-Control-Allow-Methods, Access-Control-Allow-Headers, and Access-Control-Allow-Credentials.

**199. What is the difference between AllowAnyOrigin and AllowCredentials?**
AllowAnyOrigin permits any origin but cannot be used with AllowCredentials, which allows cookies and auth headers.

**200. How do you configure a CORS policy?**
Use policy builder methods like WithOrigins(), AllowAnyMethod(), AllowAnyHeader(), and AllowCredentials() in AddCors().

## Session Management (Bonus Questions 201-204)

**201. What is session management?**
Session management maintains user state across multiple requests using session identifiers stored in cookies or tokens.

**202. How do you enable sessions in ASP.NET Core?**
Add session services with AddSession(), configure options, and add UseSession() middleware before UseEndpoints().

**203. How is session data stored?**
Session data can be stored in-memory, distributed cache (Redis), or SQL Server using configured session providers.

**204. What is the difference between session and cookies?**
Sessions store data server-side with a session ID sent to the client, while cookies store data directly on the client.

## HTTP Cookies (Bonus Questions 205-208)

**205. What are HTTP cookies?**
Cookies are small pieces of data stored by the browser and sent with every request to the same domain.

**206. How do you set a cookie in ASP.NET Core?**
Use Response.Cookies.Append() with options like expiration, HttpOnly, Secure, and SameSite attributes.

**207. What is the HttpOnly flag?**
HttpOnly prevents JavaScript access to cookies, protecting against XSS attacks.

**208. What is the SameSite attribute?**
SameSite controls whether cookies are sent with cross-site requests, with values Strict, Lax, or None.

## Authorization vs Authentication (Bonus Questions 209-212)

**209. What is authentication?**
Authentication verifies the identity of a user, confirming who they claim to be using credentials.

**210. What is authorization?**
Authorization determines what an authenticated user is allowed to do, controlling access to resources.

**211. What is the [Authorize] attribute?**
[Authorize] restricts access to controllers or actions to authenticated users, optionally requiring specific roles or policies.

**212. What is the difference between authentication and authorization?**
Authentication answers "Who are you?" by verifying identity, while authorization answers "What can you do?" by checking permissions.

## Additional REST & HTTP Concepts (Questions 213-220)

**213. What is HATEOAS?**
HATEOAS (Hypermedia as the Engine of Application State) includes links in responses that guide clients to available actions and related resources.

**214. What is ETag?**
ETag is a header containing a unique identifier for a resource version, used for conditional requests and caching.

**215. What are conditional requests?**
Conditional requests use headers like If-None-Match (with ETag) or If-Modified-Since to avoid transferring unchanged resources.

**216. What is the purpose of the Location header?**
The Location header in 201 Created responses provides the URI of the newly created resource.

**217. What is rate limiting?**
Rate limiting restricts the number of requests a client can make within a time period to prevent abuse and ensure fair usage.

**218. What is API throttling?**
Throttling controls the rate at which clients can access an API, either by delaying requests or returning 429 Too Many Requests.

**219. What is the Retry-After header?**
Retry-After tells clients how long to wait before making another request, commonly used with 429 or 503 responses.

**220. What is content compression in HTTP?**
Content compression reduces response size using algorithms like gzip or brotli, specified via Accept-Encoding and Content-Encoding headers.

## Additional ASP.NET Core Concepts (Questions 221-240)

**221. What is the [ApiVersion] attribute?**
[ApiVersion] specifies which API version a controller or action supports when using API versioning.

**222. What strategies exist for API versioning?**
URL path versioning (/v1/users), query string (?api-version=1), header versioning, and media type versioning.

**223. What is health check in ASP.NET Core?**
Health checks are endpoints that report the application's health status, useful for monitoring and load balancer decisions.

**224. How do you add health checks?**
Use AddHealthChecks() service registration and MapHealthChecks() to expose health check endpoints.

**225. What is background service in ASP.NET Core?**
BackgroundService is a base class for implementing long-running background tasks hosted within the application.

**226. What is IHostedService?**
IHostedService defines StartAsync and StopAsync methods for services that run alongside the application lifetime.

**227. What is the purpose of UseHttpsRedirection()?**
UseHttpsRedirection automatically redirects HTTP requests to HTTPS for secure communication.

**228. What is HSTS?**
HSTS (HTTP Strict Transport Security) tells browsers to only access the site via HTTPS, configured with UseHsts() middleware.

**229. What is request/response logging?**
Logging captures details about HTTP requests and responses for debugging, monitoring, and auditing purposes.

**230. What is the purpose of ILogger?**
ILogger provides a standardized interface for logging messages at different severity levels (Information, Warning, Error, etc.).

**231. What logging providers are available?**
Console, Debug, EventSource, EventLog (Windows), and third-party providers like Serilog, NLog, and Application Insights.

**232. What is structured logging?**
Structured logging captures log data in a structured format (like JSON) with semantic properties, enabling better querying and analysis.

**233. What is the [FromServices] attribute?**
[FromServices] injects dependencies directly into action method parameters instead of constructor injection.

**234. What is output formatting in ASP.NET Core?**
Output formatting converts response objects to specific formats (JSON, XML) based on Accept header or configuration.

**235. How do you support multiple response formats?**
Configure multiple output formatters in AddControllers() and use content negotiation via Accept header.

**236. What is the [Produces] attribute?**
[Produces] specifies the response content types an action can produce, used for content negotiation and OpenAPI documentation.

**237. What is the [Consumes] attribute?**
[Consumes] specifies the request content types an action accepts, restricting what clients can send.

**238. What is model validation in ASP.NET Core?**
Model validation automatically checks incoming data against validation rules defined via data annotations or custom validators.

**239. What is FluentValidation?**
FluentValidation is a library providing a fluent interface for building strongly-typed validation rules separate from models.

**240. What is the difference between AddControllers() and AddControllersWithViews()?**
AddControllers() configures API controllers without view support, while AddControllersWithViews() includes MVC view features.

## Advanced REST API Patterns (Questions 241-260)

**241. What is an idempotency key?**
An idempotency key is a unique identifier sent by clients to ensure duplicate requests produce the same result without side effects.

**242. What is API gateway pattern?**
API gateway pattern uses a single entry point that routes requests to multiple backend services, handling cross-cutting concerns.

**243. What is the Backend for Frontend (BFF) pattern?**
BFF creates separate backend APIs tailored for specific frontend applications (web, mobile) with their unique needs.

**244. What is API composition?**
API composition aggregates data from multiple services into a single response, reducing client-side requests.

**245. What is the Circuit Breaker pattern?**
Circuit Breaker prevents cascading failures by stopping requests to failing services temporarily, allowing them to recover.

**246. What is request/response enrichment?**
Enrichment adds contextual data to requests or responses as they flow through the pipeline, such as correlation IDs or timestamps.

**247. What is correlation ID?**
A correlation ID is a unique identifier passed through all services in a request chain for distributed tracing and logging.

**248. What is API mocking?**
API mocking creates simulated API endpoints that return predefined responses, useful for testing and development.

**249. What is contract testing?**
Contract testing verifies that API consumers and providers agree on the API contract without requiring integration testing.

**250. What is the Saga pattern?**
Saga manages distributed transactions across multiple services using a sequence of local transactions with compensating actions for failures.

**251. What is eventual consistency?**
Eventual consistency means distributed data will become consistent over time, rather than requiring immediate consistency.

**252. What is the Repository pattern?**
Repository pattern abstracts data access logic, providing a collection-like interface for domain objects.

**253. What is the Unit of Work pattern?**
Unit of Work maintains a list of objects affected by a business transaction and coordinates writing changes to the database.

**254. What is lazy loading?**
Lazy loading defers loading related data until it's actually accessed, reducing initial query complexity.

**255. What is eager loading?**
Eager loading retrieves related data upfront in a single query, avoiding the N+1 query problem.

**256. What is the N+1 query problem?**
N+1 occurs when loading a collection plus separate queries for each item's related data, causing performance issues.

**257. What is request batching?**
Request batching allows clients to send multiple API requests in a single HTTP call, reducing network overhead.

**258. What is GraphQL compared to REST?**
GraphQL allows clients to request exactly the data they need, while REST has fixed endpoints returning predefined data structures.

**259. What is long polling?**
Long polling keeps an HTTP request open until the server has new data to send, simulating real-time updates.

**260. What is WebSocket?**
WebSocket provides full-duplex communication over a single TCP connection, enabling real-time bidirectional data transfer.

## Security and Best Practices (Questions 261-280)

**261. What is JWT (JSON Web Token)?**
JWT is a compact, self-contained token format for securely transmitting information between parties as a JSON object.

**262. What are the parts of a JWT?**
JWTs consist of three parts: header (algorithm and type), payload (claims), and signature, separated by dots.

**263. What is Bearer authentication?**
Bearer authentication passes tokens in the Authorization header with format "Bearer {token}".

**264. What is API key authentication?**
API key authentication uses a unique key passed in headers, query parameters, or cookies to identify and authenticate clients.

**265. What is OAuth 2.0?**
OAuth 2.0 is an authorization framework enabling third-party applications to access resources without exposing credentials.

**266. What is the difference between OAuth and OpenID Connect?**
OAuth handles authorization (access delegation), while OpenID Connect adds an authentication layer on top of OAuth for identity verification.

**267. What is CSRF (Cross-Site Request Forgery)?**
CSRF tricks authenticated users into submitting unwanted requests, exploiting their existing session.

**268. How do you prevent CSRF attacks?**
Use anti-forgery tokens, SameSite cookies, check Origin/Referer headers, and require custom headers for state-changing operations.

**269. What is XSS (Cross-Site Scripting)?**
XSS injects malicious scripts into web pages viewed by other users, stealing data or performing unauthorized actions.

**270. How do you prevent XSS attacks?**
Encode output, validate and sanitize input, use Content-Security-Policy headers, and set HttpOnly on cookies.

**271. What is SQL injection?**
SQL injection inserts malicious SQL code into queries through user input, potentially exposing or modifying database data.

**272. How do you prevent SQL injection?**
Use parameterized queries, ORM frameworks, input validation, and never concatenate user input into SQL strings.

**273. What is input validation?**
Input validation ensures data meets expected format, type, length, and range requirements before processing.

**274. What is output encoding?**
Output encoding converts special characters to safe representations before displaying user-generated content, preventing injection attacks.

**275. What is the principle of least privilege?**
Grant users and services only the minimum permissions necessary to perform their functions.

**276. What is defense in depth?**
Defense in depth implements multiple layers of security controls so if one fails, others still protect the system.

**277. What is API security best practice for sensitive data?**
Never expose sensitive data in URLs, use HTTPS, encrypt data at rest, implement proper authentication/authorization, and audit access.

**278. What is security header configuration?**
Configure headers like Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, and Referrer-Policy to enhance security.

**279. What is certificate pinning?**
Certificate pinning hardcodes or caches the server's certificate, preventing man-in-the-middle attacks even with compromised CAs.

**280. What is API security testing?**
Security testing identifies vulnerabilities through penetration testing, vulnerability scanning, and security code reviews.

## Performance and Optimization (Questions 281-300)

**281. What is response compression?**
Response compression reduces payload size using gzip or brotli encoding, configured with UseResponseCompression() middleware.

**282. What is database connection pooling?**
Connection pooling reuses database connections instead of creating new ones for each request, improving performance.

**283. What is asynchronous programming in ASP.NET Core?**
Asynchronous programming uses async/await to perform non-blocking I/O operations, improving scalability and responsiveness.

**284. Why use async/await in APIs?**
Async/await frees up threads during I/O operations, allowing them to handle other requests and increasing application throughput.

**285. What is the difference between Task and ValueTask?**
ValueTask is a lightweight alternative to Task, optimized for scenarios where results are often available synchronously.

**286. What is database indexing?**
Indexing creates data structures that speed up data retrieval at the cost of slower writes and additional storage.

**287. What is query optimization?**
Query optimization improves database query performance through better indexing, query structure, and reducing unnecessary data retrieval.

**288. What is the Select N+1 problem in ORMs?**
ORMs may generate one query for the main entity and N additional queries for related data, causing performance issues.

**289. What is eager loading in Entity Framework?**
Eager loading uses Include() to load related entities in the initial query, avoiding additional database calls.

**290. What is projection in queries?**
Projection selects only needed columns/properties using Select(), reducing data transfer and improving performance.

**291. What is pagination in APIs?**
Pagination divides large result sets into smaller pages, improving response times and reducing memory usage.

**292. What is cursor-based pagination?**
Cursor-based pagination uses a pointer (cursor) to fetch the next set of results, more reliable than offset-based for dynamic data.

**293. What is API response time?**
Response time measures how long it takes from sending a request to receiving a complete response.

**294. What metrics should you monitor in APIs?**
Monitor response time, throughput, error rate, CPU/memory usage, database performance, and cache hit ratio.

**295. What is Application Performance Monitoring (APM)?**
APM tools track application performance, identify bottlenecks, and provide insights into user experience and system health.

**296. What is distributed tracing?**
Distributed tracing tracks requests across multiple services, helping identify performance bottlenecks in microservices architectures.

**297. What is the Bulkhead pattern?**
Bulkhead isolates resources for different parts of an application to prevent failures in one area from affecting others.

**298. What is request deduplication?**
Request deduplication detects and eliminates redundant requests to prevent unnecessary processing and potential duplicate operations.

**299. What is API versioning deprecation strategy?**
Gradually phase out old API versions by announcing deprecation, providing migration periods, and eventually removing support.

**300. What is graceful degradation?**
Graceful degradation maintains partial functionality when some services fail, providing a better user experience than complete failure.

