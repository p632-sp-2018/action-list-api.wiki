**For Integrating the api with Docker, please go through the below mentioned steps**

# Step 1 
* Install Docker, go through this [link](https://docs.docker.com/install/#desktop) to get Docker for Mac or Windows.

# Step 2 
* Once the installation is completed, Let us setup the Docker environment. 
* But first, ensure that you have a supported version of Docker by running 
```
  $ docker --version
```
* You can test your docker installation, by pulling a hello-world image from Docker cloud, and running it. You can do this using
```
  $ docker run hello-world
```
* check your image list, to see hello-world image by using 
```
  $ docker image ls
```

# Step 3
* Now that we have a working docker, we can either use the already built and pushed docker image from Docker repository one7/actionapi:v4.
* If you decide to use an available image, jump to step 5 or you can build an image using your own Dockerfile, and share it.


# Step 4
* Build the Dockerfile using the following command:
```
  $ docker build -t myapp .
```
  Note: Do not forget add " . " at the end of the command.

* Now that your docker image is ready, you can view the image using Docker command
```
  $ docker image ls
```
* Now Login to Docker using:
```
  $ docker login
```
* Now, put it all together to tag the image. Run docker tag image with your username, repository, and tag names so that the image uploads to your desired destination. The syntax of the command is:
```
  $ docker tag image username/repository:tag
```
* Now you can push the image to your Docker cloud repository, using
```
  $ docker push username/repository:tag
```
* You can try running your image using
```
  $ docker run -p --rm 8080:8080 username/repository:tag
```
  Note: It may encounter errors, if the database is not setup correctly.

* Whenever, you update your Application, do follow the above mentioned steps that is first you build the docker image to get it updated. Then you push it to your docker repository, but remember to use a different tag than before. You can use a version tag like v1, v2, v3 and so on to simplify the versioning process. 


# Step 5
  Configuring Mysql as a service, and using it with your Spring Boot application.
* Write the docker-stack.yml or docker-compose.yml file
* Make sure, to include the Docker image, you have built and pushed to your Docker repository. It can be accessed using the same format i.e. username/repository.tag
* If you are using the already built image, you should include one7/actionapi:v4 in your docker-stack.yml
* Now make your current node a swarm manager, by using the following Docker Command
```
  $ docker swarm init
```
  Note: Creating a swarm is important for deploying services.
* Once you are done with the docker-stack.yml file. Run the file using
```
  $ docker stack deploy -c docker-stack.yml servicename
```
* Now you can see the following in the terminal
```
  Creating network servicename_default 
  Creating service servicename_db 
  Creating service servicename_app
```
* Here's what it means:
  * It creates a network named servicename_default, where it will link the database with the app. In earlier versions of Docker, this could have been done using --link but it is deprecated now, so we use a network. 
  * It creates a service for database.
  * It creates a service for running your app, using the image you have built.
Note: This is an overlay network, and you can configure the network in the docker-stack.yml file. However, it is not needed in our application as of now.
* You can view the list of services using
```
  $ docker stack services servicename
    or 
  $ docker service ls
``` 
* Your app should be up and running in few minutes, as the spring boot app is getting loaded in the background. You can access your app, on the ports you have defined.
* You can stop and remove the services using
```
  $ docker stack rm servicename
```
* For more detailed tutorials, you can visit [the official documentation](https://docs.docker.com/get-started/).