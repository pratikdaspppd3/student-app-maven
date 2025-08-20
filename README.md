# Java Web Application Deployment via Jenkins CI/CD (Maven + Tomcat)

## 📌 Introduction
Deploying Java applications manually can be slow and error-prone. To simplify and automate the process, we use **Jenkins CI/CD pipelines** with **Maven** for build automation and **Tomcat** as the deployment server.  
This project demonstrates how to automatically build a Java web application (`.war` file) with Maven, and deploy it to a **remote Tomcat server** using Jenkins.

---

## 🎯 Project Goal
- Automate build and deployment of a Java web app using Jenkins pipeline.
- Generate a WAR file using **Maven**.
- Deploy automatically to a **remote Tomcat10 server**.
- Ensure continuous integration with GitHub.

---

## 🛠️ Infrastructure Setup
Provision **two servers** (AWS EC2 / VM):

1. **Jenkins Server**
   - Runs Jenkins & Maven build pipeline.
   - Tools: Jenkins, Git, Maven, OpenJDK.

2. **Application Server**
   - Runs **Apache Tomcat10** (deployment target).
   - Tools: Tomcat, OpenJDK.

![project screenshot](/images/servers.png)
---

## ⚙️ Software Installation

### On Jenkins Server
```bash
sudo apt update -y
sudo apt install -y openjdk-17-jdk maven git jenkins
```

### On Application (Tomcat) Server
```bash
sudo apt update -y
sudo apt install -y openjdk-17-jdk tomcat10
sudo systemctl enable tomcat10
sudo systemctl start tomcat10
```
![project screenshot](/images/cmd.png)

Tomcat should now be running at:
```
http://<App-Server-IP>:8080
```
![project screenshot](/images/tc-running.png)
---

## 🔑 Configure SSH Authentication
- Generate or use an existing SSH key pair.
- In Jenkins → **Manage Credentials** → Add:
  - Type: SSH Username with Private Key
  - Username: `ubuntu` (or your server user)
  - Private Key: paste private key content

This allows Jenkins to deploy to the remote Tomcat server.

![project screenshot](/images/credentials.png)
---

## 📂 Application Repository
- Create or fork a Java web application repository with a proper `pom.xml`.
- Example repository structure:
```
my-java-app/
 ├── src/
 ├── pom.xml
```

- `pom.xml` should be configured to generate a `.war` file.

---

## 🚀 Jenkins Pipeline Setup

1. Create a **new Jenkins Pipeline Job**: `Java-Tomcat-Deployment`  
2. In job config:
   - Select **Pipeline script from SCM**
   - SCM: Git (use your repository URL)
   - Branch: `main` (or your branch)
   - Script Path: `Jenkinsfile`

![project screenshot](/images/task.png)
![project screenshot](/images/config.png)
---

## 📝 Sample Jenkinsfile
Below is an example pipeline:

```groovy
pipeline {
    agent any

    environment {
        APP_SERVER = "ubuntu@<App-Server-IP>"
        APP_PATH = "/var/lib/tomcat10/webapps"
        CREDENTIALS_ID = "ssh-key-credential"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/your-repo/java-web-app.git'
            }
        }

        stage('Build with Maven') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                sshagent (credentials: [env.CREDENTIALS_ID]) {
                    sh '''
                        scp target/*.war ${APP_SERVER}:${APP_PATH}/ROOT.war
                        ssh ${APP_SERVER} 'sudo systemctl restart tomcat10'
                    '''
                }
            }
        }
    }

    post {
        success {
            echo '✅ Deployment Successful!'
        }
        failure {
            echo '❌ Deployment Failed!'
        }
    }
}
```
![project screenshot](/images/Build.png)
---

## 🔄 Trigger Deployment Automatically
- Configure **GitHub Webhook** to trigger Jenkins on every `git push`:
  - Go to GitHub Repo → Settings → Webhooks → Add webhook
  - Payload URL:  
    ```
    http://<Jenkins-IP>:8080/github-webhook/
    ```
![project screenshot](/images/webhook.png)
---

## ✅ Test Deployment
After pipeline success, access:
```
http://<App-Server-IP>:8080/
```
![project screenshot](/images/output.png)
---

## 📄 Summary
This project automates the build and deployment of a **Java web application** using **Maven + Jenkins + Tomcat**.  
Every code change pushed to GitHub automatically triggers Jenkins, which builds the app, generates a `.war` file, and deploys it to Tomcat.  
This ensures faster, more reliable deployments with minimal manual intervention.

---

## 🚀 Future Enhancements
- Add automated testing before deployment.
- Integrate SonarQube for code quality.
- Deploy to multiple environments (Dev/Stage/Prod).
- Add Slack/Email notifications for build status.
