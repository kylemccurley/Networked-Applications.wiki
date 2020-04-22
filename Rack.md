## What is Rack?
* Serves as the middle-man between a web-server and ruby code.![Rack Diagram](https://miro.medium.com/max/1134/0*GN3ldsyRjwXwqdHO.png).
* The interface between Ruby Code and a Web Server. 

## Benefits of Rack: 
* Allows for web servers to be interchangeable
  * When a new server comes out or an application needs another server, the developer does not need to reformat the Ruby code to adjust to the new requirements of that web-server. Rack makes the communication standard between Ruby and other web-servers universal. So, integrating a new server is only a matter or getting rid of the old server and placing the new in place of it. As long as the server know how to communicate with Rack, then the server can communicate with the Ruby code.

* Allows for Different Frameworks to Be Interchangeable
  * For a framework to render Ruby Code able to respond to routes and send responses, Rack creates a standard for Ruby code to follow. As such, the format for HTTP requests and responses is standardized, so frameworks are able to easily be interchanged with Ruby Code, without the need to reformat routes, responses, requests, etc.

## Bottom Line
Rack standardizes the communications between a web server and application code, making the infrastructure for an application much more flexible, legible, and smooth.