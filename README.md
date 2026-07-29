# Library Management Backend

A simple RESTful backend for managing a library's book collection, built with **Node.js**, **Express**, **MongoDB Atlas**, and **Mongoose**.

## Features

- Add Book
- Update Book (including marking availability)
- Delete Book
- Search Book (by title, author, category, published year)
- Book Availability (filter/toggle via `available` field)

## Technologies

- Node.js
- Express
- MongoDB Atlas
- Mongoose

## Folder Structure

```
Part-2-MongoDB-CRUD
├── config
│   └── db.js              # MongoDB Atlas connection setup
├── models
│   └── Book.js             # Mongoose schema + validation
├── controllers
│   └── bookController.js   # CRUD & search logic
├── routes
│   └── bookRoutes.js       # Express route definitions
├── server.js                # App entry point
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## MongoDB Schema

```js
{
  title,          // String, required
  author,         // String, required
  category,       // String, required
  publishedYear,  // Number, required
  available       // Boolean, default: true
}
```

## Getting Started

### 1. Install dependencies

```bash
cd Part-2-MongoDB-CRUD
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and fill in your MongoDB Atlas connection string:

```bash
cp .env.example .env
```

```env
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/library?retryWrites=true&w=majority
PORT=5000
```

> Get your connection string from **MongoDB Atlas → Database → Connect → Drivers**.

### 3. Run the server

```bash
# development (auto-restart with nodemon)
npm run dev

# production
npm start
```

The API will be available at `http://localhost:5000`.

## API Reference

Base URL: `/books`

| Method | Endpoint      | Description                                  |
|--------|---------------|-----------------------------------------------|
| GET    | `/books`      | Get all books (supports search/filter query params) |
| GET    | `/books/:id`  | Get a single book by id                       |
| POST   | `/books`      | Add a new book                                |
| PATCH  | `/books/:id`  | Update a book (any field, incl. `available`)  |
| DELETE | `/books/:id`  | Delete a book                                 |

### Search & Filter (GET /books)

Query params are optional and combinable:

```
GET /books?title=harry
GET /books?author=rowling
GET /books?category=fiction
GET /books?available=true
GET /books?publishedYear=1997
```

### Example Requests

**Add Book**
```http
POST /books
Content-Type: application/json

{
  "title": "Harry Potter and the Philosopher's Stone",
  "author": "J.K. Rowling",
  "category": "Fiction",
  "publishedYear": 1997,
  "available": true
}
```

**Update Book (e.g. mark as unavailable)**
```http
PATCH /books/64f1c2e5b3a1a2b3c4d5e6f7
Content-Type: application/json

{
  "available": false
}
```

**Delete Book**
```http
DELETE /books/64f1c2e5b3a1a2b3c4d5e6f7
```

### Response Format

All responses follow this shape:

```json
{
  "success": true,
  "data": { ... }
}
```

Errors:

```json
{
  "success": false,
  "message": "Error description"
}
```

## Learning Goals

- MongoDB Atlas (cloud database setup & connection)
- Mongoose (schemas, models, queries)
- Validation (required fields, custom constraints)
- Controllers (separating route logic from route definitions)
