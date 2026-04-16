# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**

The table violates two normalization rules. First, the `genres` column is not atomic, it stores multiple values ("Science Fiction, Fantasy") in a single cell. Second, patron and book data repeats across rows whenever the same patron or book appears.

To fix this, I would create the following tables:

- **patrons** — stores `patron_id`, `name`, and `email`.
- **authors** — stores `author_id` and `name`.
- **genres** — stores `genre_id` and `name`.
- **books** — stores `book_id`, `title`, and a foreign key referencing `authors`.
- **book_genres** — an association table with foreign keys referencing `books` and `genres`, with a `UNIQUE(book_id, genre_id)` constraint. 
- **checkouts** — an association table with foreign keys referencing `books` and `patrons`, replacing repeated patron and book data with simple ID references.

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**

A one-to-many relationship is when one record links to multiple records in another table, but not the other way around. For example, a mother and her children, one mother can have many children, but each child has only one biological mother. In a relational database, this is represented by placing a **foreign key** on the "many" side, so each child record stores the mother's ID.

A many-to-many relationship is when multiple records in one table link to multiple records in another. For example, students and clubs — a student can join many clubs, and a club can have many members. This is represented in a relational database using an **association/bridge** table, such as `student_clubs`, which sits between the two tables and stores each student-club pairing.

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**

Referential integrity ensures that a foreign key in one table always points to a valid primary key in another table

PostgreSQL enforces this through **foreign key constraints**, rejecting any insert or update that references a non-existent value in the parent table.

This determines table creation and drop order. When **creating** tables, parent tables must come first since a child table cannot reference a table that doesn't exist yet. When **dropping** tables, the order reverses, child tables must be dropped first, since PostgreSQL will reject dropping a parent table that is still being referenced.

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**

An association table needs a `UNIQUE (col1, col2)` constraint to prevent duplicate pairs from being inserted. For example, a `playlist_songs` table with `UNIQUE(playlist_id, song_id)` ensures the same song cannot be added to the same playlist more than once.

Making each column individually `UNIQUE` would not solve this because it would restrict each value from appearing more than once in its column at all. Meaning a playlist could only ever contain one song, and a song could only ever belong to one playlist.
