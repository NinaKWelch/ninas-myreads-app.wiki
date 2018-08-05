## 1. Set up React

Open command line terminal and go to the project root directory. 
* Run `npm install` to install all project dependencies
* Run `npm start` to start the development server

## 2. Installing the Router

Go to the root document folder and run `npm install --save react-router-dom` to install the router 

Once the router is installed, you should see it in `package.json` dependencies.

Open the `index.js` and import the router there and render the router.

```
import {BrowserRouter} from 'react-router-dom'

ReactDOM.render(
  <BrowserRouter>
    <App />
  </BrowserRouter>, 
document.getElementById('root'))
```

Now that the router is in operation, we can create unique page URLs for the two pages of the app: 

1. Book shelf for ordering the books based on three criteria
- Currently Reading
- Want to Read
- Read
2. Search page where you can find new books to add to your shelf

To do so, open `App.js` and import `Route` and `Link` components from the router

```
import { Route, Link } from `react-router-dom`
``` 

Next, Wrap a `Route` JSX with `path` property around each page in `App.js` by replacing this code: 

```
{this.state.showSearchPage ? ( ... ) : ( ... )}
```

With

```
<Route exact path="/search" render={() => ( ... )}/>
<Route exact path="/" render={() => ( ... )}/>
```

Once you have added routing you can remove all the contents from the `state` method.

Next, lets add the links to each page.

On search page, replace `<a className="close-search" onClick={() => this.setState({ showSearchPage: false })}>Close</a>` with `<Link className="close-search" to="/">Close</Link>`

On home page, replace `<a onClick={() => this.setState({ showSearchPage: true })}>Add a book</a>` with `<Link to="/search">Add a book</Link>`

Now the links are working and we have two pages with unique URLs.

**TODO: if the pages will be in a separate component, the routing is different:**

```
<Route exact path="/search" component={searchBooks}/>
<Route exact path="/" component={listBooks}/>

```

## 3. Rendering Books with API

The books on display at the moment are hard coded into the app so they are not coming from the Books API.

Let's create a `Book.js` file as a component that can be applied to any book.

```
import React from 'react'

class Book extends React.Component {
  render() {
    return (
    )
  }
}

export default Book
```

Go back to `App.js` and copy one of books within `<li></li>` tags and paste it into `Book` component. Once you've done this, you can remove all books form `App.js` and import the `Book` component. You can also uncomment the BooksAPI import.

```
import * as BooksAPI from './BooksAPI'
...
import Book from './Book'
```

To import the books from API we need to add a state for the books and use lifecycle event to fetch the books from API.

```
class BooksApp extends React.Component {
    state = {
    books: []
  }

  //lifecycle event for API requests
  componentDidMount() {
    BooksAPI.getAll().then((books) => {
      this.setState({ books })
    })
  }

  render() {
    const { books } = this.state
    ...
}
```


Now we can map the books array into each unordered list (including the search page). Each book needs a key that is unique and in this case it is the books id property.

```
<ol className="books-grid">
    {books.map((book) => (<Book key={book.id} book={book}/>))}
</ol>
```

Let's go back to the `Book` component and remove all unique content and replace it with the book property.

```
render() {
  const { book } = this.props
  const style = {
      width: 128,
      height: 193,
      backgroundImage: 'url(${book.imageLinks.thumbnail})'
  }

  return (
      <li>
        <div className="book">
          <div className="book-top">
            <div className="book-cover" style={style}></div>
            <div className="book-shelf-changer">
              <select>
                <option value="move" disabled>Move to...</option>
                <option value="currentlyReading">Currently Reading</option>
                <option value="wantToRead">Want to Read</option>
                <option value="read">Read</option>
                <option value="none">None</option>
              </select>
            </div>
          </div>
          <div className="book-title">{book.title}</div>
          <div className="book-authors">{book.authors}</div>
        </div>
      </li>
  )
}
``` 

Now all the books are rendering on all shelves and as well as the search page (no images though!?).

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_400/v1533247689/myreads_4_mmlde7.png)
***

## 4. Search Input


The search method signature is `search(query)`. The `query` (the search term) is a string and it will have different states depending on what we type.

Let's add `query` to `state`.

```
state = {
    books: [],
    query: ''
}
...
render() {
    const { books, query } = this.state
    ...
}
```

Currently the input only has a type and placeholder property. Let's add a value property that points to the current `query` and an `onChange` function that will handle the changed state.

```
<input 
    type="text"
    placeholder="Search by title or author" 
    value={query}
    onChange={}
/>
```

Now, we need to create the the method that updates the query. (The `trim` is for no-trailing-spaces.)

```
updateQuery = (query) => {
    this.setState({ query: query.trim() })
}
```

