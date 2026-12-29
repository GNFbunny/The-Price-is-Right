# 📚 The Price is Right

> A Retrieval-Augmented Generation (RAG) based course application designed to make learning and accessing course-related information easier through AI-powered interactions.

🔗 Live Demo: https://rag-course-app.onrender.com/?utm_source=chatgpt.com

🔗 GitHub Repository: The Price is Right

## 🚀 Overview

> The RAG Course App is a project built around the concept of Retrieval-Augmented Generation (RAG).

RAG combines information retrieval with Large Language Models (LLMs) to generate responses using relevant external knowledge rather than relying entirely on the model's pre-trained knowledge. The goal of this project is to explore how AI-powered applications can make course-related information more accessible and interactive.

## ✨ Features
* **RAG-Based Application:** Built around the Retrieval-Augmented Generation concept.
* **Interactive Interface:** A modern frontend built with React and TypeScript.
* **Responsive Design:** Designed to provide a consistent user experience across devices.
* **Modern UI:** Styled using Tailwind CSS.
* **Production Build:** Optimized frontend build using Vite.
* **Docker Support:** Includes a Dockerfile for containerized deployment.
* **Nginx Configuration:** Includes Nginx configuration for serving the application.

## 🛠️ Tech Stack
* Technology	Purpose
* React	Frontend library
* TypeScript	Type safety
* Vite	Development and build tooling
* Tailwind CSS	Styling
* Lucide React	Icons
* Docker	Containerization
* Nginx	Web server

## 📂 Project Structure
```text
Rag-Course-app/
│
├── public/              # Static assets
├── src/                 # Application source code
│
├── Dockerfile           # Docker configuration
├── nginx.conf           # Nginx configuration
├── index.html           # HTML entry point
├── package.json         # Dependencies and scripts
├── tsconfig.json        # TypeScript configuration
├── vite.config.ts       # Vite configuration
└── README.md            # Project documentation
```
## ⚙️ Getting Started

Follow these steps to run the project locally.

Prerequisites

Make sure you have installed:

Node.js
npm (comes with Node.js)
Git
1. Clone the Repository
```bash
git clone https://github.com/GNFbunny/Rag-Course-app.git
```
2. Navigate to the Project Directory
```bash
cd Rag-Course-app
```
3. Install Dependencies
```bash
npm install
```
4. Start the Development Server
```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5173
```
## 📦 Available Scripts
```Command	Description
npm run dev	Starts the development server
npm run build	Builds the application for production
npm run preview	Previews the production build
npm run lint	Runs ESLint checks
```
## 🐳 Docker

The repository includes a Dockerfile for containerizing the application.

To build the Docker image:

```bash
docker build -t rag-course-app .
```

To run the container:

```bash
docker run -p 8080:80 rag-course-app
```

The application should then be accessible at:

```text
http://localhost:8080
```
## 🌐 Live Deployment

You can access the deployed application here:

🚀 RAG Course App – https://rag-course-app.onrender.com/?utm_source=chatgpt.com

## 🎯 Learning Objectives

This project explores:

* Understanding Retrieval-Augmented Generation (RAG).
* Building modern AI-oriented web applications.
* Working with React and TypeScript.
* Integrating modern frontend development tools.
* Containerizing applications with Docker.
* Preparing applications for deployment.
## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

Fork this repository.
Create a new branch.
Make your changes.
Submit a pull request.
## 📄 License

This project is available for learning and educational purposes. Add an appropriate open-source license if you intend to permit reuse and redistribution.

### **⭐ If you find this project interesting, consider giving the repository a star!**
