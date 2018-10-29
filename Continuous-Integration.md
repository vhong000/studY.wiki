We use a self-hosted CI/CD server that runs Jenkins, where we've setup a multibranch pipeline with the following hooks:
- push events to feature branches 
- PRs: test + build against master
- post-merge checks + deployment

##### pipeline stats: [http://52.207.169.97:8080/blue/organizations/jenkins/studY/activity](http://52.207.169.97:8080/blue/organizations/jenkins/studY/activity)

----
##### deployment setup
- Nginx
- uWSGI

##### host: [http://52.207.169.97:8000](http://52.207.169.97:8000)
