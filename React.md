## Rendering into the DOM

Let’s say there is a <div> somewhere in your HTML file:

```
<div id="root"></div>
```

A very basic React page code looks like this:

```
ReactDOM.render(
  <h1>Books</h1>,
  document.getElementById('root')
);
```

## Rendering an Element into the DOM

Elements are the smallest building blocks of React apps. An element describes what you want to see on the screen:

```
const element = <h1>Books</h1>;
```

To render a React element into a root DOM node, pass both to ReactDOM.render():

```
const element = <h1>Books</h1>;
ReactDOM.render(element, document.getElementById('root'));
```

## JSX Syntax

React uses syntax extension to JavaScript called **JSX**. React doesn’t require using JSX, but most people find it helpful as a visual aid when working with UI inside the JavaScript code. 

You can put any valid JavaScript expression inside the curly braces in JSX.

```
function addBook(book) {
  return book.name + ' by ' + book.author;
}

const book = {
  name: 'Theaetetus',
  author: 'Plato'
};

const hasRead = (
  <h3>Have you read {addBook(book)}?</h3>
);

ReactDOM.render(
  hasRead,
  document.getElementById('root')
);
```

You can use JSX inside of **if** statements and **for** loops, assign it to variables, accept it as arguments, and return it from functions:

```
function searchBook(book) {
  if (book) {
    return <h3>{addBook(book)} is available!</h3>;
  } else
  return <h3>No results.</h3>;
}
```

## Components

The simplest way to define a component is to write a JavaScript function:

```
function BookName(book) {
  return <h3>Did you mean {book.name}?</h3>;
}
```

or in ES6:

```
class BookName extends React.Component {
  render() {
    return <h3>Did you mean {this.book.name}?</h3>;
  }
}
```

Always start component names with a capital letter.

React treats components starting with lowercase letters as DOM tags. For example, <div /> represents an HTML div tag, but <BookName /> represents a component and requires BookName to be in scope.

## Props

Elements can also represent user-defined components. When React sees an element representing a user-defined component, it passes JSX attributes to this component as a single object. We call this object “props”.

```
const element = <BookName name="Theaetetus" />;
```

## Composing Componets

Components can refer to other components in their output. A button, a form, a dialog, a screen: in React apps, all those are commonly expressed as components.

```
function BookName(book) {
  return <h3>{book.name}</h3>;
}

function App() {
  return (
    <div>
      <BookName name="First Book" />
      <BookName name="Second Book" />
      <BookName name="Third Book" />
    </div>
  );
}

ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```

Don’t be afraid to split components into smaller components. A good rule of thumb is that if a part of your UI is used several times (Button, Panel, Avatar), or is complex enough on its own (App, FeedStory, Comment), it is a good candidate to be a reusable component.

Whether you declare a component as a function or a class, it must never modify its own props. **All React components must act like pure functions with respect to their props.**

## Forms

An input form element whose value is controlled by React is called a “controlled component”. For example, a mutable state of `<input>` is typically kept in the `state` property of components, and only updated with `setState()`.

Since the `value` attribute is set on our **form element**, the displayed value will always be `this.state.value`, making the React state the source of truth. Since `handleChange` runs on every keystroke to update the React state, the displayed value will update as the user types.



***


Links

* [Functional Components vs. Stateless ](https://tylermcginnis.com/functional-components-vs-stateless-functional-components-vs-stateless-components/)
* [Identify Where Your State Should Live](https://reactjs.org/docs/thinking-in-react.html#step-4-identify-where-your-state-should-live)