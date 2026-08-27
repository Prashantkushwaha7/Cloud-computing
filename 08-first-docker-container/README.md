# Experiment 8 — Creating and Executing Your First Container Using Docker

## AIM
To write a program to Creating and Executing Your First Container Using Docker.

## OBJECTIVE
Install Docker on a host machine, build a custom Docker image from a Dockerfile containing a simple Python script, and run it as a container.

## REQUIREMENTS
- **Host OS:** Ubuntu / MacOSX / Windows
- **Software:** Docker
- **Programming Language:** Python 3

## THEORY
Docker is a platform for developing, shipping, and running applications inside lightweight, isolated environments called containers. Containers package an application along with its dependencies (libraries, configuration files) so that it runs consistently across different computing environments.

## ALGORITHM
1. Start.
2. Install Docker using the package manager (e.g., `apt-get` for Ubuntu).
3. Verify the installation by running the `hello-world` image.
4. Create a project directory.
5. Create a `main.py` file containing the python script to print a message.
6. Create a `Dockerfile` specifying `python:latest` as the base image.
7. Configure the Dockerfile to copy `main.py` and run it via CMD.
8. Build the Docker image using the `docker build` command.
9. Execute the container using the `docker run` command.
10. Stop.

## PROCEDURE

**1. Install Docker on your machine (Ubuntu):**
```bash
$ sudo apt update
$ sudo apt install docker.io
$ sudo docker run hello-world
```

**2. Create your project:**
Create a folder containing two files:
- `main.py`
- `Dockerfile`

**3. Edit the Python file (`main.py`):**
```python
#!/usr/bin/env python3 
print("Docker is magic!")
```

**4. Edit the Dockerfile:**
```dockerfile
# A dockerfile must always start by importing the base image.
# We use the keyword 'FROM' to do that.
# In our example, we want import the python image.
# So we write 'python' for the image name and 'latest' for the version.
FROM python:latest

# In order to launch our python code, we must import it into our image.
# We use the keyword 'COPY' to do that.
# The first parameter 'main.py' is the name of the file on the host.
# The second parameter '/' is the path where to put the file on the image.
# Here we put the file at the image root folder.
COPY main.py /

# We need to define the command to launch when we are going to run the image.
# We use the keyword 'CMD' to do that.
# The following command will execute "python ./main.py".
CMD [ "python", "./main.py" ]
```

**5. Create the Docker image:**
```bash
$ docker build -t python-test .
```

**6. Run the Docker image:**
```bash
$ docker run python-test
```
*(You should see "Docker is magic!" displayed in your terminal).*

**Useful commands for Docker:**
- List your images: `$ docker image ls`
- Delete a specific image: `$ docker image rm [image name]`
- Delete all existing images: `$ docker image rm $(docker images -a -q)`
- List all existing containers: `$ docker ps -a`
- Stop a specific container: `$ docker stop [container name]`
- Stop all running containers: `$ docker stop $(docker ps -a -q)`
- Delete a specific container (only if stopped): `$ docker rm [container name]`
- Delete all containers (only if stopped): `$ docker rm $(docker ps -a -q)`
- Display logs of a container: `$ docker logs [container name]`

## RESULT
Thus, the Creating and Executing Your First Container Using Docker executed and verified successfully.
