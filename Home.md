Setup Jenkins

docker pull jenkins/jenkins:lts
docker run -d -p 8081:8080 -p 50000:50000 --name jenkins-master -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
