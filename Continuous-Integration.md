We use a self-hosted CI/CD solution (Jenkins) with a multibranch pipeline that has the following hooks:
- push events to feature branches 
- PRs: test + build against master
- post-merge checks + deployment/release

##### pipeline stats: [http://52.207.169.97:8080/blue/organizations/jenkins/studY/activity](http://52.207.169.97:8080/blue/organizations/jenkins/studY/activity)

----
##### deployment setup
- Nginx
- uWSGI

##### host: [https://studyy-app.herokuapp.com/](https://studyy-app.herokuapp.com/)
