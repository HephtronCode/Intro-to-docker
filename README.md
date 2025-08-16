!# Introduction to Docker
This is a simple introduction to Docker, a powerful platform for automating the deployment, scaling, and management of applications using containerization.

## What is Docker?

Docker is an open-source platform that enables developers to automate the deployment of applications inside lightweight, portable containers. Containers package an application and its dependencies together, ensuring that it runs consistently across different environments.

## Key Concepts

- **Containers**: Lightweight, standalone, and executable packages that include everything needed to run a piece of software.
- **Images**: Read-only templates used to create containers. Images are built from a set of instructions defined in a Dockerfile.
- **Dockerfile**: A text file that contains the instructions for building a Docker image.
- **Docker Hub**: A cloud-based registry for sharing and managing Docker images.

## Getting Started

To get started with Docker, follow these steps:

1. Install Docker on your machine.
2. Create a Dockerfile for your application.
3. Build a Docker image from the Dockerfile.
4. Run a container from the image.

## Basic actions to perform with Docker

- Searching Ubuntu images from Docker Hub:
  ```bash
  docker search ubuntu
  ```
  ![image](./img/01.png)

- Pulling the latest Ubuntu image:
  ```bash
  docker pull ubuntu:latest
  ```
  ![image](./img/02.png)

- View docker images:
  ```bash
  docker images
  ```
  ![image](./img/03.png)

## Mini Task: Creating Docker Image

- Create a dockerfile and add the below script to the file

```dockerfile
# Use the official NGINX base image
FROM nginx:latest

# Set the working directory in the container
WORKDIR  /usr/share/nginx/html/

# Copy the local HTML file to the NGINX default public directory
COPY index.html /usr/share/nginx/html/

# Expose port 80 to allow external access
EXPOSE 80

# No need for CMD as NGINX image comes with a default CMD to start the server


- Create a simple HTML boiler plate

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome to My Website</title>
</head>
<body>
    <h1>Hello, World!</h1>
    <p>This is my first web page.</p>
</body>
</html>
```


![image](./img/04.png)

![image](./img/05.png)

- Build the image
 ```
 docker build -t my-nginx-image .
```

![image](./img/06.png)

- Run the docker image
```
docker run -d -p 8080:80 my-nginx-image
```
![image](./img/07.png)