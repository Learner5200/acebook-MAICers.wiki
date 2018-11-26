## Purpose

* A front-end JavaScript framework
* Aims to beef up the View layer in our MVC, by letting us create **components**, which are highly reusable UI components (e.g. comment boxes, tab bars, lists) - as if we could create our own custom HTML elements with lots of bells and whistles
  * Re-usability in the front-end is the key: saves us having to copy-paste HTML+JS, or use long-winded vanilla workarounds like we did for our single-page web-apps, using 'element.innerHTML' (this is also not great for performance apparently)
* Here's what out web page might look like if we're using components made in react:

```
<HomePage>
     <Header tab-selected=“home” />
     <ScrollingBanner>Welcome to my webpage!</ScrollingBanner>
     <p>Enter your info below if you want to get in touch!</p>
     <ContactForm />
     <Footer />
</HomePage>
```

## JSX and React Elements

* JSX is an extension to JS that basically lets us use HTML tags in JS code: `const element = <h1>Hello World!</h1>`
* Expressions/variables can be interpolated into JSX by wrapping them in {curly braces}
* If a tag is going to be empty, you can just close it immediately with `/>`:
`const element = <img src={user.avatarUrl} />;`
* Something called Babel is used to compile JSX down to `React.createElement()` calls (which take strings instead).
  * It won't remake everything from scratch - it will only make the changes needed to bring the DOM to the desired state

### Rendering

* We usually start with a single 'root' DOM node: `<div id="root"></div>`
* We can then call the ReactDOM.render() method on a JSX element to display the element on the current page.
* React elements are _immutable_: you can't change them or their children once you've made them. The only way to update them is to create a new element and pass it to ReactDOM.render()

## React Components

* Conceptually, React components are just JS functions that take a parameter ('props' - typically a hash/object) and returns React elements. 

```
function Square(props) {
  return (
    <button className="square" onClick={props.onClick}>
      {props.value}
    </button>
  );
}
```

More complex components are JS classes with state and a render method that returns the elements:

```
class ShoppingList extends React.Component {
  render() {
    return (
      <div className="shopping-list">
        <h1>Shopping List for {this.props.name}</h1>
        <ul>
          <li>Instagram</li>
          <li>WhatsApp</li>
          <li>Oculus</li>
        </ul>
      </div>
    );
  }
}
```

* We use classes for complex components that need to have their own state etc, and functions for simple components that only need a render method, maybe conditional on props passed as parameters:
* We **always use Capitalisation** for components.
* Can use components like elements in JSX, and pass them props inside the tags: e.g. `<Welcome name="Sara" />` would call `Welcome({name: "Sara"})`
* It's good to refactor into simpler components that reference other ones via element tags: kind of like OOP. This allows for even more reusability.

* A common convention is to have a single `App()` component with everything else inside it, that we render into the root. This might be different if we're integrating stuff into an existing app, though.

* Side-thought: to integrate with Ruby, would we be able to turn a ruby object into a JS object and pass this object as the props, thus giving React access to all of that object's methods?


## Props and State

### Props

* A prop is a property of a react component, a bit of data.
* Information flows in React apps by passing props, e.g. from parent element to their children:

```
class Board extends React.Component {
  renderSquare(i) {
    return <Square value={i} />;
  }
class Square extends React.Component {
  render() {
    return (
      <button className="square">
        {this.props.value}
      </button>
    );
  }
}
```
* Can use {} tags in JSX to pass javascript functions as props, which is useful for event handlers etc.

### State

* Convention to store private state of a component in the `this.state` property:
  * This is initialized in the constructor: after `super(props)` we put `this.state = {property: default}`
* The `this.setState({property: value})` method changes the state of an element, and tells React to re-render it to reflect the changes (this is often attached to event handlers etc.)
  * setState merges the object provided into the current state, so we only need to specify changes/new additions
* Only class components (not functions) have state.


```
class Square extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: null,
    };
  }

  render() {
    return (
      <button
        className="square"
        onClick={() => this.setState({value: 'X'})}
      >
        {this.state.value}
      </button>
    );
  }
}
```


* It is common practice to refactor React code to 'lift state' from components to their parents (e.g. to have a hash representing the state of every Square in a tic-tac-toe board, which lives in the Board class)
* Can pass key bits of logic, information, etc. from parent to child when the child is created:

```
renderSquare(i) {
    return (
      <Square
        value={this.state.squares[i]}
        onClick={() => this.handleClick(i)}
      />
    );
  }

class Square extends React.Component {
  render() {
    return (
      <button
        className="square"
        onClick={() => this.props.onClick()}
      >
        {this.props.value}
      </button>
    );
  }
}
```

* **React components must never modify their props** - props should be read only!

## Handling Events

* Can add an event listener to an element pretty easily:

```
function ActionLink() {
  function handleClick(e) {
    e.preventDefault();
    console.log('The link was clicked.');
  }

  return (
    <a href="#" onClick={handleClick}>
      Click me
    </a>
  );
}
```

## Forms

* Forms already have their own state - but we want the state of the React component to be the ultimate authority. So we create what's called a 'controlled component' - an input element whose value is controlled by React.

```
class NameForm extends React.Component {
  constructor(props) {
    super(props);
    this.state = {value: ''};

    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleChange(event) {
    this.setState({value: event.target.value});
  }

  handleSubmit(event) {
    alert('A name was submitted: ' + this.state.value);
    event.preventDefault();
  }

  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Name:
          <input type="text" value={this.state.value} onChange={this.handleChange} />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
}
```

* With a controlled component, every state mutation has an associated handler function. Whenever we type in the input, it changes the state of the component and updates the value of the input.
* We can override the handler function to enforce or transform whatever we like: e.g. that the input be upper case.

* If this sounds tedious, there is a popular tool called [Formik](https://jaredpalmer.com/formik) that does it all for you.

## Lists and Keys

* When we render lists in React, we use **keys** to specify the identity of each item:

`<li key={user.id}>{user.name}: {user.taskCount} tasks left</li>`

* Key is a special reserved property used for this purpose.
* Keys need to be unique between components and their siblings (but not globally).

## The Lifecycle and lifecycle methods
* We want some things to happen whenever our component is rendered to the DOM for the first time (i.e. just after initial rendering): this is called **mounting**
* We want other things to happen whenever this bit of DOM is removed: this is called **unmounting**
* We declare special **lifecycle methods** on a component class to run code on mounting and unmounting:

```
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {date: new Date()};
  }

  componentDidMount() {

  }

  componentWillUnmount() {

  }

  render() {
    return (
      <div>
        <h1>Hello, world!</h1>
        <h2>It is {this.state.date.toLocaleTimeString()}.</h2>
      </div>
    );
  }
}
```


## 'Create React'

* There is a command line command with node called `create-react-app [name]` that gets you started.


## More Information

Here: https://reactjs.org/docs/state-and-lifecycle.html