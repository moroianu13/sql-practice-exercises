## Description

In this exercise, we will focus on creating tables with relationships and using more data types.

## Tasks

You can choose to execute the following tasks using the terminal or using DBeaver (or a combination).

In any case, all operations (except connecting to a database) must be done using SQL statements.

### Task 1

Create a new database named `map`.

In that database, create a table named `country` with the following fields:

- **id**: an Integer that should be created by default using a sequence and it should be declared as a primary key.
- **name**: a String representing the name of the country.
- **population**: an Integer representing the population of the country.
- **last_status_change**: a Date representing the last time the country changed its status (independence, unification,...).

Then, add 5 countries without specifying the `id` field.

Finally, select all fields in the table `country`.

> The field `id` should have been filled automatically with incremental values starting from `1`.

### Task 2

Now, create a table named `city` with the following fields:

- **id**: an Integer that should be created by default using a sequence and it should be declared as a primary key.
- **name**: a String representing the name of the city.
- **area**: a Decimal number representing the surface area of the municipality.
- **is_capital**: a Boolean indicating if the city is the capital of its country.
- **country_id**: an Integer with the id of the country in the `country` table. This should be a foreign key. If the country is deleted, this field should be set to `NULL`.

Once you execute the SQL statement to create the table, add 7 cities without defining the `id` field.

> You will need to manually check which `id` belongs to each country to fill the `country_id` field.

Finally, select all fields in the table `city`.

### Task 3

Now, combine both tables showing all fields from both of them and using the primary and foreign keys to produce a list of cities and their countries.

### Task 4

Now, execute the file [data.sql](data.sql) to load some sample data.

Produce a list of all German cities in the database.

> Do not write the country id `1` in the SQL.

### Task 5

Show the country of the city with the smallest area in the database.

### Task 6

Show the country of the capital with the smallest area in the database.

### Task 7

Show the capitals of the 3 countries with the highest population.

### Task 8

Finally, delete Germany from the `country` table and then list all the cities with all the fields.

**Briefly explain what happened.**

### Task 9

Now, add a new column named `code` to the `country` table. This column will hold the [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements) country code.

Even though the primary key will still be the column `id`, the `code` should have distinct values in all the rows. The database should not allow two rows with the same `code`.

Then, execute the contents of the file `country.sql` and show the name and code of each country in the table.

Then, execute the contents of the file `country_test.sql`.

### Task 10

Next, create a table named `language` that will have the following columns:

- **code**: A string with an [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code.
- **name**: A string with the official name of the language.

The primary key will be the `code` column.

Then, execute the contents of the file `language.sql` and show the name and code of each language in the table.

Then, execute the contents of the file `language_test.sql`.

### Task 11

Now, create a table named `locale`. In computer science, a locale is a set of parameters that defines a user's language and other regional preferences, such as number and date/time formatting.

Each locale is identified using a combination of the language code and the country code (ex: en_US, en_GB, es_ES, ca_ES,...).

Therefore, this table should have the following fields:

- **name**. A string briefly describing the locale (ex: "American English").
- **language_code**. A string with an [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code.
- **country_code**. A string with an [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements) country code.

Both ISO codes are always two characters long.

Create this table so that no two rows can have the same combination `language_code + country_code`.

Then, execute the contents of the file `locale.sql` and show all columns and rows in the table.

Then, execute the contents of the file `locale_test.sql`.

### Task 12

Finally, show a list with the name of each locale as `Locale`, the name of its country as `Country` and the name of its language as `Language`.

Sort the list alphabetically by language name.
