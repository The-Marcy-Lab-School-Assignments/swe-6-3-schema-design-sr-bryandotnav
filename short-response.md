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

This table does not follow atomicity, the genres cells contain comma separated values rather than atomic data and you would fix it by giving each genre in each checkout its own row. It also violates the rule that non key columns must depend on the entire primary key, and that non key columns must depend only on the primary key and not other non key columns. These rules are violated because the patron details `patron_name`, `patron_email` and book details `book_title` and `author_name` depend on `patron_id` and `book_id` respectively which creates partial redundancy across checkout records. To fix this you would need to decompose the schema into distinct tables: `Patrons`,`Books`,`Genres`, a `Book_Genres` junction table for the many-to-many relationship between books and genres, and a `Checkouts` table.

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**

The difference between a one-to-many relationship and a many-to-many relationship is that a one-to-many relationship occurs when a single record in one table maps to multiple records in another just like how one `School` has many `Students`, while each student attends only one school. Compare that to a many-to-many relationship which allows multiple records on both sides to relate to each other, `Students` can take many `Classes` and each class can contain many students. In a relational database, a one-to-many relationship is represented by placing a single foreign key on the many side table. A many-to-many relationship cannot be linked directly and requires an association table containing two foreign keys that map the primary keys of both tables.

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**

Referential integrity is consistency and reliability in the relationships between tables meaning that a foreign key value must always point to a valid, existing primary key in the referenced parent table. Postgres enforces this constraint by throwing an error whenever an operation attempts to insert an invalid foreign key or delete a referenced parent record. This means that parent tables must be created first before child tables can reference them through foreign keys. When dropping tables, child tables containing foreign keys must be dropped first so that parent tables can be removed without violating existing dependencies.

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**

An association table needs a `UNIQUE (col1, col2)` constraint on it's two foreign key columns to prevent duplicates meaning no two rows can share the same two id pairs and its important to not have these columns individually unique because they are together due to their many to many relationship.
