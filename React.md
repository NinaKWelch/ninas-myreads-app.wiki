## Render a page

A very basic React page code looks like this:

```
ReactDOM.render(
  <h1>Books</h1>,
  document.getElementById('root')
);
```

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


