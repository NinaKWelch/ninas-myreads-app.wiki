The focus of this project is on writing functional React code, not on making the page beautiful. Feel free to spend some time working on your layout and CSS if you want to, but the goal for this project is correct functionality.

Ask mentors for help at react-support@udacity.com or post your question in [Knowledge](https://knowledge.udacity.com/) 

## 1. App Structure

When we know the app structure, we can decide what components we should create. MyReads has two pages:

1. Search Page
    - Search Books Bar
    - Search Books Results
        - Book
            - Book Shelf Changer
2. List Books Page
    - Book Shelf
        - Book
            - Book Shelf Changer


## 2. Components

Based on this, we can create components and a hierarchy for how they relate to each other.

* App / imports: SearchBooks & ListBooks
* SearchBooks / imports: SearchBooksBar & SearchBooksResults
* ListBooks / imports: BookShelf
* SearchBooksBar 
* SearchBooksResults / imports: Book
* BookShelf / imports: Book
* Book / imports: BookShelfChanger
* BookShelfChanger