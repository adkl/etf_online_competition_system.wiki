When someone from the team pushed a new migration to the repository, you have to run this command to apply the migration:

`python manage.py migrate`

Also, if you change the model, you will need to create a new migration, which can be done with:

`python manage.py makemigrations`