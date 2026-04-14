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

This table does not follow atomicity, the genres cells contain commas and you would fix it by giving each grenre in each checkout its own row.

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**

A one to many relationship and a many to many relationship have a difference in which in a many to many relationship between two tables, there are instances in one table that can be referenced by many instances in the other table, versus a one to many relationship where it only one instance can be referenced by any instances, for example a table for information about a student, teacher, and a school. Many students can be referenced by many teachers but only one school can be referenced by one student; the school they attend.

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**

Referential integrity is consistency and reliability in the relationships between tables. Postgres enforces this by rejecting any insert into a table with a foreign id that doesnt exist in the referenced table

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**

An association table needs a `UNIQUE (col1, col2)` constraint on its two foreign key columns to prevent duplicates meaning no two rows can share the same two id pairs and its important to not have these columns individually unique because they are together due to their many to many relationship.
