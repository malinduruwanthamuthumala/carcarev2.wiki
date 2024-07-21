Set Up Jenkins

`docker pull jenkins/jenkins:lts`
`docker run -d -p 8081:8080 -p 50000:50000 --name jenkins-master -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts`



Setup jenkins CLI through docker



### Dockerfile

Save the following content in a file named `Dockerfile`:

```Dockerfile
# Use an appropriate base image with Java installed
FROM openjdk:11-jre-slim

# Set the working directory inside the container
WORKDIR /app

# Copy the Jenkins CLI jar file into the container
COPY jenkins-cli.jar /app/jenkins-cli.jar

# Set the entrypoint to run the Jenkins CLI
ENTRYPOINT ["java", "-jar", "jenkins-cli.jar"]
```

### Build the Docker Image got the docker CLI

Run the following command in the directory containing your `Dockerfile`:

```bash
docker build -t jenkins-cli .
```

### Run a Jenkins CLI Command

Run the Docker container and connect it to your Jenkins server running on `localhost:8081`:

```bash
docker run -it --rm jenkins-cli -s http://host.docker.internal:8081/ who-am-i
```

This setup allows you to run the Jenkins CLI in a Docker container and connect to your Jenkins server running on `localhost:8081`. Adjust the commands as needed for your specific requirements.

