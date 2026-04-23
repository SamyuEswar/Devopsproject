# 🚀 Simple HTML Website with CI/CD using Jenkins

## 📌 Project Description

This project demonstrates how to automatically deploy a simple HTML website using a CI/CD pipeline with Jenkins.
Whenever changes are pushed to GitHub, Jenkins automatically builds and deploys the website to an AWS EC2 server.

---

## 🎯 Objectives

* Automate website deployment
* Reduce manual effort
* Implement CI/CD using Jenkins
* Integrate GitHub with Jenkins using Webhook

---

## 🛠️ Technologies Used

* HTML, CSS
* GitHub
* Jenkins
* AWS EC2
* Apache Web Server
* Git

---

## ⚙️ Workflow (How it works)

1. Developer pushes code to GitHub
2. GitHub webhook triggers Jenkins
3. Jenkins pulls latest code
4. Jenkins executes build commands
5. Website is deployed to EC2 server

---

## 🔧 Jenkins Configuration

### Job Type:

Freestyle Project

### Source Code Management:

* Git repository URL

### Build Trigger:

* GitHub hook trigger for GITScm polling

### Build Step:

```bash
sudo rm -rf /var/www/html/*
sudo cp -r * /var/www/html/
```

---

## 🌐 Deployment

* Server: AWS EC2
* Web Server: Apache
* Deployment Path:

```
/var/www/html
```

---

## 🔄 CI/CD Process

* Trigger: GitHub push event
* Tool: Jenkins
* Deployment: Automatic

---

## 📸 Output

* Website successfully hosted on EC2
* Changes reflect automatically after each push

---

## ✅ Advantages

* Fully automated deployment
* Saves time and effort
* Reduces human errors
* Real-time updates

---

## 📚 Learning Outcome

* Learned CI/CD pipeline using Jenkins
* Understood webhook integration
* Gained hands-on experience with AWS deployment

---

## ⭐ Conclusion

This project successfully demonstrates CI/CD automation using Jenkins, enabling fast and reliable deployment of web applications.

---
