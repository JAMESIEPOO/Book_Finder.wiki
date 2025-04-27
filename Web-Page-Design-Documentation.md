## 0. Changelog

| Date      | Description              |
|-----------|--------------------------|
| 2/28/2025 | Added book details page. |

---

## 1. Introduction

This document outlines the design and structure for the web pages used by the BookFinder web application. The goal of BookFinder is to provide users with a streamlined platform to search, find, and save information about their favorite books. This document serves as a reference for developers to understand the layout, functionality, and interconnectivitiy of the different pages within the application. It ensures consistency and usability across the platform as features are added and updated.

---

## 2. Page Descriptions

### 2.1 Login Page

#### Key Elements:

- A login form with fields for email and password.

- A submit button for authentication.

- A link to the Sign-Up page for new users.

#### Dependencies:

- Stylesheet

#### Functional Requirements:

- The form submits user credentials via POST method.

### 2.2 Sign-Up Page

#### Key Elements:

- A registration form with fields for username, email, password, and confirm password.

- JavaScript validation to ensure password fields match.

- A submit button to register the user.

- A link to the Login page for existing users.

#### Dependencies:

- Stylesheet

- JavaScript validation function.

#### Functional Requirements:

- The form submits user credentials via POST method.

- JavaScript validation to check if passwords match.

### 2.3 Search Page

#### Key Elements:

- A search bar to input keywords.

- A dropdown to filter search results by title, genre, or publication date.

- A button to trigger the search function.

- A categorized book browsing section with clickable links to different book genres.

#### Dependencies:

- Stylesheet

#### Functional Requirements:

- Users can filter search results using the dropdown.

- The browse section provides quick access to different book categories.

### 2.4 Book Details page

#### Key Elements:

- Add to wishlist button.

- Title and book details listed with description.

#### Dependencies:

- Stylesheet

#### Functional Requirements:

- Users can add the selected book to their wishlist.

### 2.5 Base

#### Key Elements:

- A link to log in.

- A link to sign up.

- A link to the search page.

- A link to the home page.

#### Dependencies:

- Stylesheet

#### Functional Requirements:

- Basic landing page for guests. Provides links to all the basic functions of the website.

### 2.6 Index

#### Key Elements:

- A link to the home page.

- A link to the search page.

- A signout button.

#### Dependencies:

- Stylesheet

#### Functional Requirements:

- Basic home page for logged in users. Provides links to all the basic functions of the website.

### 2.7 User Favorites

### 2.8 User profile

### 2.9 User Review

---

## 3. Design Guidelines

- Responsive Design: Ensure all pages are mobile-friendly using CSS.

- Consistent Styling: Use ../static/css/style.css to maintain a uniform look across pages.

- Navigation: Provide clear navigation links between Login and Sign-Up pages.

- Accessibility: Use semantic HTML for better accessibility.