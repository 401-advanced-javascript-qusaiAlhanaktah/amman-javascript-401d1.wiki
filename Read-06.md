# HTTP
Is a stateless request-response application layer protocol.It's used to build distributed, collaborative, hypermedia information system. HTTP is the foundation for world wide web. the application built using HTTP subscribe to client-server computing model.
It's formatted how requests and responses should be formatted but what server should represent.
HTTP is often associated with serving `.html` files and also used to transfer images and videos `.json` `.xml`and much more.

## HTTP Requests:
It's formatted in text and transferred using TCP, the first line in request contains `METHOD`, `URL` and `HTTP VERSION`
- Header is separated by a newline character. 
The request method indicates the method to be performed on the resource identified by the given Request-URI. 
### HTTP Methods:
  HTTP Method   	Function
1.  GET		   Retrieve a resource
2.  HEAD	Like GET but headers only
3.  POST          Create a resource
4.  PUT           Update a resource
5. DELETE	 Delete a resource
6. CONNECT    	Create TCP/IP tunnel
7. OPTIONS	Returns supported methods for a URL
8. TRACE	Echos retrieved request
9. PATCH	Partial modification of resource

### HTTP Response:
Is formatted in text and transferred using TCP. The first line of the response contains the `HTTP VERSION`, `STATUS CODE`, and `STATUS MESSAGE`.

# REST
IS acronym for representational state transfer.RESTis used common set of methods(called"verbs") to operate on the sate of resource("noun").
RESTful Endpoint is a URL that identifies resource.

REST Method	CRUD Operation  	Function
1. GET	           READ	            Retrieve 1 or More Records
2. POST	          CREATE	    Create a new record
3. PUT	          UPDATE	    Update a record through replacement (Put it back)
4. PATCH	  UPDATE	    Update a record (just the parts that changed)
5. DESTROY	  DELETE	    Remove a record