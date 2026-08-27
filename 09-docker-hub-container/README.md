# Experiment 9 — Run a Container from Docker Hub

## AIM
To write a program to run a container from Docker hub.

## OBJECTIVE
Learn how to pull existing pre-configured images from the central Docker Hub registry and execute them interactively and in the background (detached mode) as containers.

## REQUIREMENTS
- **OS:** Linux/Windows/MacOSX
- **Software:** Docker Engine
- **Internet:** Connection to Docker Hub

## THEORY
Docker Hub is the central registry for public Docker images. Users can pull official, community, and private images from the hub to quickly deploy services (like web servers, databases, or operating systems) without writing custom Dockerfiles.

## ALGORITHM
1. Start.
2. Open the terminal and view the Docker CLI help commands using `docker -h`.
3. Pull and run an interactive Ubuntu container using `docker container run -it ubuntu top`.
4. Inspect running container processes via `docker container exec -it <container_id> bash`.
5. Run a detached Nginx container mapped to host port 8080 (`docker container run --detach --publish 8080:80 --name nginx nginx`).
6. Run a detached MongoDB container mapped to host port 8081.
7. Verify the containers using the `docker container ls` command.
8. Stop and remove the containers using `docker system prune` or `docker stop/rm`.
9. Stop.

## PROCEDURE

**1. Using the Docker CLI Help:**
```bash
$ docker -h
```

**2. Run your first container (Ubuntu):**
Use the `-it` flags to allocate a pseudo-TTY and run the `top` command.
```bash
$ docker container run -it ubuntu top
```

**3. Inspect the container with docker exec:**
Open a new terminal and inspect the running process inside the container.
```bash
$ docker container ls
$ docker container exec -it <CONTAINER_ID> bash
root@<CONTAINER_ID>:/# ps -ef
root@<CONTAINER_ID>:/# exit
```

**4. Run Multiple Containers from Docker Hub:**
- **Run an Nginx server:**
```bash
$ docker container run --detach --publish 8080:80 --name nginx nginx
```
*(Access `localhost:8080` in your web browser to view the Nginx home page).*

- **Run a MongoDB server:**
```bash
$ docker container run --detach --publish 8081:27017 --name mongo mongo:4.4
```
*(Access `localhost:8081` using curl to see a MongoDB warning).*

**5. View running containers:**
```bash
$ docker container ls
```

**6. Clean Up:**
Stop specific containers:
```bash
$ docker container stop <CONTAINER_ID>
```
Remove stopped containers, unused volumes, and dangling images:
```bash
$ docker system prune
```

## RESULT
Thus, the program to run a container from Docker Hub executed and verified successfully.
