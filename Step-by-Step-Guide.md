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

Once you've done this, remove this content form `App.js` and replace it with `<SearchBooks/>` and import it.

```
import SearchBooks from './SearchBooks';
```

## 4. Rendering the page URL


The app has two pages; main and search. Each page should have an unique URL. We can create the URLs with `Route` component.

Open command line terminal and install React Router with `npm install react-router-dom`. 

Once it has been installed, import and render the BrowserRouter into `index.js`.

```
...
import './index.css'
import {BrowserRouter} from 'react-router-dom'

ReactDOM.render(<BrowserRouter><App /><BrowserRouter/>, document.getElementById('root'))
```

Next, import the components `Route` and `Link` to `App,js`.

```
...
import ListBooks from './ListBooks';
import {Route, Link} from 'react-router-dom'
```

Now you are ready to wrap the page contents inside the `Route` component.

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

Once this is done, the `state` object and `{this.state.showSearchPage ? ( ... )}` can be removed

***

## Links

* [What's New in Create React App](https://reactjs.org/blog/2017/05/18/whats-new-in-create-react-app.html)
* [Create Apps with No Configuration](https://reactjs.org/blog/2016/07/22/create-apps-with-no-configuration.html)
* [Rendering Elements](https://reactjs.org/docs/rendering-elements.html)
* [DOM Elements](https://reactjs.org/docs/dom-elements.html#all-supported-html-attributes)
* []()