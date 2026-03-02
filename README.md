1. What is the difference between getElementById, getElementsByClassName, and querySelector / querySelectorAll?
Ans:
getElementById
Selects a single element by its unique id attribute
Returns one element (or null if not found)
Fastest selection method
getElementsByClassName

Selects elements by their class name
Returns a live HTMLCollection (updates automatically when DOM changes)
Can select multiple elements with the same class
querySelector

Selects the first element that matches a CSS selector
Very flexible — can use IDs, classes, attributes, pseudo-classes
Returns a single element (or null)
querySelectorAll

Selects all elements matching a CSS selector
Returns a static NodeList (doesn't update with DOM changes)
Most versatile method for complex selections
Key Differences
Method

2. How do you create and insert a new element into the DOM?
Ans. 
Creating Elements
document.createElement()

Creates a new element node
Element exists in memory but is not yet in the DOM

Inserting Elements into DOM
appendChild()
Adds an element as the last child of a parent

3. What is Event Bubbling? And how does it work?
ans.
mechanism where an event on a nested element "bubbles up" through its parent elements to the root of the document.

4. What is Event Delegation in JavaScript? Why is it useful?
Ans. 
Event Delegation is a technique where instead of attaching event listeners to individual child elements, you attach a single listener to a parent element to handle events for all its children. usefulness of Event Delegation
Performance — Only one event listener instead of many
Memory efficient — Less memory usage, especially with many elements
Dynamic elements — Works for elements added later to the DOM
Less code — Cleaner, more maintainable code

5. What is the difference between preventDefault() and stopPropagation() methods?
Ans.
preventDefault() Prevents the default browser behavior of an element, does NOT stop event bubbling, used for elements with built-in behaviors (links, forms, buttons)
stopPropagation() Stops the event from bubbling up to parent elements, does NOT prevent the default behavior, only affects event propagation