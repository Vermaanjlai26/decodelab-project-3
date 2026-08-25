# Project 3: Database Integration — Book Inventory CRUD

Spring Boot + MySQL app that stores books and performs CRUD operations,
built for DecodeLabs Industrial Training Kit, Project 3.

## What this covers (mapped to the training slides)

| Slide Pillar | File | What it does |
|---|---|---|
| Pillar 1: The Blueprint (Schema) | `model/Book.java` | Defines table columns, primary key, NOT NULL / CHECK-style constraints |
| Pillar 2: The Bridge (ORM) | `repository/BookRepository.java` | Spring Data JPA connects Java objects to MySQL rows |
| Pillar 3: The Action (CRUD/REST) | `controller/BookController.java` | POST=Create, GET=Read, PUT=Update, DELETE=Delete |
| Pillar 4: The Shield (Security) | Everywhere via JPA | All queries are parameterized automatically — no raw string concatenation, so SQL injection (slide 13) isn't possible |

## Setup Steps

1. **Install MySQL** (if not already) and make sure it's running.
2. Open `src/main/resources/application.properties` and set your actual
   MySQL `username` and `password`. You do NOT need to create the database
   manually — `createDatabaseIfNotExist=true` handles it.
3. Open the project in IntelliJ / Eclipse / VS Code as a Maven project.
4. Run `Project3Application.java`. On first run, Hibernate will
   auto-create the `books` table for you (check console logs — you'll
   see `Hibernate: create table books...`).

## Testing the API

Use Postman, Thunder Client, or `curl`. Base URL: `http://localhost:8080/api/books`

**Create a book (POST)**
```
POST /api/books
Content-Type: application/json

{
  "title": "Atomic Habits",
  "author": "James Clear",
  "price": 399.0,
  "quantity": 10
}
```

**Get all books (GET)**
```
GET /api/books
```

**Get one book (GET)**
```
GET /api/books/1
```

**Update a book (PUT)**
```
PUT /api/books/1
Content-Type: application/json

{
  "title": "Atomic Habits (Updated Edition)",
  "author": "James Clear",
  "price": 449.0,
  "quantity": 8
}
```

**Delete a book (DELETE)**
```
DELETE /api/books/1
```

## Why this is "SQL-injection safe" (slide 13-14)

We never write `"SELECT * FROM books WHERE id = " + id`. Spring Data JPA
generates parameterized queries under the hood (like `WHERE id = ?`),
so user input is always treated as data, never as executable SQL —
exactly the fix shown on slide 14.

## Next steps / how to extend (per the Conclusion slide)

- Add a `findByAuthor` search endpoint (repository method is already there — just wire it into the controller)
- Add a second entity (e.g. `Category`) with a One-to-Many relationship to `Book` (slide 7)
- Add a `@Column(unique = true)` on a field like ISBN to enforce the UNIQUE constraint from slide 12
