# Overview

This is a simple tasks-management web app using Flask as the backend API serving mainly JSON data to a react.js frontend. Styling is with tailwind CSS.

# Setup

1. use the build command from the task_manager directory: 

cd API && npm ci && npm run build && cd .. && pip install -r requirements.txt


2. create a .env file or set environment variables:

a config.env file must be created for the service to function correctly. The variables that should be included are:

SECRET_KEY (string)
DB_NAME (string)
SESSION_PERMANENT (bool)
PERMANENT_SESSION_LIFETIME (int)

- SECRET_KEY 

Required for session signing

Should be set using the command:

python -c "import secrets; print(secrets.token_hex(32))

Paste this value in to the config.env file.

- DB_NAME 

Can be anything you require

- SESSION_PERMANENT

Should be set to True if persistent sessions are needed

- SESSION_PERMANENT_LIFETIME

If SESSION_PERMANENT is set to True, must be an integer; else can be ommitted.

Integers specify the number of days the session is valid for; default is 1. 

3. run the included tests:

run pytest in the console & allow tests to run. If all tests run correctly, set up has been successful

4. use the start command:

cd API && flask --app app db-init && gunicorn app:app

if working directory is API already then omit cd API.

Note: if using windows, use waitress as a server instead

A deployed version is currently available at https://task-manager-sdct.onrender.com/

# Instructions

- Register a new user with the register button; enter in a username, email and password. A message will display on a successful registration
- Login with the new user details, if successful the dashboard will be displayed
- Add a new task using the add new task box; tags are optional
- On adding a new task, it will be displayed on your dashboard. By default, they will be displayed by due date in ascending order - i.e. most urgent first
- Sort order can be changed using the dropdown menu on the left (top on small screens)
- Tasks can be searched with the search box on the right hand side of the screen (bottom, after the new task box on small screens)
- Tasks can be edited by clicking the edit button and deleted with the delete button, tasks will be re-sorted if there is any change to their content

