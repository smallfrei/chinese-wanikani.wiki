# Development Guide Home

## Getting started running the development server:
* Install python3 and python3-pip on your system using your package manager if you don't have it installed already
* Install postgresql on your system, and create a database called "wanikani", and grant yourself access to it
  * Once postgresql is installed, log in as user postgres to the database: `sudo -u postgres psql`
  * Run the following commands, substituting your own username for \<username\>:
    > CREATE USER \<username\>;

    > CREATE DATABASE wanikani;

    > GRANT ALL on DATABASE wanikani to \<username\>;
* Install python requirements like Django with `pip3 install -r requirements.txt`
* Open `wanikani/settings.py` and change the user parameter for postgres to your own username.
* Start the dev server with `python3 manage.py runserver`
* If it tells you to run migrations, stop the server and apply them (`python3 manage.py migrate`), then start it again.