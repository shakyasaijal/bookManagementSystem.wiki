## A. Run bash bash.sh from root directory.

#### OR if virtualenv is not installed, follow the following steps:

1. cd bms
2. create and activate virtual environment
3. install packages from requirements.txt
4. run command python helper/migrations.py

## B. Migrations
`Create db in MySQL and change the name of db in credentials.yaml as well`
1. python manage.py makemigrations
2. python manage.py migrate

## C. Email 

1. cd bms
2. nano credentials.yaml
3. Edit email and password with your own valid credential.