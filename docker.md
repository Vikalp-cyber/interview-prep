1. What is container

 -> A container is a lightweight, portable package that contains an application along with everything it needs to run, such as :

a. Application code
b. Runtime (Node js, Java, Python, etc.)
c. Libraries
d. Dependencies
e. Configuration files

Because  everything is bundled together, the application run on the same way on any machine that has docker installed.

-------------------------------------------------------------------------------------------

2. How many docker components are there

-> There are 5 docker components.
a. Docker Client.
	This is the command-line tool that you use.
	examples:
		docker build, docker run, docker ps
	When you run a command, the docker client sends requests to docker daemon.

	Docker client is the interface through which users interact with docker

b. Docker Daemon (dockerd)
	The docker daemon is the background service that does the actual work.
	
	Responsibilities:
	Build images,
	Runs containers
	Manages networks
	Manages volumes

	Docker Daemon is the engine that creates and manages Docker objects.

c. Docker Images
	An image is a blueprint or template for creating containers.
	
	Example:
	node:20
	nginx:latest
	ubuntu:24.04

	You create images using a dockerfile

	A docker image is a read only template containing application code and dependencies.

d. Docker Containers
	A container is a running instance of an image

	docker run nginx
	
	here:
	image = Recipe
	container=prepare dish

	A container is the actual running application created from an image.

e. Docker Registry
	A registry stores Docker images.

	Popular registries:
	Docker Hub
	Amazon Elastic Container Registry (ECR)
	Google Artifact Registry
	GitHib Container Registry

	A Docker Registry is a repository where docker images are stored and shared.


-----------------------------------------------------------------------------------------

3. What are docker images ?
	A docker image is a read only template that contains everything needed to run an application:
	Application Code
	Runtime (Node.js, Java, Python, etc.)
	Libraries and Dependencies.
	Enviroment Variables
	Configuration files

------------------------------------------------------------------------------------------

4. What is Dockerfile ?
	A Dockerfile is a text file that contains instructions for building a docker images.
Instead of manually installing software and configuring an environment everytime, you write the steps in a Dockerfile, and Docker automatically creates the image.

	A dockerfile is a text file that contains a set of instructions used to build  a Docker image. It defines the base image, application code, dependencies, environment variables, and startup commands. Docker reads the Dockerfile and creates an image that can be used to run containers consistently across different enviroments.

------------------------------------------------------------------------------------------

5. Can you tell me what is the functionality of a hypervisor ?

	A Hypervisor is a software that enables virtualization by creating and managing Virttual machines on a physical computer.
Its main job is to divide the physical hardware resources (CPU, RAM, Storage, Network) and allocate them to multiple virtual machines, allowing several operating systems to run on the same physical server.

	A Hypervisor is software that enables virtualization by creating and managing virtual machines. It allocates hardware resources such as CPU, memory, storage, and networking to multiple VMs, allowing different operating systems to run on the same physical machine while remaining isolated from each other.

------------------------------------------------------------------------------------------

6. What can you tell about docker compose ?

	It is a YAML file consisting of all the details regarding various services, networks, and volumes that are needed for setting up the Docker-based application. So docker-compose is used for creating multiple containers, host them and establish communication between them. For the purpose of the communication amongst the containers, ports are exposed by each and every container.

------------------------------------------------------------------------------------------

7. Can you tell something about docker namespace ?

	A Namespace is a Linux kernel feature that provides isolation to containers.
	
	Docker uses  namespaces to make each container believe it has its own:
	a. Process
	b. Network interfaces
	c. Hostname
	d. Users
	e. File system mounts
	Even though multiple containers are running on the same host, namespaces keep them separated from each other.
	
	Example for namespace types that are currently being supported by docker - PID, Mount, User, Network, IPC

-------------------------------------------------------------------------------------------

8. What is the docker command that list the status of all docker containers?

	In order to get the status of all the containers, we run the below command:
	
	docker ps -a

-------------------------------------------------------------------------------------------

9. On what circumstances will you lose data stored in a container ?

	The data of a container remains in it until and unless you delete the container.

-------------------------------------------------------------------------------------------

10. What is docker image registry ?

