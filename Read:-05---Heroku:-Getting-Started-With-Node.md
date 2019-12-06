Node.js for beginnners - deploy your blog to Heroku
https://howtonode.org/deploy-blog-to-heroku

Using Node.js as a server part technology for building a web server. Use Heroku cloud app platform to turn this local server into a world wide server. 

500 Error: Processing request error on webpages - issues with a web server. 

Node.js is an open source, cross-platform runtime environment which allows us to build server-side and networking apps. It's written in JS. To create a server: 

- Make JS file (name it server.js)
var http = require("http");

http.createServer(function(request, response) {
  response.writeHead(200, {"Content-Type": "text/plain"});
  response.write("It's alive!");
  response.end();
}).listen(3000);

- Run the server with node server.js
- Server's address: http://localhost:3000/
- To make sure it's a web server and not just code, go to another device, type out http://<IP address within local network>:3000/ in the browser. 
- Results in a client-server model
- Deploy server online so everyone can see it