## Call stack
- When a function is called, system sets aside memory in space for that function to do its work
  - These pieces of memory are called _stack frames_ or _function frames_
- More than one function's frame may exist in memory at any given time
  - If one function calls another function, which calls another function, all 3 functions have open frames and have allocated memory, but only 1 frame will be active at a given time 
  - These frames are arranged in a _stack_, the stack in call stack
  - The frame most recently called is on top of the call stack
- When a function returns to the function it was called by, its frame is popped off and the frame below becomes the new active function on the top, and picks up where it left off
- This is what allows recursion to work