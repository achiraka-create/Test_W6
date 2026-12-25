# W6 Quiz – Reading Log

**Student ID:** 67111823

## A1. Validation and trim()

The minimum title length for my student ID is 3 characters, and the maximum number of pages is 500.

For the title validation boundary:
- Invalid input: `AB` has only 2 characters, so it is rejected.
- Valid input: `  ABC  ` is accepted because `trim()` removes the spaces at the beginning and end, leaving 3 characters.

The `trim()` method is important because spaces around a title should not count toward the minimum title length. It also ensures that the saved title does not contain unnecessary leading or trailing spaces.

Title validation is implemented in `validators.dart:6-17`.

For page validation, `int.tryParse()` checks whether the input is a whole number. The value must be between 1 and 500. This is implemented in `validators.dart:21-33`.

## A2. setState() after marking a book as finished

After returning from the Detail screen, Home checks whether the result is `true`. If it is, Home changes `book.finished` to `true` inside `setState()`.

This is implemented in `home_screen.dart:52-55`.

If `setState()` were removed, the book's `finished` value would change, but Flutter would not be notified to rebuild the widget. Therefore, the crossed-out title, status icon, and reading counter might not update immediately.

## A3. Navigation between Home and Add

Home opens Add using `await Navigator.push<Book>()` and waits for a result. This is implemented in `home_screen.dart:25-30`.

When the user saves a valid book, Add returns the new Book object using `Navigator.pop(context, book)`. This is implemented in `add_screen.dart:32-38`.

If the user presses Back instead of saving, the navigation result is `null`. Home handles this using `if (newBook != null)` at `home_screen.dart:34-38`. Therefore, no book is added when the user cancels.

Home also checks `mounted` after the asynchronous navigation at `home_screen.dart:32`. This prevents calling `setState()` if the Home widget has already been removed.

## A4. Data ownership and controller disposal

The book list is stored in Home using `final List<Book> _books = [];` at `home_screen.dart:16-18`.

Home passes the selected Book object to Detail through `DetailScreen(book: book)` at `home_screen.dart:43-47`.

Detail receives the object through its required `book` constructor parameter at `detail_screen.dart:7-12`. When the user presses the "อ่านจบแล้ว" button, Detail returns `true` using `Navigator.pop(context, true)` at `detail_screen.dart:46-48`.

The book list belongs to Home because Home is responsible for maintaining the application's list and updating its state. Add only creates and returns a Book object; it does not directly modify the list.

The two TextEditingController objects in Add are disposed in `add_screen.dart:20-25` to release their resources when the screen is removed.

## AI and Sources

- ChatGPT was used to help understand the assignment requirements and plan the implementation.
- ChatGPT assisted with writing and reviewing validation, form handling, navigation, state updates, and controller disposal.
- ChatGPT helped troubleshoot Flutter and Android Emulator build and environment issues.
