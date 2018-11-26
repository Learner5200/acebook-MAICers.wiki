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
* The ReactDOM.render() method is used to display these elements on the current page.

## React Components

* React components are just JS functions (or classes) that return some bit of JSX representing an element:

```
function Welcome(props) {
    return <h1>Hello {props.name}!</h1>;
}
ReactDOM.render(<Welcome name="John Doe"/>, document.getElementById('root'));
```


## 'Create React'

* There is a command line command with node called `create-react-app [name]` that gets you started.