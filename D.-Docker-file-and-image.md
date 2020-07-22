### Step 1. Install Docker

***
Docker is a set of platform as a service (PaaS) open source products that use OS-level virtualization to deliver software in packages called containers. Containers are isolated from one another and bundle their own software, libraries and configuration files. For more information see https://www.docker.com/resources/what-container. The elements needed to run a container are represented by a Docker image.

In order to create or pull your image and run a container with the Xgam package and dependencies included you need to install the Docker suite.

An overview of the installation can be found here: https://docs.docker.com/install/overview/. 
Installation instruction for specific OS:

* Ubuntu: https://docs.docker.com/install/linux/docker-ce/ubuntu/
* Mac: https://docs.docker.com/docker-for-mac/install/
* Windows: https://docs.docker.com/v17.09/docker-for-windows/install/

### Step 2. Create the Docker Image

***

We provide a Docker file that contains the instruction needed in order to build the Xgam Docker image. The image can be created by running this command in the Dockerfile directory:

    docker build -t xgam .

The final dot is necessary. This image is tagged as "xgam" but you can choose you own tag by changing the name after the _-t_ option. The image creation will take some minutes; you will need an internet connection and 10 GB of disk space.

NOTE: a repository from which you can pull a pre-built image will be established in the near future.

In order to check that everything is fine, you can simply run:

    docker images


This command will return the list of your images, which should include xgam:

    REPOSITORY          TAG                             IMAGE ID            CREATED             SIZE
    ...
    xgam                latest                          6f1681bec903        24 hours ago        7.05GB
    ...