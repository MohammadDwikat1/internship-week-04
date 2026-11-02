# Week 4 Self-check

### 1. Hashing the same password twice gives two different texts. Why, and how can `verify` still say `True`?

Every time a password is hashed, a new random salt is generated. The salt is saved as part of the hash. When `verify` checks a password, it uses the stored salt to calculate and compare the hash, so it can confirm that the password is correct.

### 2. What is inside your token, and why can the server trust it without asking the database?

The token contains the user's ID in the `sub` field and an expiration time in the `exp` field. It is signed using the `SECRET_KEY`. The server checks the signature to make sure the token has not been changed and was signed with the correct secret.

### 3. Why do a wrong email and a wrong password return the same message?

Using the same error message prevents attackers from discovering whether an email is registered or not. This helps protect users' account information.

### 4. Bob asks for Ann's task. Why `404` and not `403`?

Returning `404` hides the existence of the task from another user. A `403` response would reveal that the task exists but belongs to someone else.

### 5. Why must the test fixture delete users last?

Tasks and projects are connected to users through foreign keys. PostgreSQL does not allow deleting a user while related tasks or projects still reference that user. Therefore, those records must be deleted first.