Made a tiny web app – a Node.js server that shows the message ** Hey my app was deployed :) **.
Wrote a Dockerfile – packaged the app into a Docker image so it runs the same anywhere.
Created a Jenkins pipeline (Jenkinsfile) that runs automatically:
Code → pulls the project from GitHub
Build → runs npm install
Docker Build → builds the Docker image
Docker Push → uploads the image to Docker Hub
Deploy → runs the app as a container
The goal
Automation. Instead of manually building and deploying the app, Jenkins does everything in one click — from code to a running container.
