jQuery - fast, small, feature-rich JS library

DOM traversal and manipulation is much easier and more efficient
- $('button.continue').html('Next step...')
  - $ = use jQuery
  - $('') = get the DOM element contained within the quotes
  - .html() = gets the HTML content within the element, including tags
  - .html('') = sets the HTML content of the retrieved element to be what is included within the quotes
- attr() = Get the attribute of the retrieved element (including something within the parentheses sets the attr to be that content
- .on(event, callback) = event listeners - including the .on gives more functionality for the programmer
- .find() = find an element contained within the retrieved element
- .hide() = hide the matched elements

Event delegation
- The child of the retrieved element must be specified as a parameter of the event listener in order to place en element on that child