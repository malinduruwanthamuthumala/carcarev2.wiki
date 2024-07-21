Local Deployment of the react application using Nginx and jenkins


To include creating an Nginx web server locally using Docker and deploying your React application via Jenkins, follow these steps:

### Prerequisites
- Ensure Docker is installed and running on your local machine.
- Ensure Jenkins is configured and has access to Docker (Jenkins user needs to be added to the Docker group).

### Steps

#### 1. Create Dockerfile for Nginx
First, create a `Dockerfile` for Nginx to serve your React application. This Dockerfile will be used to build a Docker image with Nginx configured to serve your React app.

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

Save this file in your project directory.

#### 2. Build the React Application in Jenkins

1. **Jenkins Pipeline Configuration**: Edit your `Jenkinsfile` to include the steps to build the React application, create the Docker image, and run the container.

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
                git branch: 'main', url: 'https://your-repo-url.git'
            }
        }
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }
        stage('Build') {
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
                    // Stop any running container
                    sh 'docker stop my-react-container || true && docker rm my-react-container || true'

                    // Run the new container
                    sh 'docker run -d --name my-react-container -p 80:80 ' + DOCKER_IMAGE
                }
            }
        }
    }
    post {
        always {
            // Clean up workspace
            cleanWs()
        }
    }
}
```

### Explanation:

- **Checkout**: Checks out the code from the repository.
- **Install Dependencies**: Installs the necessary npm dependencies.
- **Build**: Builds the React application.
- **Build Docker Image**: Builds the Docker image using the `Dockerfile`.
- **Run Docker Container**: Stops any existing container with the same name and runs a new container from the built image.

### 3. Jenkins Configuration

1. **Install Docker Pipeline Plugin**:
   - Ensure you have the Docker Pipeline plugin installed in Jenkins. Go to **Manage Jenkins** → **Manage Plugins** → **Available** and search for **Docker Pipeline**.

2. **Docker Permission**:
   - Make sure Jenkins has permission to run Docker commands. You might need to add the Jenkins user to the Docker group:
     ```sh
     sudo usermod -aG docker jenkins
     ```
   - Restart the Jenkins service after this change:
     ```sh
     sudo systemctl restart jenkins
     ```

### 4. Trigger the Jenkins Job

1. **Run the Jenkins Job**:
   - Trigger the Jenkins job manually or configure it to run on a schedule or on push to your repository.

2. **Verify Deployment**:
   - After the job completes, navigate to `http://localhost` to verify that your React application is being served by the Nginx server running in the Docker container.

### Summary
- **Dockerfile**: Configures Nginx to serve your React application.
- **Jenkinsfile**: Builds the React application, creates a Docker image, and runs an Nginx container to serve the application.
- **Jenkins Configuration**: Ensures Jenkins can execute Docker commands and the necessary plugins are installed.

By following these steps, you can automate the process of building and deploying your React application using Jenkins and Docker, ensuring a consistent and efficient workflow.