a. A docker image registry , in simple terms, is an area where the docker images are stored. Instead of converting the applications to containers each and every time, a developer can directly use the images stored in the registry.

b. This image registry can either be public or private and Docker Hub is the most popular and famous public registry available.

-------------------------------------------------------------------------------------------

11. Can you tell something about docker container ?

a. In simplest terms, docker containers consist of application and all their dependencies.
b. They share the kernel and system resources with other containers and run as isolated systems in the host operating system.
c. The main aim of docker containers is to get rid of the infrastructure dependency while deploying and running applications. This means that any containerized application can run on any platform irrespective of the infrastructure being used beneath.
Technically, they are just the runtime instances of docker images.

-------------------------------------------------------------------------------------------

12. What is docker hub ?

a. It is a public cloud-based registry provided by docker for storing public images of the container along with the provision of finding and sharing  them.
b. The images can be pushed to Docker Hub through the docker push command.

-------------------------------------------------------------------------------------------

13. What command can you run to export a docker image as an archive ?

This can be done using docker save command and the syntax is : 

docker save -o <exported_name>.tar <container-name>

This created an archive file containing the docker image.

On another machine, load the image using

docker load -i <exported_name>.tar

After loading:

docker images
you will see the image available locally


Why is docker save used ?

a. Transfer images without a registry

	Suppose a server has no internet access
	instead of pulling from a registry, you can:
	
	docker save -o app.tar my-app:1.0
	scp app.tar server:/tml/
	docker load -i app.tar

b. Backup Docker images
	Before deleting a server or making major changes, you can create a backup

	docker save -o backup.tar my-app:latest

c. Move Images Between Enviroments

	Developer laptop -> save image -> app.tar -> Production Server -> load image


-------------------------------------------------------------------------------------------

14. What command can be run to import a pre-exported Docker image into another Docker host ?

This can be done using docker load command and the syntax is docker load -i <export_image_name>.tar

-------------------------------------------------------------------------------------------

15. Can a Paused container be removed from Docker ?

No it is not possible, A container must be in the stopped state before we can remove it.

------------------------------------------------------------------------------------------

16. What command is used  to check for the version of docker client and server ?

a. The command used to get all version information of the client and server is docker version.

b. To get only the server version details, we can run docker version --format'{{.Server.Version}}'

-------------------------------------------------------------------------------------------

17. What is the way to establish communication between docker host and Linux host ?

The most common way is through the docker bridge network and port mapping.

Example: docker run -p 8080:80 nginx

here 80 = Port inside the container
8080 = Port on the Linux Host


Other Methods:
	a. Port Mapping
		docker run -p 3000:3000 my-app

	b. Host Network Mode
		docker run --network host nginx

		In this mode:
		The container shares the Linux host's  network stack.
		No port mapping is required.

-------------------------------------------------------------------------------------------


18. What is the purpose of the volume parameter in a docker run command ?

The volume (-v or --volume) parameter is used to persist data and share files/directories between host and containers.
Without volumes, any data stored inside a container is lost when the container is removed.

Example:
	docker run -v /host/data:/app/data nginx

Here:
	Linux Host : /host/data
	Container: /app/data
Any file created in /app/data inside the container will be stored on the host in /host/data.

The volume parameter (-v or --volume) in a docker run command is used to mount storage into a container. It allows data to persist beyond the container's lifecycle and enables file sharing between the host and the container. Volumes are commonly used for databases, application logs, configuration files, and development environments.


-------------------------------------------------------------------------------------------

19. Where are docker volumes stored in docker ?

By default Docker stores named  volumes on the docker host under:

/var/lib/docker/volumes/

Example:

ls /var/lib/docker/volumes/

Output:

mysql_data
nginx_logs
postgres_data

Each volume has its own directory containing  the actual data.

--------------------------------------------------------------------------------------------------

20. What does docker info command do ?

The docker info command displays detailed information about the docker environment on the host machine.

It provides information about:
	Docker version and configuration
	Number of containers
	Number of images
	Storage driver
	Networks
	Volumes
	CPU and memory available to Docker
	Docker root directory
	Logging  driver
	Operating system details

-------------------------------------------------------------------------------------------

21. Can you tell the what are the purposes of up, run and start command of docker compose ?

