Integrating GIT to Jenkins and BUILD ta React Project

To configure Jenkins for building a React application after integrating your branch, you need to follow these steps:

### 1. Install Required Plugins
Ensure you have the necessary plugins installed in Jenkins:
- **Git Plugin** (for fetching code from your repository)
- **NodeJS Plugin** (for managing Node.js versions)

### 2. Configure NodeJS in Jenkins
1. **Manage Jenkins** → **Global Tool Configuration**
2. Scroll down to **NodeJS** and click **Add NodeJS**.
3. Provide a name (e.g., `NodeJS 14`) and select the Node.js version you need for your React application.
4. Optionally, you can check **Install automatically** if you want Jenkins to install Node.js automatically.

### 3. Create a New Jenkins Job
1. **New Item** → Enter an item name (e.g., `Build React App`) → Select **Pipeline** or **Freestyle project** → Click **OK**.

### 4. Configure the Job
#### For a Freestyle Project:
1. **Source Code Management**:
   - Select **Git**.
   - Enter the repository URL and credentials if necessary.
   - Specify the branch to build (e.g., `main` or `develop`).

2. **Build Triggers**:
   - Set up build triggers as required (e.g., Poll SCM, GitHub hook trigger).

3. **Build Environment**:
   - Select **Provide Node & npm bin/ folder to PATH** and choose the NodeJS version configured earlier.

4. **Build Steps**:
   - Add **Execute shell** and enter the following commands:
     ```sh
     npm install
     npm run build
     ```

#### For a Pipeline Project:
1. **Pipeline**:
   - Select **Pipeline script** or **Pipeline script from SCM**.

2. If using **Pipeline script**, enter the following example pipeline script:
   ```groovy
   pipeline {
       agent any
       tools {
           nodejs 'NodeJS 14'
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
       }
   }
   ```

### 5. Save and Build
1. Save the job configuration.
2. Click **Build Now** to trigger a build manually.

### Additional Considerations
- **Environment Variables**: If your React app relies on environment variables, make sure to set them up in Jenkins.
  - In **Build Environment**, you can use the **Inject environment variables** option to provide these.
- **Artifact Archiving**: If you need to archive build artifacts (e.g., build output), configure **Post-build Actions** to archive the `build` directory.
- **Notifications**: Set up notifications (e.g., email, Slack) to get notified about build status.

By following these steps, you will have a Jenkins job configured to build your React application.