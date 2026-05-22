# Lab Manual 1: Introduction to Docker Containerization

## Objective

- Understand the basics of Docker containerization
- Create a Dockerfile
- Build a Docker image
- Run and verify a Docker container

## Project Files

| File | Description |
|------|-------------|
| `app.py` | Simple Python script that prints a greeting message |
| `requirements.txt` | Python dependencies (empty for this lab) |
| `Dockerfile` | Instructions for building the Docker image |

## How to Run

```bash
# Build the Docker image
docker build -t docker-lab1-app .

# Run the container
docker run docker-lab1-app
```

**Expected Output:**
```
Hello from Docker Container!
```

## Cleanup

```bash
docker ps                    # List running containers
docker stop <container_id>   # Stop a container
docker rm <container_id>     # Remove a container
docker rmi docker-lab1-app   # Remove the image
```

---

## Guide Questions

### 1. What role does the Dockerfile play in containerization?

The Dockerfile serves as a **blueprint** for building a Docker image. It contains a set of step-by-step instructions that tell Docker exactly how to assemble the image — which base image to start from (`FROM`), what files to include (`COPY`), what commands to run during the build (`RUN`), and what command to execute when the container starts (`CMD`). Without a Dockerfile, Docker would not know how to package your application into a reproducible, portable container.

### 2. Why are Docker containers lighter than virtual machines?

Docker containers are lighter because they **share the host operating system's kernel** instead of running a full guest OS. A virtual machine includes its own OS, kernel, drivers, and system libraries, which consumes significant CPU, memory, and disk space. A container, on the other hand, only packages the application and its dependencies, relying on the host kernel for everything else. This makes containers start in seconds (vs. minutes for VMs), use far less memory, and take up much less disk space.

### 3. What happens when the container finishes execution?

When the process defined in the `CMD` instruction completes, the container **automatically stops**. The container transitions from a *running* state to a *stopped* (exited) state. It is not deleted — it still exists on the system and can be inspected using `docker ps -a`. Its logs and filesystem remain available until the container is explicitly removed with `docker rm`. In this lab, since `app.py` simply prints a message and exits, the container stops immediately after printing the output.