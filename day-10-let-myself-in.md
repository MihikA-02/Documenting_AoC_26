# Day 10: Let Myself In

**Cybersecurity concepts learned:** SQL injection, Authentication bypass, Parameterised queries

> **Sources:** *Room content* comes from a public walkthrough. *Extra context* is added study material.

## 1. Lab Overview
**Room content.** A bank admin login with a live preview of the SQL query, showing how crafted input bypasses authentication, followed by the fix.

## 2. Learning Objectives
Read a login query, understand injection and apply parameterised queries.

## 3. Concepts and Technical Definitions
**SQL.** Language for querying relational databases. `SELECT` reads rows and `WHERE` filters them.

**SQL injection.** Untrusted input is joined into a query and changes its structure.

**Authentication bypass.** Gaining access without valid credentials.

**Parameterised query.** The query structure is sent separately from values, so values are not read as SQL.

## 4. Tools and Technologies
**Browser lab with query preview.** **Extra context:** sqlmap automates injection testing; the room's exercise is manual.

## 5. Commands and Syntax
```sql
SELECT * FROM users WHERE username = 'admin' AND password = '' OR 1=1 -- ';
```
The typed `'` closes the string, `OR 1=1` is always true and `--` comments out the rest. Because `AND` is evaluated before `OR`, the true condition matches rows regardless of the password. Comment syntax varies between databases. Use only in authorised labs.

**Extra context**, safe Python:
```python
cur.execute("SELECT id, password_hash FROM users WHERE username = ?", (name,))
```
`?` is a placeholder (SQLite style). The password is then checked against the stored hash in code.

## 6. Practical Methodology
1. Type normal input and watch the query.
2. Add the test input and see the logic change.
3. Confirm the bypass.
4. Compare vulnerable and fixed code.

## 7. Important Technical Points
**Extra context.** Also use a low-privilege database account, hashed passwords and generic error messages. Input filtering helps but is not the main fix.

## 8. Findings and Observations
**Room content.** String concatenation allowed login without a password.

## 9. Important Keywords
- **Payload:** input crafted to test or exploit.
- **Sanitisation:** cleaning input.
- **Prepared statement:** precompiled query with parameters.

## 10. Further Learning
Union-based and blind injection, ORMs and web application firewalls.
