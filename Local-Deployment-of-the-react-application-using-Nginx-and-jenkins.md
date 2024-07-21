Alright, let's start from the beginning and go through the complete setup to build and deploy your React application using Docker and Jenkins. Here’s a step-by-step guide:

### 1. Ensure Docker and Jenkins are Running

You already have Jenkins running in a Docker container, as confirmed by your `docker ps` output. The Jenkins container is running and exposed on port 8081.

### 2. Verify Dockerfile in React Project

Ensure your `Dockerfile` for the React project is correct. It should be in the root directory of your project:

```dockerfile
# Use the official Nginx image from the Docker Hub
FROM nginx:latest

# Copy the built React app from the build context to the Nginx html directory
COPY build /usr/share/nginx/html

# Expose port 80 to the outside world
EXPOSE 80

# Start Nginx server
CMD ["nginx", "-g", "daemon off;"]
```

### 3. Share Docker Socket with Jenkins Container

To allow Jenkins to run Docker commands, you need to share the Docker socket from the host machine to the Jenkins container.

1. **Stop the Jenkins container**:
   ```sh
   docker stop jovial_hofstadter
   ```

2. **Remove the Jenkins container**:
   ```sh
   docker rm jovial_hofstadter
   ```

3. **Run Jenkins with Docker socket binding**:
   ```sh
   docker run --name jenkins -d \
     -v /var/run/docker.sock:/var/run/docker.sock \
     -v jenkins_home:/var/jenkins_home \
     -p 8081:8080 \
     -p 50000:50000 \
     jenkins/jenkins:lts
   ```

### 4. Access Jenkins and Install Necessary Plugins

1. **Access Jenkins**:
   Open your browser and navigate to `http://localhost:8081`.

2. **Install Docker Plugin**:
   - Go to **Manage Jenkins** → **Manage Plugins**.
   - Install the **Docker Pipeline** plugin.

### 5. Create Jenkins Pipeline Job

1. **Create a New Pipeline Job**:
   - Go to Jenkins Dashboard → New Item → Enter a name for the job → Select **Pipeline** → Click **OK**.

2. **Configure Pipeline Script**:
   - Under the **Pipeline** section, define your pipeline script. Here’s an example Jenkinsfile:

   ```groovy
   pipeline {
       agent any
       tools {
           nodejs 'NodeJS 14' // Ensure this matches your NodeJS setup
       }
       environment {
           DOCKER_IMAGE = 'my-react-app:latest'
       }
       stages {
           stage('Checkout') {
               steps {
                   git 'https://your-repo-url.git' // Replace with your repository URL
               }
           }
           stage('Install Dependencies') {
               steps {
                   sh 'npm install'
               }
           }
           stage('Build React App') {
               steps {
                   sh 'npm run build'
               }
           }
           stage('Build Docker Image') {
               steps {
                   script {
                       docker.build(DOCKER_IMAGE)
                   }
               }
           }
           stage('Run Docker Container') {
               steps {
                   script {
                       sh 'docker stop my-react-container || true && docker rm my-react-container || true'
                       sh 'docker run -d --name my-react-container -p 80:80 ' + DOCKER_IMAGE
                   }
               }
           }
       }
   }
   ```

### 6. Build and Deploy

1. **Save the Jenkins Job**:
   Click **Save** to apply the changes.

2. **Trigger the Build**:
   Click **Build Now** to start the build process.

### 7. Verify Deployment

1. **Check Docker Containers**:
   After the build completes, verify that your Docker container is running:
   ```sh
   docker ps
   ```

2. **Access the React Application**:
   Open your browser and navigate to `http://localhost` to see your deployed React application.

### Summary

- **Dockerfile**: Ensure it is in the root directory of your React project.
- **Jenkins Setup**: Start Jenkins container with Docker socket binding.
- **Pipeline Job**: Create a pipeline job in Jenkins to build and deploy your React application.
- **Build and Deploy**: Trigger the build and verify the deployment.

By following these steps, you should be able to build and deploy your React application using Docker and Jenkins.