# Responsive Web Design
https://learn.shayhowe.com/advanced-html-css/responsive-web-design/

- Mobile growth has exploded onto the scene. The growth of mobile Internet usage has outpaced general Internet usage growth. Responsive web design is building a website suitable to work on every device and every screen size. Responsive specifically means reacting quickly in a good way to change; adaptive means to be easily modified for something new, and mobile means a brand new layout and codebase for mobile usage. The last of these options is least preferred, and the first two generally work best complementing each other. 
- Responsive design is categorized into flexible layouts, media queries, and flexible media. 
- Flexible layouts means using a layout with a malleable grid to fit any width. Most commonly used units are ems and percentages within width/margin/padding. Viewport lengths are also important to use (vw, vh, vmin, vmax). Not recommended to use pixels/inches. A formula to ID proportions of a layout using relative values: **target / context = result** (target width of an element, dividing it by width of its parent element). 
- Media queries allow specifying different styles for individual circumstances (width of viewport, device orientation). Use @media rule inside of a style sheet. Initializing media queries: @media followed by expressions (all, screen, print, tv, braille). Logical operators available to @media are and, not, and only (@media all and (min-width: 800px) and (max-width: 1024px) {...}. Most commonly used are min-width and max-width. Orientation determines device landscape vs. portrait. aspect-ratio specifies ratio of targeted rendering area (min-device-aspect-ratio: 16/9). 
- Mobile first approach keeps in mind development for mobile before anything else, using media queries to add styles as the viewport grows from small to large; going the opposite way on a mobile device uses up bandwidth. 

# Floats
https://css-tricks.com/all-about-floats/

- Images may have text wrap around it as needed (text wraps to the right of a left-floated image, for example). Floated elements remain a part of the flow of the web page, in contrast to absolute positioning (affects positions of other elements). Float property takes on left, right, none, and inherit (assumes float value from parent). Can change an element's changed position due to other floated elements with clear: both (both directions), to disregard the float. Beware of when you want to clear floats to make sure things appear in the right place (after vs. before). Certain techniques can be used to clear floats (empty div method, overflow method, easy clearing method). To make sure images/sidebars aren't pushed down from floated elements, you can use overflow: hidden. 

# Grids
https://css-tricks.com/all-about-floats/

- Just skimming it, it looks like extremely useful information for future CSS work in 301/401. Gives specific code examples for how to form a grid efficiently while also being somewhat responsive. I'll definitely refer to this article in the future

