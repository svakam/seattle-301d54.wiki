Node is a JS runtime environment built on Chrome's V8 JS engine. It uses an event-driven non-blocking input/output model that makes it lightweight and fast. 

V8 JS Engine
- Open-source JS engine that runs in Chrome, Opera, Vivaldi browsers
- Was designed with performance in mind and is responsible for compiling JS directly to native machine code that computer can work on
- Node is built on V8 with enhancements (file system API, HTTP library, others). 
- Thus, Node.js is a runtime we can use to execute JS on our computers - in other words, it's a JS runtime

Install Node.js

What is Node.js used for?
- Used to install and run various build tools. These tools automate the process of developing a JS app. Apps these days are heavily reliant on Node.js, so we will be running into it a lot from here on out. 

Downsides to Node.js
- Node runs in a single thread
- Blocking I/O calls should be avoided
- Errors should be handled well in case of crash