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