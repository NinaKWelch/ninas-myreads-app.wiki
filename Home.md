Welcome to the Ninas MyReads App Wiki!

## App Functionality

In this application, the main page displays a list of "shelves" (i.e. categories), each of which contains a number of books. The three shelves are:

1. Currently Reading
2. Want to Read
3. Read

The completed app should look something like this:

***
![](https://d17h27t6h515a5.cloudfront.net/topher/2017/May/590c0f12_react-project1-a/react-project1-a.png)
***

Each book has a control that lets you select the shelf for that book. When you select a different shelf, the book moves there. Note that the default value for the control should always be the current shelf the book is in.

***
![](https://d17h27t6h515a5.cloudfront.net/topher/2017/May/590c0f26_react-project1-b/react-project1-b.png)
***

The main page also has a link to /search, a search page that allows you to find books to add to your library.

The search page has a text input that may be used to find books. As the value of the text input changes, the books that match that query are displayed on the page, along with a control that lets you add the book to your library. To keep the interface consistent, you may consider re-using some of the code you used to display the books on the main page.

***
![](https://d17h27t6h515a5.cloudfront.net/topher/2017/December/5a3c22b9_screen-shot-2017-12-21-at-1.06.59-pm/screen-shot-2017-12-21-at-1.06.59-pm.png)
***

When a book is on a bookshelf, it should have the same state on both the main application page and the search page.

***
![](https://d17h27t6h515a5.cloudfront.net/topher/2017/July/595d48a9_correct-use-of-state/correct-use-of-state.gif)
***

When you navigate back to the main page from the search page, you should instantly see all of the selections you made on the search page in your library.

## Submission Requirements

Your project will be evaluated according to the [Rubric](https://review.udacity.com/#!/rubrics/918/view).

Your submission should include all of the files necessary to install and launch your web application on a local web server. For files that include **JSX**, please refrain from using the .jsx extension (you can prefer .js). You can assume that your reviewer will have **npm** installed on their machine.

1. Squash all bugs
2. Check the rubric and make sure that your project meets all requirements



