This page will focus on giving directions on how to run the project locally on your computers
## Backend
How to run the backend end for the first time:

Prereq: pip3 and virtualenv 
* 1) git clone [repo url]
* 2) cd studY/
 
Create a .venv folder using virtualenv
*  3)  virtualenv .venv
* 4)  source .venv/bin/activate 

Download requirements and start project
*  5)  cd backend/
*  6)  pip3 install -r requirements.txt
* 7)  python manage.py runserver 

To deactivate( from anywhere ) the virtualenv:
       + deactivate 
## Frontend
* go to the github repo and clone the project
* cd to the folder where you saved the project
* cd frontend/
* run `npm install` 
* run `npm start`
