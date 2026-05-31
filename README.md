# A simple MERN stack application 

### Create a network for the docker containers

`docker network create mern`

### Build the client 

```sh
cd mern/frontend
docker build -t mern-frontend .
```

### Run the client

`docker run --name=frontend --network=mern -d -p 5173:5173 mern-frontend`

### Verify the client is running

Open your browser and type `http://localhost:5173`

### Run the mongodb container

`docker run --network=mern --name mongodb -d -p 27017:27017 -v ~/opt/data:/data/db mongo:latest`

### Build the server

```sh
cd mern/backend
docker build -t mern-backend .
```

### Run the server

`docker run --name=backend --network=mern -d -p 5050:5050 mern-backend`

## Using Docker Compose

`docker compose up -d`

## Check the logs

`docker compose logs`

### Cross Check

## Check which containers are running 

`docker ps`

## Remove the container

`docker rm -f container_name`

## Check which images are present

`docker images`

## Check networks

`docker network ls`

## Check the volume

`docker volume ls`

# MERN Workflow

![MERN Workflow](Workflow.png)

# MERN Stack Port Mapping

| Service | Container Port | Host Port | Purpose |
| --- | --- | --- | --- |
| **Frontend (React/Vite)** | `5173` | `5173` | Browser access to the React app |
| **Backend (Node/Express)** | `5050` | `5050` | API endpoint for frontend requests |
| **MongoDB** | `27017` | `27017` | Database access for backend |


