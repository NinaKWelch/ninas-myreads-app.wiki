## 1. Planning

When we know the app structure, we can decide what components we should create. Myreads has two pages

1. Search Page
    - Search Books Bar
    - Search Books Results
        - Book
            - Book Shelf Changer
2. List Books Page
    - Currently Reading
        - Book
            - Book Shelf Changer
    - Want To Read
        - Book
            - Book Shelf Changer
    - Read
        - Book
            - Book Shelf Changer

Based on this, we can create components and a hierarchy for how they relate to each other
* App / imports: SearchBooks & ListBooks
* SearchBooks / imports: SearchBooksBar & SearchBooksResults
* ListBooks / imports: CurrentlyReading, WantToRead & Read
* SearchBooksBar 
* SearchBooksResults / imports: Book
* CurrentlyReading / imports: Book
* WantToRead / imports: Book
* Read / imports: Book
* Book / imports: BookShelfChanger
* BookShelfChanger

## 2. Create Components

Let's create the components and imports based on the component formula:

```
import React from 'react'
import BookShelfChanger from './BookShelfChanger'

class Book extends React.Component {
	render() {
		return (
		)
	}
}

export default Book
```

Once these are done, lets move the contents for `App.js` to each of the components and use JSX to link components in the code. 

```
import React from 'react'
// import * as BooksAPI from './BooksAPI'
import './App.css'
import Search from './Search'
import ListBooks from './ListBooks'

class BooksApp extends React.Component {
  state = {
    /**
     * TODO: Instead of using this state variable to keep track of which page
     * we're on, use the URL in the browser's address bar. This will ensure that
     * users can use the browser's back and forward buttons to navigate between
     * pages, as well as provide a good URL they can bookmark and share.
     */
    showSearchPage: false
  }

  render() {
    return (
      <div className="app">
        {this.state.showSearchPage ? (
          <Search/>

        ) : (
          <ListBooks/>
        )}
      </div>
    )
  }
}
export default BooksApp
```

## 3. Installing Router

COPY Text.

