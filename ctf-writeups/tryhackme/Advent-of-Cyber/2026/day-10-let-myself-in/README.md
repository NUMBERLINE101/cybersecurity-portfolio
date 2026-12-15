# Advent of Cyber 2026 – Day 10: Let Myself In

## Overview

This exercise demonstrates SQL injection against the Bank of Wareville admin portal and shows how unsafe handling of user input can allow authentication bypass.

## Investigation

The login page includes a live SQL Query Preview that displays how submitted values are incorporated into the query.

The screenshot shows an SQL injection payload entered in the username field:

```sql
' OR 1=1 --
```

The payload alters the logic of the vulnerable login query. The `OR 1=1` condition is always true, while the SQL comment marker causes the remaining portion of the query to be ignored in the demonstrated context.

The dashboard screenshot confirms that authentication was bypassed and access to the Bank of Wareville Admin Dashboard was granted. The captured flag has been redacted from the public portfolio evidence.

## Why the application was vulnerable

The vulnerable implementation builds a SQL query by concatenating user-supplied values into the query string:

```python
query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"
cursor.execute(query)
```

Because the input becomes part of the SQL statement itself, crafted input can change the query's intended meaning.

## Recommended mitigation: parameterised queries

The exercise contrasts the vulnerable approach with a parameterised query:

```python
query = "SELECT * FROM users WHERE username = %s AND password = %s"
cursor.execute(query, (username, password))
```

With parameterised queries, the database treats supplied values as data rather than executable SQL syntax. This prevents user input from changing the structure of the query.

## Evidence

### 1. Login page and SQL query preview

![Login page showing SQL query preview](screenshots/01-sql-injection-login.png)

### 2. Successful authentication bypass

The flag value in this screenshot has been obscured for public sharing.

![Admin dashboard with flag redacted](screenshots/02-authentication-bypass-dashboard.png)

### 3. Vulnerable query compared with parameterised query

![Vulnerable and secure query examples](screenshots/03-vulnerable-vs-secure-query.png)

## Key takeaways

- Never concatenate untrusted input directly into SQL statements.
- Use parameterised queries or prepared statements.
- Validate and handle input appropriately, but do not rely on input filtering as the primary SQL injection defence.
- Apply least privilege to database accounts and avoid exposing unnecessary database error details.
- Test authentication and authorisation controls to ensure that login logic cannot be bypassed.

