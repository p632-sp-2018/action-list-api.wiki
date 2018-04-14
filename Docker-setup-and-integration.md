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
* Now that we have a working docker, we can either use the already built and pushed docker image from Docker repository one7/actionapi:v4. If you decide to use an available image, jump to step x
* Or we can build our own image using your own Dockerfile, and share it.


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
  $ docker run -p –rm 8080:8080 username/repository:tag
```
  Note: It may encounter errors, if the database is not setup correctly.