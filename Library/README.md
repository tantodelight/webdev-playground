# Library

A browser-based library app for tracking books you own. Built with vanilla JavaScript, HTML, and CSS as part of The Odin Project curriculum, it explores DOM manipulation, application state, and form validation.

**View live:** https://tantodelight.github.io/webdev-playground/Library/

## Preview

[![Library app screenshot](assets/screenshot/library-preview.png)](assets/screenshot/library-preview.png)

## Features

- Add books with a title, author, page count, and read status
- Validate required book details and show field-specific error messages
- Change a book's read status
- Remove books from the library
- Display books in a responsive table-like layout

## Built With

- HTML5
- CSS3
- Vanilla JavaScript

## Learning Goals

This project explores several front-end concepts:

- Creating and managing book objects
- Keeping application data in a library collection
- Updating the DOM to reflect changes in application data
- Handling user actions with event listeners and event delegation
- Validating form fields and displaying custom error messages
- Connecting separate UI pieces, such as forms, dialogs, and the book list

## Project Structure

```text
Library/
├── index.html        # Page structure and book forms
├── script.js         # Book data, event handling, validation, and rendering
├── style.css         # Layout, components, responsive styles, and font faces
└── assets/
    └── fonts/        # Self-hosted font files
```

## Getting Started

The project has no package installation or build step. It uses modern browser features, so serve it from `localhost` rather than opening the HTML file directly.

1. Open the project folder in a terminal.
2. Start a local server:

   ```bash
   python3 -m http.server 8000
   ```

3. Visit [http://localhost:8000](http://localhost:8000) in your browser.

You can also use the Live Server extension in VS Code.

## How It Works

The `Library` class keeps the current books in a private array. The `Book` constructor creates each book's data object. When a book is added, removed, or has its read status changed, the app updates the collection and calls `displayBooks()` to rebuild the visible list.

The add-book form validates title, author, and page count. Each field is validated independently while being edited; submission checks all invalid fields and displays their messages. Event delegation on the book list handles its dynamically created read-status and remove buttons.

## Data Storage

Books are held in memory while the page is open. They are not currently saved to browser storage or a server, so reloading the page clears the list.

## Possible Improvements

- Refactor the application into modules that separate book data, library state, form validation, event handling, and rendering
- Replace the cell-by-cell DOM creation in `displayBooks()` with reusable rendering helpers or an HTML `<template>`
- Save books between visits with `localStorage`
- Edit a book's title, author, or page count
- Search or sort the library
- Add automated tests
- Refine keyboard and screen-reader accessibility

## Acknowledgments

Built as part of [The Odin Project](https://www.theodinproject.com/) curriculum.
