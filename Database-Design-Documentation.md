## 1. Introduction

This document outlines the database design for the BookFinder web application as described in the Software Requirements Specification (SRS). The database is structured to support functionalities such as book search, reviews, user authentication, and recommendations.

---

## 2. Database Overview

The database is implemented using PostgreSQL and consists of multiple tables that store information about users, books, authors, publishers, reviews, and user preferences. The relationships between these entities ensure data consistency and integrity.

---

## 3. ERD

The entity relationship diagram can be found in the [database folder](https://github.com/JAMESIEPOO/Book_Finder/blob/main/database/Book_Finder_v1.pdf)

---

## 4. Database Schema

### 4.1. Tables and Attributes

#### User Table: Stores user account information.

- userID (bigint, PK, Unique)

- username (name, NOT NULL)

- email (varchar(254), NOT NULL)

- password (varchar(20), NOT NULL)

- preferenceID (bigint, FK references Preferences(preferenceID), NOT NULL)

#### Author Table: Stores information about book authors.

- authorID (bigint, PK, Unique)

- name (name, NOT NULL)

- biography (text)

#### Book Table: Stores book details.

- bookID (bigint, PK, Unique)

- title (varchar(100), NOT NULL)

- authorID (bigint, FK references Author(authorID), NOT NULL)

- genre (varchar(20), NOT NULL)

- summery (text)

- rating (double precision, NOT NULL)

- publisherID (bigint, FK references Publisher(publisherID), NOT NULL)

- date published (date, NOT NULL)

#### Publisher Table: Stores publisher details.

- publisherID (bigint, PK, Unique)

- publisher name (varchar(50), NOT NULL)

- publisher info (text)

#### Review Table: Stores user-submitted reviews.

- reviewID (bigint, PK, Unique)

- bookID (bigint, FK references Book(bookID), NOT NULL)

- userID (bigint, FK references User(userID), NOT NULL)

- rating (double precision, NOT NULL)

- reviewText (text)

- timestamp (timestamp with time zone, NOT NULL)

#### Favorites Table: Stores user-favorited books.

- userID (bigint, FK references User(userID))

- bookID (bigint, FK references Book(bookID))

#### Preferences Table: Stores user reading preferences.

- preferenceID (bigint, PK, Unique)

- genre (varchar(20), NOT NULL)

- author (varchar(20), NOT NULL)

- rating (double precision, DEFAULT 0)

### 4.2. Relationships

- One-to-Many: A user can write multiple reviews, but each review is associated with one user.

- One-to-Many: An author can have multiple books, but each book has only one author.

- One-to-Many: A publisher can have multiple books, but each book is published by one publisher.

- Many-to-Many: Users can favorite multiple books, and a book can be favorited by multiple users (handled via the Favorites table).

---

## 5. Security Measures

- User Authentication: Secure login with hashed passwords.

- Data Encryption: Sensitive data (e.g., passwords) will be stored securely.

- Role-Based Access Control (RBAC): Different access levels for users and admins.

- Regular Backups: To ensure data safety.

---

## 6. Performance Optimization

- Indexes: Implemented on userID, bookID, and authorID for fast retrieval.

- Database Caching: Frequently accessed data will be cached.

- Partitioning: Large tables may be partitioned to improve query performance.

---

## 7. Conclusion

This database design supports all required functionalities of the Book Finder platform, including book searches, reviews, ratings, and user authentication.



 