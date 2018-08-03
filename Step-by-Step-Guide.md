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



OLD
****



## 3. Book Component

The most repetitive part of the code are the books, so they should have their own component.





At the outset, we can create three component files inside the `src` folder:
* ListBooks.js
* SearchBooks.js
* Book.js

On each of these, add the required component code. For example, for `ListBooks` it would be:

```
import React from 'react'

class ListBooks extends React.Component {
  render() {
    return (
      
    )
  }
}

export default ListBooks
```

`ListBooks` and `SearchBooks` are our pages. Both of them have a link, so we need to import the router `Link` component to both of them and remove the `Link` reference form the `App.js` import statement.

```
import { Link } from `react-router-dom`
```

Now we can copy the page content inside the each `Route` tag in `App.js` and paste it inside the `return` statement of `ListBooks` and `SearchBooks` components.

Once this is done, let's import the two components back to `App.js`, render them with JSX code and tidy up the `Route` tags.

```
import React from 'react'
// import * as BooksAPI from './BooksAPI'
import './App.css'
import { Route } from 'react-router-dom'
import SearchBooks from './SearchBooks'
import ListBooks from './ListBooks'


class BooksApp extends React.Component {

  render() {
    return (
      <div className="app">
        <Route exact path="/search" render={() => <SearchBooks/>}/>
        <Route exact path="/" render={() => <ListBooks/>}/>
      </div>
    )
  }
}

export default BooksApp
```

Now we are back to two separate pages with each of the links working.

Lastly, let's add the content to the book component. The contents within `<li><div className="book">...</div></li>` in `ListBooks` are unique to each book, but their elements are the same.

Copy one of these sections and paste is inside the `Book` component. Then go back to `ListBooks`, import the `Book` component and clear all the books and replace the code with `<Book/>` JSX tag.

```
import Book from './Book'

class ListBooks extends React.Component {

  render() {
    return (
      <div className="list-books">
        <div className="list-books-title">
          <h1>MyReads</h1>
        </div>
        <div className="list-books-content">
          <div>
            <div className="bookshelf">
              <h2 className="bookshelf-title">Currently Reading</h2>
              <div className="bookshelf-books">
                <ol className="books-grid">
                  <Book/>
                </ol>
              </div>
            </div>
            <div className="bookshelf">
              <h2 className="bookshelf-title">Want to Read</h2>
              <div className="bookshelf-books">
                <ol className="books-grid">
                  <Book/>
                </ol>
              </div>
            </div>
            <div className="bookshelf">
              <h2 className="bookshelf-title">Read</h2>
              <div className="bookshelf-books">
                <ol className="books-grid">
                  <Book/>
                </ol>
              </div>
            </div>
          </div>
        </div>
        <div className="open-search">
          <Link to="search">Add a book</Link>
        </div>
      </div>
    )
  }
}
```

To make the `Book` component applicable for all books, let's replace any unique content with something generic.

```
class Book extends React.Component {

    render() {
    	return (
        <li>
	    <div className="book">
	        <div className="book-top">
	            <div className="book-cover" style={(width: 128, height: 193, backgroundImage: '')}></div>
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
	        <div className="book-title">Title</div>
	        <div className="book-authors">Author</div>
	    </div>
        </li>
    	)
    }
}
```

If you look in the browser, there will be one book on each shelf without images or unique content.

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_350/v1533146907/myreader_1_lbt7ql.png)
***

## 5. Rendering Books

The `ListBooks` page will render books based on our choices and the list of books will update accordingly. 
The list of available books does not change, so it can be fetched as a prop.

Let's test this bu creating a books array
This means we need to add a state object with an array of books inside `ListBooks.js`.

```
class BooksApp extends React.Component {
    const books = [
        {name: 'Book 1', author: 'Author 1', id: 1},
        {name: 'Book 2', author: 'Author 2', id: 2},
        {name: 'Book 3', author: 'Author 3', id: 3}
    ]
    ...
}
```

Now we can map through the `books` array. Each book should have an unique `key` prop, and for the books it will be the book's id. The books themselves don't change their state so they can be passed as props.

```
<ol className="books-grid">
    {this.props.books.map(book => <Book key={book.id} book={book}/>)}
</ol>
```

To render each book, we need to go back to `Book` component and add the prop value for `book`. 

```
class Book extends React.Component {
    render() {
        const book = '';
    
    }
}
```

let's also add the books title and author.

```
<div className="book-title">{this.props.book.name}</div>
<div className="book-authors">{this.props.book.author}</div>
```

At this point we can see all three books on each shelf.

***
![](http://res.cloudinary.com/ninaw/image/upload/c_scale,w_500/v1533208140/myreads_2_weiizl.png)
***

## 6. Connecting to API

To display real books, we need to fetch them form `BooksAPI` constructor. 

First, let's import the API and empty the `books` array.

```
import * as BooksAPI from './BooksAPI'

class ListBooks extends React.Component {
    state = {
        books: []
    }
}
```

Next, we need to use fetch the books with `getAll` function and add them to the to `books` state.

```
//lifecycle event for API requests
componentDidMount() {
    BooksAPI.getAll().then((books) => {
        this.setState({ books })
    })
}
```

Now the books are rendering without images, titles or authors. Let's open the `Book` component and change the prop names.

```
<div className="book-title">{this.props.book.title}</div>
<div className="book-authors">{this.props.book.authors}</div>
```

**TODO: connect image**

## 7. Selecting a book shelf

The books will be placed on our chosen shelf, so we have to set a state for the books that corresponds to what we have selected.

Currently, when we select a value form selection option it will change, but the book stays on the same shelf.

***
![](http://res.cloudinary.com/ninaw/image/upload/v1533214590/myreads_3_mgkkvl.png)
***

We need to change this, so that the book will move to the selected shelf.

Lets's start by adding a state for a shelf and a method for `setState` that will change the shelf based on our choice. The default shelf value will be `none`.

```
class Book extends React.Component {
    state = {
        shelf: 'none'
    }
    
    changeShelf(event) {
        this.setState({shelf: event.target.value})
    }
}
```

Next, lets call the `changeShelf` method by passing it into the `onChange` attribute and setting a value attribute to the `shelf` state.

```
<select onChange={this.changeShelf} value={this.state.shelf}>
```

**TODO: update the shelves on change**





***

## Links

* [What's New in Create React App](https://reactjs.org/blog/2017/05/18/whats-new-in-create-react-app.html)
* [Create Apps with No Configuration](https://reactjs.org/blog/2016/07/22/create-apps-with-no-configuration.html)
* [Rendering Elements](https://reactjs.org/docs/rendering-elements.html)
* [DOM Elements](https://reactjs.org/docs/dom-elements.html#all-supported-html-attributes)
* [A Simple React Router v4 Tutorial](https://medium.com/@pshrmn/a-simple-react-router-v4-tutorial-7f23ff27adf)
* [React Images](https://blog.hellojs.org/importing-images-in-react-c76f0dfcb552)