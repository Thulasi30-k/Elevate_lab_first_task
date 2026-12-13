# CI/CD Pipeline with Jenkins, Docker & AWS EC2
A simple CI/CD project where every `git push` automatically builds a Docker image, pushes it to Docker Hub, and deploys a Node.js app using Jenkins on AWS EC2.
## 📌 What This Project Does
1. You push code to GitHub
2. GitHub webhook triggers Jenkins
3. Jenkins pulls the project and runs `npm install`
4. Jenkins builds the Docker image
5. Jenkins pushes the image to Docker Hub
6. Jenkins deploys the app as a running container
**No manual steps — fully automated.**
## 🧰 Tools Used
| Tool | Purpose |
| Jenkins | Runs the CI/CD pipeline |
| Docker | Builds & runs the Node.js app |
| Docker Hub | Stores the built image |
| AWS EC2 (Amazon Linux) | Hosts Jenkins + Docker |
| GitHub | Stores code + triggers pipeline |
| Node.js | The web app runtime |
