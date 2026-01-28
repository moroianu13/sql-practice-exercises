# PostgreSQL Views

## Description

When a database has many tables it can sometimes become a bit complex to define queries.

In this exercise, you will use views to define temporary "tables" that will make your future queries a little easier to define and read.

## Data

The data for this exercises is provided in the file [movies.sql](movies.sql).

Execute it using the command line and explore its structure and contents. You can do it using the command line in psql or expanding the tree in DBeaver.

Now that you know SQL, though, the easiest and fastest way for you to understand better the structure and data is probably to simply open the [movies.sql](movies.sql) file and read its SQL statements.

The database contains information about movies and their casting, sound tracks, posters, trailers,...

## Tasks

You can choose to use the command line or DBeaver to execute the SQL statements required to fulfill the following tasks.

> If you use the command line, remember that you can use the `tab` key to auto-complete commands and database objects (table names, field names,...) and the `up` and `down` arrows to navigate through the history of statements executed during the session.
>
> In this exercise this may become very useful.

### Task 1

Create a view named `long_movies` that returns all movies of more than 2:30h (150 minutes) sorted by length of the movie. The longest movies should appear first.

Then, execute the following statement:

### Task 2

Now create a view named `short_trailers` that returns the trailers having a length of 2 minutes or lower.

Then, execute the following statement:

### Task 3

Using the views `long_movies` and `short_trailers` you created in the previous tasks, create a simple SQL statement that shows the long movies having short trailers.

### Task 4

**Compare this SQL with the one from the previous task and answer the following questions:**

- Which SQL is more readable? and which more specific?

### Task 5

Take the SQL you defined in **Task 3** and save it as a view named `long_movies_with_short_trailers`.

Execute the following statement.

Now, create a new view named `top_rated_long_movies` that uses the view `long_movies` to return the list of long movies with a rating grater than 4.

Execute the following statement.

Then, replace the view `long_movies` with a new one that returns all movies lasting 2 hours or more.

Execute the following statement, again.

Finally, execute again the following statement.

- What has changed? why?

## Task 6

Now, remove the view `top_rated_long_movies` and create a **materialized** view with the same name and the same query.

Execute the following statement.

Now, redefine again the `long_movies` view as it initially was (returning all movies longer than 150 minutes).

Execute the following statement.

Now, execute the following statement.

**Answer the following questions:**

- What happened now? why?

Finally, write a statement that processes again the query defined in the `top_rated_long_movies` view.

Execute the following statement.
