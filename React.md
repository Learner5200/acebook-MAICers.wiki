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

## JSX

* JSX is an extension to JS that basically lets us use HTML tags in JS code: `const element = <h1>Hello World!</h1>`
* Expressions/variables can be interpolated into JSX by wrapping them in {curly braces}
* If a tag is going to be empty, you can just close it immediately with `/>`:
`const element = <img src={user.avatarUrl} />;`
* Something called Babel is used to compile JSX down to `React.createElement()` calls (which take strings instead).
* The ReactDOM.render() method is used to display these elements on the current page.

## React Components

* React components are just JS functions (or classes) that take parameters and have a render function that returns some bit of JSX representing an element:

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

```
function Square(props) {
  return (
    <button className="square" onClick={props.onClick}>
      {props.value}
    </button>
  );
}
```

## Props and State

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

* Convention to store private state of a component in the `this.state` property, which is initialized in the constructor. Can then call this.setState to change it for event handlers etc.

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

* Can use {} tags in JSX to pass javascript functions as props, which is useful for event handlers etc.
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

### Keys

* When we render lists in React, we use **keys** to specify the identity of each item:

`<li key={user.id}>{user.name}: {user.taskCount} tasks left</li>`

* Key is a special reserved property used for this purpose.
* Keys need to be unique between components and their siblings (but not globally).

## 'Create React'

* There is a command line command with node called `create-react-app [name]` that gets you started.