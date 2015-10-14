Start a local web server:

    node server.js
or

    nodejs server.js

In a browser

    http://localhost:8888

In another shell

    curl localhost:8888

Stop the local web server:

    CTRL-C

Node.js comes with a bunch of libraries (that is, source code modules).

The code in this example requires the **http** module that comes with Node.js.
For me this is in /usr/lib/nodejs/http.js.

We define an event handler named **onRequest**.
We pass the event handler to the **createServer** function of the **http** module.
The **createServer** function returns a **Server** object.
The **Server** object is defined in /usr/lib/_http_server.js.

We call the **listen** method of the **Server** object. This starts
a local web server listening on port 8888.


    h = require("http");

    function onRequest (request, response) {
      response.writeHead(200, {"Content-Type": "text/plain"});
      response.write("Hello Steve");
      response.end();
    }

    srv = h.createServer(onRequest);
    srv.listen(8888);

Note: JavaScript supports annonymous functions. We can compress
the code like this:

	var http = require("http");
	http.createServer(function(request, response) {
	response.writeHead(200, {"Content-Type": "text/plain"});
	response.write("Hello World");
	response.end();
	}).listen(8888);

See [The Node Beginner Book](http://www.nodebeginner.org/).


