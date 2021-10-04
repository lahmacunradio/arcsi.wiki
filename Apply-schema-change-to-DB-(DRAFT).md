If you need to change the DB schema, Flask-Migrate/Alembic will help you through the process. These are the steps: 

1. Change the schema in code (e.g., `/model/show.py`)

1. Go to `/app` and execute `flask db migrate -m "<commit_msg>"`. As a result, a new file will be generated `/app/migrations/versions` corresponding to the changes in step 1. 