Difference Between docker compose up, docker compose run, and docker compose start


Command								Purpose
docker compose up		Creates and starts all services defined in the compose file
docker compose run		Runs a one time command in a new container
docker compose start		Start existing stopped containers

a. docker compose up
Used to create, build (if needed), and start all services defined in docker-compose.yaml.


docker compose up creates and starts all services defined in the compose file. docker compose run is used to execute  a one time command in a new container, such as migrations or scripts. docker compose start starts existing stopped containers without recreating them. The key difference is that up creates and start services, run executes temporary tasks, and start only restart previously  created containers.


-------------------------------------------------------------------------------------------

22. What are the basic requirements for the docker to run on any system ?

Docker can run on both windows and Linux Platforms.

For the Windows platform, docker atleast needs Windows 10 64bit with 2GB RAM space. For the lower versions, docker can be installed by taking help of the toolbox. Docker can be downloaded from https://docs.docker.com/docker-for-windows/ website.
For Linux platforms, Docker can run on various Linux flavors such as Ubuntu >=12.04, Fedora >=19, RHEL >=6.5, CentOS >=6 etc

-------------------------------------------------------------------------------------------

23. Can you tell the approach to login to the docker registry ?

Using the docker login command credentials to log in to their own cloud repositories can be entered and accessed.

-------------------------------------------------------------------------------------------

24. List the most commonly used instructions in Dockerfile ?

A Dockerfile contains instructions that Docker uses to build an image.

The most commonly used instructions are:

FROM			Specifies the base image
RUN			Executes commands during image build
COPY			Copies files from host to image
ADD			Copies files and can extract archives/URLs
WORKDIR			Sets the working directory
CMD			Default command when container starts
ENTRYPOINT		Main executable for the container
ENV			Set environment variables
EXPOSE			Documents the port used by the application
VOLUME			Creates a mount point for persistent data
USER			Specifies thee user to run commands as
ARG			Defines build-time variable

-------------------------------------------------------------------------------------------

25. Can you differentiate between Daemon Logging and Container Logging?

Daemon Logging:

	The Docker Daemon (dockerd) records activities related to Docker itself
	Examples:
	a. Docker service start/stop
	b. Image downloads
	c. Container creation/removal
	d. Network and volume operations
	e. Docker errors

Container Logging
	Container logs are generated by the application running inside the container.

	Example:
	docker logs container_name


Daemon logging records activities and events generated by the docker daemon, such as image pulls, container creation, networking and docker service errors. Container logging records the output of applications running inside containers, typically through stdout and stderr. Daemon logs help troubleshoot Docker engine issues, while container logs help troubleshoot application issues.

-------------------------------------------------------------------------------------------

26. Can you tell the difference between docker image and layer ?

A layer is a read-only filesystem change created by a dockerfile instruction.

Example:
FROM ubuntu:22.04
RUN apt-get update
RUN apt-get install -y nginx
COPY app/ /var/www/html

This creates multiple layers:
Layer 1: Ubuntu Base Image
Layer 2: apt-get update
Layer 3: Install nginx
Layer 4: Copy application files

Each instruction adds a new layer.

A docker image is the final result of combining all layers.

Docker Image
  |
 <--> Layer 4 (App files)
 <--> Layer 3 (Nginx Installed)
 <--> Layer 2 (Updates)
 <--> Layer 1 (Ubuntu Base)

When you run:
	docker run my-image

Docker creates a container from the complete image.

-------------------------------------------------------------------------------------------

27. What is the best way of deleting a container ?

We need to follow the steps for deleting a container:
- docker stop <container_id>
- docker rm <container_id>


-------------------------------------------------------------------------------------------

28. Can you tell the difference between CMD and ENTRYPOINT ?

Both CMD and ENTRYPOINT define what run when a container starts, but they behave differently.

CMD									ENTRYPOINT

Provides a default command				Defines the main executable

can be easily overridden from docker run		Runs every time container starts

Used for default arguments or commands			Used when the container should always run a specific command

Optional						Often used to make a container 	behave like an executable


-------------------------------------------------------------------------------------------


29. Differentiate between virtualization and containerization.

