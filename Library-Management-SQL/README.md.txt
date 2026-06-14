# Library Management System

## Project Description
This is a SQL-based Library Management System.  
It is used to manage books, members, and borrowing records in a library.

---

## Database Tables

### Books
Stores book details like title, author, and category.

### Members
Stores library member information such as name and phone number.

### Borrow
Stores borrowing details including which member borrowed which book and dates.

---

## SQL Operations Used
- CREATE TABLE
- INSERT INTO
- SELECT
- JOIN
- GROUP BY
- COUNT
- WHERE condition

## Queries Included

### View all data
```sql
SELECT * FROM books;
SELECT * FROM members;
SELECT * FROM borrow;

-- Join query
SELECT 
    m.name,
    b.title,
    br.borrow_date,
    br.return_date
FROM borrow br
JOIN members m ON br.member_id = m.member_id
JOIN books b ON br.book_id = b.book_id;

-- Books not returned
SELECT * 
FROM borrow
WHERE return_date IS NULL;

-- Total borrow count
SELECT COUNT(*) AS total_borrowed_books
FROM borrow;

-- Book wise borrow count
SELECT 
    b.title,
    COUNT(*) AS total_borrows
FROM borrow br
JOIN books b ON br.book_id = b.book_id
GROUP BY b.title;



