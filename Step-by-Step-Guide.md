## 1. Set up React

Open command line terminal and go to the project root directory. 
* Run `npm install` to install all project dependencies
* Run `npm start` to start the development server

## 2. Create BookList Component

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

The `Route component will replace the `state` object, so we can remove it and this part of the code: 

```
{this.state.showSearchPage ? ( ... )}
```

Now you are ready to wrap the page contents inside the `Route` component. You're code should look like this:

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

Now we have to add the links. 

Import `Link` component to `ListBooks.js` and `SearchBooks.js`

```
import {Link} from 'react-router-dom'
```

Next, open `ListBooks.js` and remove `<a onClick={() => this.setState({ showSearchPage: true })}>Add a book</a>` and replace it with:

```
<Link to="search">Add A Book</Link>
```

Then, open `SearchBooks.js` and remove `<a className="close-search" onClick={() => this.setState({ showSearchPage: false })}>Close</a>` and replace it with:

```
<Link classname="close-search" to="/">Close</Link>
```


***

## Links

* [What's New in Create React App](https://reactjs.org/blog/2017/05/18/whats-new-in-create-react-app.html)
* [Create Apps with No Configuration](https://reactjs.org/blog/2016/07/22/create-apps-with-no-configuration.html)
* [Rendering Elements](https://reactjs.org/docs/rendering-elements.html)
* [DOM Elements](https://reactjs.org/docs/dom-elements.html#all-supported-html-attributes)
* []()