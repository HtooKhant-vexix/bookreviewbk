# Book Review Application

This project is a server-side application for a book review system. It allows users to browse books, search by various criteria, and for registered users to manage book reviews.

## API Documentation

### General Routes
These endpoints are accessible to all users.

#### 1. Get All Books
- **Endpoint:** `GET /`
- **Description:** Retrieves the list of all books available in the shop.
- **Response:** JSON object containing all books.

#### 2. Get Book by ISBN
- **Endpoint:** `GET /isbn/:isbn`
- **Description:** Retrieves details of a specific book based on its ISBN.
- **Parameters:**
    - `isbn` (URL Parameter): The ISBN of the book.

#### 3. Get Books by Author
- **Endpoint:** `GET /author/:author`
- **Description:** Retrieves all books written by a specific author.
- **Parameters:**
    - `author` (URL Parameter): The name of the author.

#### 4. Get Books by Title
- **Endpoint:** `GET /title/:title`
- **Description:** Retrieves all books matching a specific title.
- **Parameters:**
    - `title` (URL Parameter): The title of the book.

#### 5. Get Book Review
- **Endpoint:** `GET /review/:isbn`
- **Description:** Retrieves the reviews for a specific book.
- **Parameters:**
    - `isbn` (URL Parameter): The ISBN of the book.

#### 6. Register New User
- **Endpoint:** `POST /register`
- **Description:** Registers a new user.
- **Body:**
    ```json
    {
        "username": "your_username",
        "password": "your_password"
    }
    ```

### Authenticated Routes
These endpoints require the user to be logged in. All authenticated routes are prefixed with `/customer`.

#### 1. Login
- **Endpoint:** `POST /customer/login`
- **Description:** Logs in a registered user.
- **Body:**
    ```json
    {
        "username": "your_username",
        "password": "your_password"
    }
    ```

#### 2. Add/Modify Book Review
- **Endpoint:** `PUT /customer/auth/review/:isbn`
- **Description:** Adds or updates a review for a specific book.
- **Parameters:**
    - `isbn` (URL Parameter): The ISBN of the book.
- **Query Parameters:**
    - `review` (Query String): The content of the review.
    - Example: `?review=Great book!`

#### 3. Delete Book Review
- **Endpoint:** `DELETE /customer/auth/review/:isbn`
- **Description:** Deletes a review added by the logged-in user for a specific book.
- **Parameters:**
    - `isbn` (URL Parameter): The ISBN of the book.