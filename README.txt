CI4 USERS MODULE (SQLite Version)

INSTALL STEPS:
1. Copy 'app' folder into your CodeIgniter 4 project
2. Copy .env into root of CI4 project
3. Create SQLite DB file:
   writable/database.db
4. Run migration or manually create table:

CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    avatar TEXT
);

ROUTES:
- /users
- /users/create
- POST /users/store

FEATURES:
- Image upload
- Validation
- Pagination (5 per page)
