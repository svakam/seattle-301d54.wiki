## Using EJS to template your Node application
- MEAN applications and Angular acts are mainstream template engines for making quick Node apps
- For quicker templating, Jade is the view engine for Express by default, but syntax is convoluted
- EJS is one alternative that does this job well and is easy to set up

## Setup
- Templating done inside of views folder, and the rest is standard Node practice
```
- views
------ partials
------------- footer.ejs
------------- head.ejs
------------- header.ejs
------ pages
------------- index.ejs
------------- about.ejs
- package.json
- server.js
```
- package.json holds Node app info and dependencies (express and EJS) 

### Node setup
- package.json has project setup info
```
{
     "name": "node-ejs",
     "main": "server.js",
     "dependencies": {
           "ejs": "^1.0.0",
           "express": "^4.6.1"
     }
}
```

- All we need is Express and EJS, then install dependencies defined
  - npm install
- Now that installation is complete, configure app to use EJS and set up routes to pages (index and about) - all done within server.js
```
// server.js
// load the things we need
var express = require('express');
var app = express();

// set the view engine to ejs
app.set('view engine', 'ejs');

// use res.render to load up an ejs view file

// index page 
app.get('/', function(req, res) {
    res.render('pages/index');
});

// about page 
app.get('/about', function(req, res) {
    res.render('pages/about');
});

app.listen(8080);
console.log('8080 is the magic port');
```
- Set EJS as view engine using app.set('view engine', 'ejs');
- Send a view to the user by using res.render() - will look in a views folder for the view

### Start server
- node server.js
- http://localhost:8080 and http://localhost:8080/about will allow us to see app in browser
- Need to define view files

## EJS partials footer.ejs, head.ejs, header.ejs
- Code that is reused in apps will be put in partials to be use all across the site
- Once partials defined call them in the files we need them
- Syntax to use EJS partial: <% include FILENAME %>

## Passing data to views
- Define basic variables and a list to pass to home page
- Single variable: to echo one, use <%= tagline %>
- Looping over data: use .forEach

## Advanced layouts
- EJS doesn't support ability to have layouts - so far, just brought in other partials

## Conclusion
- EJS allows us to make quick apps when the app won't contain overly complex features, by using partials and having ability to pass variables to views