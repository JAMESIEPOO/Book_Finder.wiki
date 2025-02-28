## 1. Introduction

The BookFinder platform is designed to provide a robust and scalable foundation for book searching, reviews, and author details.

---

## 2. System Architecture

### 2.1 High-Level Design

The backend consists of multiple layers:

- API Layer: Handles incoming HTTP requests and responses.

- Service Layer: Contains business logic for processing book searches, user authentication, and review submissions.

- Database Layer: Stores user accounts, book details, author information, and reviews.

### 2.2 Technology Stack

- Backend Framework: Flask for a simple and flexible framework.

- Database: PostgreSQL for relational data storage.

---

## 3. API Endpoints

### 3.1 Backend_Search

| Method | Endpoint | Description                                             |
|--------|----------|---------------------------------------------------------|
| Get    | /search  | Searches for books by title, genre or publication date. |

### 3.2 Backend_Book_Details

| Method | Endpoint             | Description                              |
|--------|----------------------|------------------------------------------|
| GET    | /api/book/<isbn>     | Retrieves books in the user's wishlist.  |
| POST   | /api/wishlist        | Adds a book to the user's wishlist.      |
| DELETE | /api/wishlist/<isbn> | Removes a book from the user's wishlist. |

---

## 4. Conclusion

This backend architecture ensures a scalable and efficient foundation for the BookFinder platform.