Node is an asynchronous non blocking framework built on google's chrome v8 engine.
non blocking means it can serve multiples request right after the other (without waiting for the first request to be responded) this way of delegating tasks makes it a very versatile framework.

we can set up server by writing the following code: 

```
const http = require('http');  // using the require function with http Node module  The HTTP module can create an HTTP 
                              //server that listens to server ports and gives a response back to the client.

http.createServer((request, response) => {
  response.writeHead(200);
  response.end('Hello, World!');
}).listen(3000); // number of port

console.log('Server running on http://localhost:3000');
```