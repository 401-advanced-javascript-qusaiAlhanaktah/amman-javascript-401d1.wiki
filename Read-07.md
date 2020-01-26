## Express Routing
**Routing refers to how an application’s endpoints (URIs) respond to client requests. For an introduction to routing, see Basic routing.**

_You define routing using methods of the Express app object that correspond to HTTP methods; for example, app.get() to handle GET requests and app.post to handle POST requests. For a full list, see app.METHOD. You can also use app.all() to handle all HTTP methods and app.use() to specify middle ware as the callback function (See Using middle ware for details)._

These routing methods specify a callback function (sometimes called “handler functions”) called when the application receives a request to the specified route (endpoint) and HTTP method. In other words, the application “listens” for requests that match the specified route(s) and method(s), and when it detects a match, it calls the specified callback function.

## Middleware functions
**Are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.**

**Middleware functions can perform the following tasks:**

* Execute any code.
* Make changes to the request and the response objects.
* End the request-response cycle.
* Call the next middleware function in the stack.
## CRUD Operations with REST and Express
* CREATE
`app.post('/resource')`
* READ
`app.get('/resource')`
* UPDATE
`app.put('/resource/:id')`
* DESTROY
`app.get('/resource/:id')`


