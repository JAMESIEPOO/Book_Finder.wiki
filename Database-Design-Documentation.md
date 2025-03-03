## 0. Changelog

| Date      | Description                                                           |
|-----------|-----------------------------------------------------------------------|
| 3/3/2025  | Updated for most recent database changes. Formatting updated as well. |

## 1. Introduction

This document outlines the database design for the BookFinder web application as described in the Software Requirements Specification (SRS). The database is structured to support functionalities such as book search, reviews, user authentication, and recommendations.

---

## 2. Database Overview

The database is implemented using PostgreSQL and consists of multiple tables that store information about users, books, authors, publishers, genres, reviews, and user preferences. The relationships between these entities ensure data consistency and integrity.

---

## 3. ERD

The entity relationship diagram can be found in the [database folder](https://github.com/JAMESIEPOO/Book_Finder/blob/main/database/Book_Finder_v1.pdf)

---

## 4. Database Schema

### 4.1. Tables and Attributes

#### Author:

    authorID (bigint, PRIMARY KEY, auto-incremented)
    authorname (name, NOT NULL)
    biography (text)

#### Book:

    bookID (bigint, PRIMARY KEY, auto-incremented)
    title (character varying(100), NOT NULL)
    authorID (bigint, FOREIGN KEY referencing Author.authorID)
    summery (text)
    rating (double precision, NOT NULL)
    publisherID (bigint, FOREIGN KEY referencing Publisher.publisherID, NOT NULL)
    date published (date, NOT NULL)
    genreID (bigint, FOREIGN KEY referencing Genre.genreID)

#### Favorites:

    userID (bigint, FOREIGN KEY referencing User.userID)
    bookID (bigint, FOREIGN KEY referencing Book.bookID)

#### Genre:

    genreID (bigint, PRIMARY KEY, auto-incremented)
    genreName (character varying(20), NOT NULL)

#### Publisher:

    publisherID (bigint, PRIMARY KEY, auto-incremented)
    publisherName (character varying(50), NOT NULL)
    publisherInfo (text)

#### Review:

    reviewID (bigint, PRIMARY KEY, auto-incremented)
    bookID (bigint, FOREIGN KEY referencing Book.bookID, NOT NULL)
    userID (bigint, FOREIGN KEY referencing User.userID, NOT NULL)
    rating (double precision, NOT NULL)
    reviewText (text)
    timestamp (timestamp with time zone, DEFAULT now(), NOT NULL)

#### User:

    userID (bigint, PRIMARY KEY, auto-incremented, UNIQUE)
    username (name, NOT NULL)
    email (character varying(254), NOT NULL)
    password (character varying(20), NOT NULL)
    genre (character varying(20))
    rating (double precision)
    authorID (bigint, FOREIGN KEY referencing Author.authorID)

### 4.2. Relationships

| Parent Table | Child Table | Relationship Type | Foreign Key         |
|--------------|-------------|-------------------|---------------------|
| Author       | Book        | One-to-Many       | authorID in Book    |
| Author       | User        | One-to-Many       | authorID in User    |
| Book         | Review      | One-to-Many       | bookID in Review    |
| Genre        | Book        | One-to-Many       | genreID in Book     |
| Publisher    | Book        | One-to-Many       | publisherID in Book |
| User         | Review      | One-to-Many       | userID in Review    |
| Book         | Favorites   | Many-to-Many      | bookID in Favorites |
| User         | Favorites   | Many-to-Many      | userID in Favorites |

---

## 5. Security Measures

- User Authentication: Secure login with hashed passwords.

- Data Encryption: Sensitive data (e.g., passwords) will be stored securely.

- Role-Based Access Control (RBAC): Different access levels for users and admins.

- Regular Backups: To ensure data safety.

---

## 6. Performance Optimization

- Indexes: Implemented on userID, bookID, authorID, and genreID for fast retrieval.

- Database Caching: Frequently accessed data will be cached.

- Partitioning: Large tables may be partitioned to improve query performance.

---

## 7. Conclusion

This database design supports all required functionalities of the Book Finder platform, including book searches, reviews, ratings, and user authentication.



 