The question indirectly translates to explaining the difference between virtualization machines and docker containers.

Virtualization:
a. This helps developer to run and host multiple OS on the hardware of a single physical server.
b. Hypervisors provide overall virtual machines to the guest operating systems.
c. These virtual machines form an abstraction of the system hardware layer this means that each virtual machine on the host acts like a physical machine.

Containerization:
a. This helps developers to deploy multiple applications using the same operation system on a single virtual machine or server.
b. Containers ensure isolated enviroment/user spaces are provided for running the applications. Any changes done within the container do not reflect on the host or other containers of the same host.
c. Containers form abstraction of the application layer which means that each container constitutes a different application.

------------------------------------------------------------------------

30. Differentiate between COPY and ADD commands that are used in a Dockerfile ?

Both COPY and ADD are used to copy files from the host machine into a Docker image, but ADD has some extra features.

COPY:
a. Simply copies files and directories
b. Recommended for most use cases
c. Cannot extract compressed files
d. Cannot download files from URLs
e. Most predictable and secure

ADD:
a. Copies files and directories plus additional functionality
b. Use only when extra features are needed.
c. Can automatically extract local .tar archives
d. Can copy content from URLs (not commonly recommended)
e. More powerful but can be less predictable


-------------------------------------------------------------------------

31. Can a container restart by itself ?

Yes, A Docker container can automatically restart it is stops, crashes, or if the Docker daemon/host restart, provided a restart policy is configured.

Restart Policies
1. no (Default)
docker run --restart=no nginx
Container will not restart automatically.
This is the default behavior.
2. always
docker run --restart=always nginx
Container restarts whenever it stops.
Also restarts after Docker daemon or server reboot.

Use for:

Web servers
APIs
Databases
3. unless-stopped
docker run --restart=unless-stopped nginx
Restarts automatically after crashes and reboots.
Does not restart if you manually stopped it.

This is one of the most commonly used policies in production.

4. on-failure
docker run --restart=on-failure nginx

or

docker run --restart=on-failure:5 nginx
Restarts only if the container exits with an error (non-zero exit code).
Optional retry limit can be specified.

-------------------------------------------------------------------------

32. Can we use JSON instead of YAML while developing docker-compose file in docker ?

Yes it can be used. In order to run docker-compose with JSON, docker-compose -f docker-compose.json up 
can be used.

-------------------------------------------------------------------------

33. How many containers you can run in docker and what are the  factors influencing this limit ?

There is no fixed limit on the number of Docker containers you can run on a host.
The maximum number depends on the available system resources and the workload of the containers.

-------------------------------------------------------------------------

34. Describe the lifecycle of Docker Container ?

The different stages of the docker container from the start of creating it to its end are called the docker container life cycle.

The most important stages are:

a. Created: This is the state where the container has just been created new but not started yet.

b. Running: In this state, the container would be running with all its associated processes.

c. Paused: This state happens when the running container has been paused.

d. Stopped: This state happens when the running container has been stopped.

e. Deleted: In this,  the container is in a dead state.

-------------------------------------------------------------------------

35. How to use docker for multiple application enviroments ?

Docker makes it easy to run the same application in different enviroments such as:
Development (Dev), Testing (QA), Staging, Production (Prod)

The most common approaches are:

a. Using Enviroment Variables
Create different enviroment files.

	Development
	NODE_ENV=development
	DB_HOST=dev-db
	PORT=3000

	Production
	NODE_ENV=production
	DB_HOST=prod-db
	PORT=80

	Run:
	docker run --env-file .env.dev my-app

	Or
	docker run --env-file  .env.prod my-app

b. Using Multiple Docker compose files

Base File

	services:
	app:
		image: my-app

Development Override

	services:
	app:
		environment:
		NODE_ENV: development

Run: 
	docker compose -f docker-compose.yml -f docker-compose.dev.yml up


c. Using Different Images

Build seperate images:

	docker build -t my-app:dev .
	docker build -t my-app:prod .

d. Using Docker compose profiles

services:
  app:
    image: my-app
    profiles:
      - dev

  monitoring:
    image: prometheus
    profiles:
      - prod

docker compose --profile dev up

or

docker compose --profile prod up