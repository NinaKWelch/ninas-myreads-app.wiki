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

## 3. Rendering the page URL

Open command line terminal and install React Router with `npm install react-router-dom`. Once it has been installed, import the components `Route` and `Link` to `App,js`.

```
...
import ListBooks from './ListBooks';
import {Route, Link} from 'react-router-dom'
```

The app has two pages: main and search and we'd like to display an unique URL for each page. We can do this by adding with `Route` component.

```
<Route exact path="/search" render={() => ( ... )}/>
<Route exact path="/" render={() => ( ... )}/>
```

The content of

***

## Links

* [What's New in Create React App](https://reactjs.org/blog/2017/05/18/whats-new-in-create-react-app.html)
* [Create Apps with No Configuration](https://reactjs.org/blog/2016/07/22/create-apps-with-no-configuration.html)
* [Rendering Elements](https://reactjs.org/docs/rendering-elements.html)
* [DOM Elements](https://reactjs.org/docs/dom-elements.html#all-supported-html-attributes)
* []()