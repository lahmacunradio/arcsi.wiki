If you need to change the DB schema, Flask-Migrate/Alembic will help you through the process. These are the steps: 

1. Change the schema in code (e.g., `/model/show.py`), start the app's container and log in (through executing a bash). 

1. In `/app` execute `flask db migrate -m "<commit_msg>"`. As a result, a new file will be generated `/app/migrations/versions` corresponding to the changes in step 1. Note: don't forget to check the new file into the repository. 

1. In `/app` execute `flask db upgrade` to apply the changes in the DB (or, alternatively, restart the app to let `entrypoint.sh` take care of it). Done! 