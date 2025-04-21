## 0. Changelog

| Date      | Description                                                                 |
|-----------|-----------------------------------------------------------------------------|
| 3/3/2025  | Updated for most recent database changes. Formatting updated as well.       |
| 4/21/2025 | Updated for v4.5 of the database.                                           |

## 1. Introduction

This document outlines the database design for the BookFinder web application as described in the Software Requirements Specification (SRS). BookFinder is a web-based platform that allows users to search for books, view and submit reviews, and manage favorite titles. To support these features, the database has been carefully designed to manage data relationships between users, books, authors, publishers, genres, and reviews. The document will explain the overall structure, individual components, security, and performance considerations of the database.

---

## 2. Database Overview

The BookFinder database is built on PostgreSQL, a powerful and open-source relational database management system. The schema is designed to ensure data integrity, consistency, and scalability, accommodating both current application needs and future expansion. It includes multiple related tables such as Users, Books, Authors, Genres, Publishers, Reviews, and Favorites. By normalizing data and using foreign keys to define relationships, the design avoids redundancy and promotes referential integrity across all records.

---

## 3. ERD

An Entity-Relationship Diagram (ERD) is provided to visually represent the structure of the database and the relationships between entities. It serves as a reference for developers and database administrators to understand how data flows and interacts within the system. The entity relationship diagram can be found in the [database folder](https://github.com/JAMESIEPOO/Book_Finder/blob/main/database/Book_Finder_v1.pdf)

---

## 4. Database Schema

### 4.1. Tables and Attributes

The database schema provides detailed specifications of each table, including columns, data types, and constraints. It also highlights primary and foreign key relationships, which help enforce the logical associations between different data records.

#### Author:

The Author table stores information about book authors, including their name and a short biography. Each author has a unique ID, and this ID is referenced by books and users who mark a preferred author.

    authorID (bigint, PRIMARY KEY, auto-incremented via sq_author_id sequence)
    authorname (name, NOT NULL)
    biography (text)

#### Book:

The Book table contains records for each book available on the platform. It includes metadata like title, summary, rating, publishing date, and references to related tables such as Author, Publisher, and Genre. This structure enables robust search and recommendation features.

    bookID (bigint, PRIMARY KEY, auto-incremented via sq_book_id sequence)
    title (character varying(100), NOT NULL)
    authorID (bigint, FOREIGN KEY referencing Author.authorID)
    summery (text)
    rating (bigint, NOT NULL)
    publisherID (bigint, FOREIGN KEY referencing Publisher.publisherID, NOT NULL)
    date published (date, NOT NULL)
    genreID (bigint, FOREIGN KEY referencing Genre.genreID)

#### Favorites:

The Favorites table records user-book relationships, allowing users to bookmark or save books they are interested in. This table forms a many-to-many relationship between users and books.

    userID (bigint, FOREIGN KEY referencing User.userID)
    bookID (bigint, FOREIGN KEY referencing Book.bookID)

#### Genre:

The Genre table categorizes books by genre, such as fiction, non-fiction, fantasy, etc. Each genre has a unique ID and name, enabling filtering and personalization based on user preferences.

    genreID (bigint, PRIMARY KEY, auto-incremented via sq_genre_id sequence)
    genreName (character varying(20), NOT NULL)

#### Publisher:

The Publisher table contains data about publishing companies. This includes the publisher's name and additional descriptive information. Books are linked to their publishers through this table.

    publisherID (bigint, PRIMARY KEY, auto-incremented via sq_publisher_id sequence)
    publisherName (character varying(50), NOT NULL)
    publisherInfo (text)

#### Review:

Reviews are an essential part of the BookFinder platform. This table stores user-submitted reviews for books, along with a numerical rating and optional text commentary. Timestamps indicate when reviews were posted.

    reviewID (bigint, PRIMARY KEY, auto-incremented via sq_review_id sequence)
    bookID (bigint, FOREIGN KEY referencing Book.bookID, NOT NULL)
    userID (bigint, FOREIGN KEY referencing User.userID, NOT NULL)
    rating (bigint, NOT NULL)
    reviewText (text)
    timestamp (timestamp with time zone, DEFAULT now(), NOT NULL)

#### User:

The User table manages user account information including login credentials, email, and optional preferences like favorite genre or author. It is central to personalizing the BookFinder experience.

    userID (bigint, PRIMARY KEY, auto-incremented via sq_user_id sequence)
    username (name, NOT NULL)
    email (character varying(254), NOT NULL)
    password (character varying(128), NOT NULL)
    rating (double precision)
    authorID (bigint, FOREIGN KEY referencing Author.authorID)
    genreID (bigint, FOREIGN KEY referencing Genre.genreID)

### 4.2. Relationships

Defining the relationships between tables is critical for enabling complex queries and maintaining data integrity. The schema uses foreign keys to establish links between records in related tables. The following table summarizes the primary relationships:

| Parent Table | Child Table | Relationship Type | Foreign Key         |
|--------------|-------------|-------------------|---------------------|
| Author       | Book        | One-to-Many       | authorID in Book    |
| Author       | User        | One-to-Many       | authorID in User    |
| Book         | Review      | One-to-Many       | bookID in Review    |
| Book         | Favorites   | Many-to-Many      | bookID in Favorites |
| Genre        | Book        | One-to-Many       | genreID in Book     |
| Publisher    | Book        | One-to-Many       | publisherID in Book |
| User         | Review      | One-to-Many       | userID in Review    |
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

This document serves as a comprehensive reference for the BookFinder database. The schema is designed with flexibility, security, and scalability in mind. It supports all critical features of the platform, from user interaction and book management to reviews and personalized recommendations. As the application evolves, the database can be extended and refined to accommodate new features and increased user demand.
