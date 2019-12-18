https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data

## Sending form data
- Once form data validated on client side, ok to submit form
- Where does the data go, and how do we handle it when it gets there
- Security concerns for sending form data

## Where does the data go
- Client/server architecture
  - Client (usually web browser) sends request to server (Apache, Nginx, IIS, Tomcat) via HTTP (HT Transfer Protocol)
    - HTML form nothing more than configuring HTTP request to send data to server; enables user to provide info to be delivered in HTTP
  - Server answers request also using HTTP
- Client side: defining how to send data
  - Form element defines this
  - This requires specifying action and method attributes in HTML
    - Action's value can be an absolute or relative URL
    - If not specified, default to send to same page
  - Names/values of non-file form controls sent to server as name=value pairs joined with &'s
  - Action value: file on the server that can handle incoming data (server-side validation of data)
  - Server responds: handling data and loading URL defined by action, causing new page load or refresh of existing page
  - Method attribute
    - Defines how data is sent
    - HTTP allows for POST, GET, UPDATE, DELETE, of which the former two are most commonly used
      - Every time a resource is needed from the web, browser sends request to URL
      - HTTP request = header (global metadata) and body (contains necessary info for server to process the request)
      - GET
        - Used by browser to ask server to send back given resource

