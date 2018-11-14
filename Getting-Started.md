This page will focus on giving directions on how to run the project locally on your computers
## Backend
How to run the backend for the first time:

Prereq: pip3 and virtualenv 
* #git clone [repo url]
* #cd studY/
* #install python and pip3
* #python -V
* #pip3 -V

 Create a .venv folder using virtualenv
* #virtualenv .venv
* #source .venv/bin/activate 

Download requirements and start project
* #pip3 install --user -r requirements.txt
* #pip3 install --user  virtualenv
* #python ./manage.py migrate                                 ---
* #ls
* #python ./manage.py makemigrations
* #python ./manage.py migrate
* #python ./manage.py populatedb --dirpath events/data/
* #python ./manage.py topicsdb --dirpath events/data/topics/topics.json
* #python ./manage.py runserver 

To deactivate( from anywhere ) the virtualenv:
       + deactivate 
## Frontend
* go to the github repo and clone the project
* cd to the folder where you saved the project
* cd frontend/
* run `npm install` 
* run `npm start`