Once this is done, we can pass it to the `onChange` function

```
onChange={(event) => this.updateQuery(event.target.value)}
```

***
The logic here is the following:

1. The user enters text into the input field.
2, An event listener invokes the updateQuery() function on every onChange event.
3. updateQuery() then calls setState(), merging in the new state to update the component's internal state.
4. Because its state has changed, the ListContacts component re-renders.
***

There are some helpers we can install to handle the search filtering. Go to the root document folder in command line terminal and run `npm install --save escape-string-regexp sort-by`

Once they are installed, import them to the `App.js`.

```
import escapeRegExp from 'escape-string-regexp'
import sortBy from 'sort-by'
```

At the moment, we're mapping all the books, but we really want to filter them based on the search term.

We'll start by adding a new variable for search results inside the render method.

```
render() {
    let bookSearchResults
    ...
}
```

Then we use regular expressions to filter books based on what is typed in. (The BooksAPI.search method allows search by title or author.)

```
if (query) {
    const match = new RegExp(escapeRegExp(query), 'i')
    bookSearchResults = books.filter((book) => match.test(book.title, book.authors))
} else {
    bookSearchResults = books
}
```
Lastly, we sort the books in alphabetical order by the book title.

```
bookSearchResults.sort(sortBy('title'))

```

Last thing we need to do to make all this work, is to map the books by search results.

```
<div className="search-books-results">
  <ol className="books-grid">
    {bookSearchResults.map((book) => (<Book key={book.id} book={book}/>))}
  </ol>
</div>
```

Now we can type something in the search field and find books by title or author.

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_400/v1533251152/myreads_5_cagooc.png)
***

## 5. Sorting Books on Shelves

Each book has a select options, so we can deside which shelf we want to place the book (if any).

To start, let's add a state for the shelf in `Book` component with a default value of none (one of the options).

```
class Book extends React.Component {
    state = {
    shelf: 'none'
  }
}
```

Next, let's create a `changeShelf` method to store the new state for the shelf.

```
changeShelf = (event) => {
    this.setState({ shelf: event.target.value })
}

render () {
    const {shelf} = this.state
    ...
    return (
    ...
        <select value={shelf} onChange={this.changeShelf}>
    ...
    )
}
```

Now, let's go back to `App.js` and think, how the books should be filtered and mapped to different shelves.

```
<h2 className="bookshelf-title">Currently Reading</h2>
  <div className="bookshelf-books">
    <ol className="books-grid">
      {books.filter(book => book.shelf === 'currentlyReading').map(book => (<Book key={book.id} book={book}/>))}
    </ol>
  </div>
</div>
```

When I do this, books get sorted on different shelves, but they don't relate to the selected shelves. instead the values seem to come from the API. We need to clear these and show books based on our selection.

Before doing that, let's create a function that moves the book to the right shelf, when it's state is updated. This requires the update method from the API. 

```
updateBookShelf = (book, shelf) => {
  BooksAPI.update(book, shelf).then(() => {
    book.shelf = shelf
    this.setState(state => ({
      //books: state.books.filter(b => b.id !== book.id).concat([book])
    }))
  })
}
``` 

Now we have to pass this function (method) to the `Book` component.

```
{books.filter(book => book.shelf === 'currentlyReading').map(book => (<Book key={book.id} book={book} updateBookShelf={this.updateBookShelf}/>))}
```

And in the `Book` component, we have to pass the new state as an argument to this function:

```
//set the state of the shelf to the current shelf
changeShelf = (event) => {
 //set the state to selected shelf
  this.setState({ shelf: event.target.value })
  this.props.updateBookShelf(this.props.book, event.target.value);
}
```

Now the books are changing shelves, but the shelf option is no longer the selected one.

We'll fix this by adding a lifecycle event.

```
componentDidMount() {
  this.setState({
    shelf: this.props.book.shelf
  })
}
```

## 6. Showing Search Results from BooksAPI

At the moment, the books that we see are limited to the ones whose state was already on one of the shelves.
To see more books, we need to integrate the BookAPI.search method to the search results.

***

## Links

* [What's New in Create React App](https://reactjs.org/blog/2017/05/18/whats-new-in-create-react-app.html)
* [Create Apps with No Configuration](https://reactjs.org/blog/2016/07/22/create-apps-with-no-configuration.html)
* [Rendering Elements](https://reactjs.org/docs/rendering-elements.html)
* [DOM Elements](https://reactjs.org/docs/dom-elements.html#all-supported-html-attributes)
* [A Simple React Router v4 Tutorial](https://medium.com/@pshrmn/a-simple-react-router-v4-tutorial-7f23ff27adf)
* [React Images](https://blog.hellojs.org/importing-images-in-react-c76f0dfcb552)