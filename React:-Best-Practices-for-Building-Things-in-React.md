## 1) Make a Wireframe

* Make a wireframe of how you imagine the page will look, bits of interactivity, etc.
* Figure out what kind of data will be returned from your API

## 2) Break the UI into a component hierarchy

* Name every component in the mock that has a single responsibility. You can always subdivide more later.
  * e.g. 'SearchBar', 'ProductTable', 'ProductRow'
* Order them in a hierarchy, where some components are contained within others

## 3) Build a non-interactive version of your React app

* Use props, not state, for things that don't change.

## 4) Figure out the minimal amount of state needed for your app

* What is the smallest number of variables that need to be updated dynamically?
* Everything else can be computed when needed.

## 5) Figure out where your state should live

* This is the hardest bit.
* List all of the components that render something based on a given state.
* The state should live in a common ancestor of all these components.

## Further information

https://reactjs.org/docs/thinking-in-react.html