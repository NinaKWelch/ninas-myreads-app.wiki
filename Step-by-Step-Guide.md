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

NOTE: If the pages were separate components, the routing is different:

```
<Route exact path="/search" component={searchBooks}/>
<Route exact path="/" component={listBooks}/>

```

## 3. Rendering Books with API

The books on display at the moment are hard coded into the app so they are not coming from the API.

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

Go back to `App.js` and copy one of book links (within `<li></li>` tags) and paste it into the `Book` component. Once this is done, you can remove all book links form `App.js` and import the `Book` component there. 

You can also uncomment the BooksAPI import.

```
import * as BooksAPI from './BooksAPI'
import Book from './Book'
```

We need access to all the books in the API and we can do this by using `componentDidMount()` lifecycle event that fetches the books for us. From there, we can filter books based on the criteria we have chosen.

I have included the books array in the `state` method but I suspect it could be a property instead.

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

Now we can map (loop through) the books array and pass the information to the `Book` component. Each list item requires an unique key and in this case it is the books id property.

```
<ol className="books-grid">
    {books.map((book) => (<Book key={book.id} book={book}/>))}
</ol>
```

Let's go back to the `Book` component and remove all unique content and replace it with information from the API.

The book object keys form API are: title, authors, publishedDate, description, industryIdentifiers, readingModes, pageCount, printType, maturityRating, allowAnonLogging, contentVersion, panelizationSummary, imageLinks, language, previewLink, infoLink, canonicalVolumeLink, id and shelf. 

We will use the title, authors and imageLinks thumbnail.

```
render() {
  const { book } = this.props
  const style = {
      width: 128,
      height: 193,
      backgroundImage: `url(${book.imageLinks.thumbnail})`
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

Now some books are added to the shelves from the API, based on some preset values.

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_400/v1533247689/myreads_4_mmlde7.png)
***

## 4. Search Input

The `BooksAPI` states, that the search method signature is `search(query)`. The `query` (the search term) is a string and it will change states depending on what we type. Let's add `query` to `state`.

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

Currently, the `input` tag has two properties: `type` and `placeholder`. Let's add a `value` property that points to the current `query` and an `onChange` function that will handle the changed state.

```
<input 
    type="text"
    placeholder="Search by title or author" 
    value={query}
    onChange={}
/>
```

Now, we need to create a function that updates the query. 

```
updateQuery = (query) => {
    this.setState({ query: query })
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

Once `escape-string-regexp` and `sort-by` are installed, import them to the `App.js`.

```
import escapeRegExp from 'escape-string-regexp'
import sortBy from 'sort-by'
```

We should only show books that match the search term. To do this, lets add a new variable for search results inside the `render` method.

```
render() {
    let bookSearchResults
    ...
}
```

And then use **regular expressions** to filter books based on what is typed in. (The BooksAPI.search method allows search by title or author.)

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

Now we can create a new array from the search results (instead of the books).

```
<div className="search-books-results">
  <ol className="books-grid">
    {bookSearchResults.map((book) => (<Book key={book.id} book={book}/>))}
  </ol>
</div>
```

If you type something in the search field, it will match books by title or author, but the book selection is very limited.

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_400/v1533251152/myreads_5_cagooc.png)
***

## 5. Sorting Books on Shelves

Each book has select options for the shelves: Currently Reading, Want To Read, Read and None. When we select one of the options, the book should move to the selected shelf (or be removed).

To start, let's add a `shelf` state of `none` to the `Book` component.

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

This stores the value, but the book is not moved based on our selection.

***

Let's go back to `App.js` and think, how the books should be filtered and mapped to different shelves. We can use the `book.shelf` key value of the `book` object to filter books to each shelf.

```
<h2 className="bookshelf-title">Currently Reading</h2>
  <div className="bookshelf-books">
    <ol className="books-grid">
      {books.filter(book => book.shelf === 'currentlyReading').map(book => (<Book key={book.id} book={book}/>))}
    </ol>
  </div>
</div>
```

When I do this, books get sorted on different shelves, based on values passed form the API. 

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_400/v1533497114/myreads_6_c0k1fb.png)
***

We need a function that moves the book to the selected shelf, when it's state changes. This requires the update method from the API. 

```
//udate shelf to current shelf in the API 
//set the state of the book to current shelf
updateBookShelf = (book, shelf) => {
  BooksAPI.update(book, shelf).then(() => {
    book.shelf = shelf
    this.setState(state => ({
      books: state.books.filter(b => b.id !== book.id).concat([book])
    }))
  })
}
``` 

Now we have to pass this function (method) to the `Book` component.

```
{books.filter(book => book.shelf === 'currentlyReading').map(book => (<Book key={book.id} book={book} updateBookShelf={this.updateBookShelf}/>))}
```
***

Back in the `Book` component, we have to pass the current state as an argument to `updateBookShelf` function:

```
//set the state of the shelf to the current shelf
changeShelf = (event) => {
 //set the state to selected shelf
  this.setState({ shelf: event.target.value })

  //pass the new state as an argument to updateBookShelf function
  this.props.updateBookShelf(this.props.book, event.target.value);
}
```

Now the books are changing shelves, but the shelf option shown is not the current shelf. We can fix this by adding a lifecycle event.

```
componentDidMount() {
  this.setState({
    shelf: this.props.book.shelf
  })
}
```

## 6. Showing Search Results from BooksAPI

At the moment, the books that we see are limited to the existing selection.
To see more books, we need to integrate the BookAPI.search method to search results.

Let's create an array for searched books.

```
class BooksApp extends React.Component {
  state = {
    books: [],
    query: '',
    bookSearch: []
  }
  ...
  render() {
    const { books, query, bookSearch } = this.state
    ...
  }
}
```

Next, let's include the search API to the `updateQuery` method and assign the books to the new array. 

```
updateQuery = (query) => {
  this.setState({
    query: query
  })

  //show matching books form API
  //if search field has input
  if (query) {
    BooksAPI.search(query).then((books) => {
      this.setState(state => ({
        bookSearch: books
      }))
    })
  }
}
```

Now that the array for books has changed, we need to make some changes to the earlier code.

```
//show search results by book title or authors
//only when search has input and there is at least one match
//show no results when there is no input or matches
if (query && bookSearch.length) {
  const match = new RegExp(escapeRegExp(query), 'i')
  bookSearchResults = bookSearch.filter((book) => match.test(book.title, book.authors))
} else {
   bookSearchResults = []
}
```

## 7. Image Links

When I tested the search with the allowed search terms I found out the the code breaks if the book does not have a
thumbnail image. To fix this, we have to add a conditional statement to the background image in `Book.js`.

```
backgroundImage: book.imageLinks ? `url(${book.imageLinks.thumbnail})` : ``
```

There may also not be an author, so it may need a conditional statement as well.

```
<div className="book-authors">{book.authors ? book.authors.toString() : ''}</div>
```

That's it (I think)!

***

## Links

* [What's New in Create React App](https://reactjs.org/blog/2017/05/18/whats-new-in-create-react-app.html)
* [Create Apps with No Configuration](https://reactjs.org/blog/2016/07/22/create-apps-with-no-configuration.html)
* [Rendering Elements](https://reactjs.org/docs/rendering-elements.html)
* [DOM Elements](https://reactjs.org/docs/dom-elements.html#all-supported-html-attributes)
* [A Simple React Router v4 Tutorial](https://medium.com/@pshrmn/a-simple-react-router-v4-tutorial-7f23ff27adf)
* [React Images](https://blog.hellojs.org/importing-images-in-react-c76f0dfcb552)
* [Google Books API](https://developers.google.com/books/)