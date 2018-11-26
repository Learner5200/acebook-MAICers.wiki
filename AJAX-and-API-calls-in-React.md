* React can be used with any library we like to do AJAX calls: e.g. [Axios](https://github.com/axios/axios) [jQuery](https://api.jquery.com/jQuery.ajax/) AJAX, or just fetch.
* Axios looks like a slightly leaner, more intuitive alternative to fetch that still uses promises but cuts out the middle man and handles errors in a better way.
* Apparently it's good to embed our AJAX calls inside a `componentDidMount()` method, which gets called at a point in the [component lifecycle](http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/) after the constructor and render method when a component is being created and inserted into the DOM. e.g:

```
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      error: null,
      isLoaded: false,
      items: []
    };
  }

  componentDidMount() {
    fetch("https://api.example.com/items")
      .then(res => res.json())
      .then(
        (result) => {
          this.setState({
            isLoaded: true,
            items: result.items
          });
        },
        // Note: it's important to handle errors here
        // instead of a catch() block so that we don't swallow
        // exceptions from actual bugs in components.
        (error) => {
          this.setState({
            isLoaded: true,
            error
          });
        }
      )
  }

  render() {
    const { error, isLoaded, items } = this.state;
    if (error) {
      return <div>Error: {error.message}</div>;
    } else if (!isLoaded) {
      return <div>Loading...</div>;
    } else {
      return (
        <ul>
          {items.map(item => (
            <li key={item.name}>
              {item.name} {item.price}
            </li>
          ))}
        </ul>
      );
    }
  }
}
```

