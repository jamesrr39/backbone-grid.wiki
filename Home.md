Welcome to the backbone-grid wiki!

Backbone-grid was created to provide a lightweight grid that works well with backbone collections. It features:
* Event listeners on model changes, additions to the collection and deletions that automatically update the grid. No need to remember refresh the grid after a change somewhere in the collection, the library takes care of that for you!
* Filter and sort functions that can be passed in at initialisation (and changed throughout the life of the grid).
* A built-in simple template engine that provides XSS protection out of the box, which doesn't use [unsafe-eval] (https://developer.chrome.com/extensions/sandboxingEval) (so no headaches when developing for the Chrome platform!), but also compatibility with other template engines, should that be desired (for doing more than displaying data).
* A good test suite with specific tests to ensure XSS protection and other template engine compatibility, as well as more standard tests that test the rendering, action on adding, deleting, filtering, etc... functionality.
