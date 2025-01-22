### **INTRODUCTION TO DOCKER**

Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure
so you can deliver software quickly. With Docker, you can manage your infrastructure in the same ways you manage your applications. 
By taking advantage of Docker's methodologies for shipping, testing, and deploying code, you can significantly reduce the delay between writing code and running it in production.

***
### **Docker architecture**

Docker uses a client-server architecture. The Docker client talks to the Docker daemon, which does the heavy lifting of building, running, and distributing your Docker containers. The Docker client and daemon can run on the same system, or you can connect a Docker client to a remote Docker daemon. The Docker client and daemon communicate using a REST API, over UNIX sockets or a network interface. Another Docker client is Docker Compose, that lets you work with applications consisting of a set of containers.




***
so here is an example for dockerizing an application 
* An React Application
> Dockerizing a React App
* This guide explains how to containerize your React application using Docker and run it efficiently. Follow the steps below to create a Docker container for your app.

***
1. Setting Up the React Application

   1.Create a React App

   * Run the following command to set up a new React app:

     `npx create-react-app my-app`

      `cd my-app`

   * This creates a basic React app with the necessary folder structure.

   2.Test the Application

   * Start the development server to ensure the app works locally:

      `npm start`

***
2. Creating the Dockerfile


   * Add a Dockerfile to the root of your React app:

   > my-app/

   > ├── Dockerfile

   > ├── public/

   > ├── src/

   > └── package.json


* Write the Dockerfile Below is an example Dockerfile:

` FROM node:20`

 `WORKDIR /DOCK123`

 `COPY . .`

 `RUN npm install`

 `EXPOSE 3000`

 `CMD ["npm","start"]`

***

3. Building the Docker Image

* Before building the docker image go to docker Desktop start the docker Engine 

* Run the following command in the terminal to build the Docker image:

`docker build .`

* specifies the directory as the build context.

* After building images will be generated to get images 

`docker image ls`  -copy image id

***

4. Running the Docker Container

Start a container using the newly built image:

`docker run -p 3000:3000 -image-id`

Open a browser and navigate to http://localhost:3000 to view your React app running inside the Docker container.

***

5. Pushing the Image to Docker Hub (Optional)

* Log in to Docker Hub

`docker login`

* Tag the Image

`docker tag my-react-app <your-dockerhub-username>/my-react-app`

* Push the Image

`docker push <your-dockerhub-username>/my-react-app`

***
6. Useful Docker Commands

* List all running containers:

`docker ps`

Stop a running container:

`docker stop <container-id>`

Remove an image:

`docker rmi my-react-app`