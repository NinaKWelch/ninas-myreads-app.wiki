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

ReactDOM.render((
  <BrowserRouter>
    <App />
  </BrowserRouter>
), document.getElementById('root'))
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

Next, Wrap a `Route` JSX with `path` property around each page in `App.js`. In this case want the path to be exact. 

```
<Route exact path='/search'>...</Route>

<Route exact path='/'>...</Route>
```

Once you have added routing you can remove `showSearchPage: false` from `state` object and the related code within the pages: `{this.state.showSearchPage ? () : ()}`

Next, lets add the links to each page.

On search page, replace `<a className="close-search" onClick={() => this.setState({ showSearchPage: false })}>Close</a>` with `<Link className="close-search" to="/">Close</Link>`

On home page, replace `<a onClick={() => this.setState({ showSearchPage: true })}>Add a book</a>` with `<Link to="/search">Add a book</Link>`

At this point, everything is showing on the same page, but if you click on the + icon or search arrow you should see a change in the URL.

## 3. Adding Components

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

Once this is done, we have to import the two components back to `App.js`, render them with JSX code and tidy up the `Route` tags.

```
import React from 'react'
// import * as BooksAPI from './BooksAPI'
import './App.css'
import { Route } from 'react-router-dom'
import SearchBooks from './SearchBooks'
import ListBooks from './ListBooks'


class BooksApp extends React.Component {
  state = {
  }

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

## 4. Search

The search terms are limited to those found in `SEARCH_TERMS.md`. However, the BooksAPI.search method DOES search by title or author.



To see the books, we need to import the `BooksAPI` component into `SearchBooks`.

```
import * as BooksAPI from './BooksAPI';
```

The `search` function in the `BooksAPI` has a `query` variable we can use to perform the search. We also need to access the array of available books and display an array of books that correspond to the search results.

Let's add a `state` prop to `SearchBooks` component with these values:

```
class SearchBooks extends React.Component {
    state = {
	query: '',
        books: [],
        foundBooks: []
    }
    ...
}
```

The `query` is the current search term so we can define it as `const {query} = this.state` and place it inside the `render` function.

Next, lets get the list of books from the `BooksAPI` 

```
// Get all the books before loading the components
componentDidMount() {
    booksAPI.getAll().then((books) => {
        this.setState({books})
    })
}
```

**** 

Old
## 2. Create ListBooks Component

Create a new file called `ListBooks.js` and place it within the `src` folder.

Open `app.js` and copy `<div className="list-books">` and everything inside of it and paste it in the `ListBooks.js` file. Once you've done this, remove this content form `App.js`.

```
return (
      ...
               <div className="search-books-results">
                    <ol className="books-grid"></ol>
                </div>
            </div>
        ) : (
            <ListBooks/>
        )}
    </div>
)
```

In `ListBooks.js` file, add the required React component code and place the code you copied earlier inside of it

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

Now that he component has been created, you need to import it to `App.js` where it is used.

```
import React from 'react'
// import * as BooksAPI from './BooksAPI'
import './App.css'
import ListBooks from './ListBooks'
```

## 3. Create SearchBooks Component

Create a new file called `SearchBooks.js` and place it within the `src` folder and add the basic component code.

```
import React from 'react'

class SearchBooks extends React.Component {
  render() {
    return (
    )
  }
}

export default SearchBooks
```

Open `app.js` and copy `<div className="search-books">` and everything inside of it and paste it inside the component in `SearchBooks.js` file. 

Once you've done this, remove the same content form `App.js` and replace it with `<SearchBooks/>`.

```
<div className="app">
    {this.state.showSearchPage ? (
        <SearchBooks/>     
    ) : (
```

Then import the component to `App.js`.

```
import SearchBooks from './SearchBooks';
```

## 4. Create Page URL

The app has two pages; main and search. Each page should have an unique URL. We can create the URLs with `Route` component.

Open command line terminal and install React Router with `npm install react-router-dom`. 

Once it has been installed, import and render the BrowserRouter into `index.js`.

```
...
import './index.css'
import {BrowserRouter} from 'react-router-dom'

ReactDOM.render(<BrowserRouter><App /><BrowserRouter/>, document.getElementById('root'))
```

Next, import `Route` component to `App,js`.

```
...
import {Route, Link} from 'react-router-dom'
```

At this point, we can remove `{this.state.showSearchPage ? ( ... )}` snippet from the code and replace it with the `Route` component. You're code should look like this:

```
class BooksApp extends React.Component {

  render() {
    return (
      <div className="app">
        <Route exact path="/search" render={() => (
          <SearchBooks/>
        )}/>

        <Route exact path="/" render={() => (
          <ListBooks/>
        )}/>
      </div>
    )
  }
}

export default BooksApp
```

Finally, let's add the links. 

First, import `Link` component to `ListBooks.js` and `SearchBooks.js`

```
import {Link} from 'react-router-dom'
```

Next, open `ListBooks.js` and remove `<a onClick={() => this.setState({ showSearchPage: true })}>Add a book</a>` and replace it with:

```
<Link to="search">Add A Book</Link>
```

Then, open `SearchBooks.js` and remove `<a className="close-search" onClick={() => this.setState({ showSearchPage: false })}>Close</a>` and replace it with:

```
<Link className="close-search" to="/">Close</Link>
```

Now, when you open the app, you can see the search page has it's own URL.

## 5. Create Book Component

Again, create a new file named `Book.js` and add it to `src` folder. 

Include the basic component code

```
import React from 'react'

class Book extends React.Component {

  	render() {
	    return (
	    	
		}
	}
}

export default Book
``

Next, open `ListBooks.js` and copy one of the booklist items between `<li></li>' tags and pasts it inside the return statement.

The div with `book-cover` class has a style, which we can separate and make it's own object.

```
render() {
    const style = {
    };
    ...
}

In order to make the `Book` component reusable, we'll have to change the background image form individual image to something that we fetch form the database.



Going back to the `ListBooks.js`, we can now import the `Book` component and clear all the redundant code.





## 6. Search input

Now that we have the URLs woking, we can clear the contents of the `state` object in `App.js` and give it some properties.

```
  state = {
    books: [],
    query: '',
    showingBooks: []
  }

```

***

## Links

* [What's New in Create React App](https://reactjs.org/blog/2017/05/18/whats-new-in-create-react-app.html)
* [Create Apps with No Configuration](https://reactjs.org/blog/2016/07/22/create-apps-with-no-configuration.html)
* [Rendering Elements](https://reactjs.org/docs/rendering-elements.html)
* [DOM Elements](https://reactjs.org/docs/dom-elements.html#all-supported-html-attributes)
* [A Simple React Router v4 Tutorial](https://medium.com/@pshrmn/a-simple-react-router-v4-tutorial-7f23ff27adf)