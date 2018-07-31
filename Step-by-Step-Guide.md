## 1. Set up React

Open command line terminal and go to the project root directory. 
* Run `npm install` to install all project dependencies
* Run `npm start` to start the development server

## 2. Create BookList Component

* Create a new `components` folder within the `scr` folder.
* Create a new file called `BookList.js` and place it within the `components` folder.

Open `app.js` and copy `<div className="list-books">` and everything inside of it and paste it in the `BookList.js` file. Once you've done this, remove this content form `App.js`.

```
return (
      ...
               <div className="search-books-results">
                    <ol className="books-grid"></ol>
                </div>
            </div>
        ) : (
            <BookList/>
        )}
    </div>
)
```

In `BookList.js` file, add the required React component code and place the code you copied earlier inside of it

```
import React form 'react'

class BookList extends React.component{
  render() {
    return (
      // place all the code here
    )
  }
} 
```

Now that he component has been created, you need to import it to `App.js` where it is used.

```
import React from 'react'
// import * as BooksAPI from './BooksAPI'
import './App.css'
import './components/BookList.js'
```



***

## Links

* [What's New in Create React App](https://reactjs.org/blog/2017/05/18/whats-new-in-create-react-app.html)
* [Create Apps with No Configuration](https://reactjs.org/blog/2016/07/22/create-apps-with-no-configuration.html)
* [Rendering Elements](https://reactjs.org/docs/rendering-elements.html)
* [DOM Elements](https://reactjs.org/docs/dom-elements.html#all-supported-html-attributes)
* []()