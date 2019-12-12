## Functional programming
- https://medium.com/the-renaissance-developer/concepts-of-functional-programming-in-javascript-6bc84220d2aa
- Functional programming: programming paradigm for building structures and elements of computer programs (as opposed to object-oriented programming); treats computation as evaluation of mathematical functions
- Pure functions: return same result if given same arguments, no observable side effects
- Impure functions: uses global object that was not passed in as a parameter (external objects)
  - If function reads external files, it is not a pure function since the file's contents can change
  - Random number generators
  - Side effects: modifying global object or parameter passed in by reference
- Mutability discouraged in functional programming
- Isolating functions from other functions is good, since they won't impact other parts of the system
- Pure functions are stable, consistent, predictable
- Immutable data: can't change it once created
- Recursion allows variables to stay immutable
- Can handle mutations via function composition (chaining)
- Referential transparency
  - Function consistently yields same result for same input
- Pure functions + immutability = referential transparency
- Higher order functions
  - Takes in 1+ functions as arguments, or returns function as a result
  - Declarative approach
  - Filter
  - Map
  - Reduce

## Refactoring JS
- https://dev.to/healeycodes/refactoring-javascript-for-performance-and-readability-with-examples-1hec
- Break functions up - single responsibility principle
- Return early from functions
- Functions should be able to be read like sentences
- Use good variable names
- Check for web APIs before implementing own functionality
- Important to get code right the first time because in business, not much value in refactoring, and hard to convince managers that it's worth the effort

## Promise.all
- https://javascript.info/promise-api 
- 5 static methods in Promise class
- Promise.all: runs many promises to execute in parallel and wait until all are ready
  - Ex. download all URLs in parallel, execute content when all are ready
  - let promise = Promise.all([...promises...]);
  - If any of the promises rejected, promise returned by Promise.all immediately rejects with that error
- Promise.allSettled: waits for all promises to settle (even if one fails, still goes on with others)
- Promise.race: waits only for first settled promise and gets its result (or error)
- Promise.resolve/reject: rarely needed in modern code (async/await take its place)
- Promise.reject: creates rejected promise with error