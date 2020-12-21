0. Create auxiliary user with new password. 
1. Login to db container with bash: `docker-compose exec db /bin/bash/`
2. Login to Postgres command line: `psql -U postgres` (note: `postgres` is the Postgres user name here)
3. Login to arcsi DB: `\c arcsi` (note: `arcsi` is the name of the database)
4. List all users: `select * from users;` 
5. Find your newly created user (step 0) and copy password hash. 
6. Update password for your actual user: `update users set password = 'copied_password_hash' where id = X;` (note: X is your actual user's ID)