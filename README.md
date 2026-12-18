# Employee Management System: React Frontend and Jenkins CI/CD

React frontend for the Employee Management System, served by **Nginx** in a Docker container and built and published by a **Jenkins** pipeline.

Backend API repository: [mostcherishd/EmployeeApp](https://github.com/mostcherishd/EmployeeApp)

## Features

- List, add, update and delete employees through the Spring Boot REST API (`src/services/EmployeeService.js`).
- Styled with Tailwind CSS.
- Architecture diagram: `Weather app visualization.drawio.png`.

## Jenkins pipeline

`Jenkinsfile` (declarative):

1. **build**: `npm install` and `npm run build`, using the Jenkins-managed Node tool.
2. **build image**: builds the Docker image, logs in to Docker Hub with Jenkins-stored credentials and pushes it, tagged with the Jenkins `BUILD_ID`.
3. **deploy**: placeholder stage for a future deployment step.

## Docker image

The `Dockerfile` copies the production React build (`build/`) into `nginx:latest` with a custom `nginx.conf` (worker settings plus access and error logging) and serves it on port 80.

## Running locally

```bash
npm install
npm run build
docker build -t employee-managment-frontend .
docker run -p 3000:80 employee-managment-frontend
```

Then open http://localhost:3000. To run it together with the API and MySQL, use the `docker-compose.yml` in the backend repository.

For development without Docker:

```bash
npm start
```

## Tools

React, Tailwind CSS, Node.js, npm, Nginx, Docker, Jenkins, Docker Hub
