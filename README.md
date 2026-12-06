# docker-testapp

A small Node.js + Express application that stores and reads user records in MongoDB, used as a hands-on lab for **Docker** and **Docker Compose**. MongoDB and Mongo Express run as containers defined in a Compose file, and the app has a Dockerfile for building its own image.

## Credit and scope

The sample application (`server.js`, `public/`, `package.json`) comes from a public Docker tutorial by Apna College / Shradha Khapra: **[add link to the original repo here]**. I used it as a starting point to practise containerization.

**What I added in this repo:**

- `Dockerfile`: packages the Node.js app into an image.
- `mongodb.yaml`: Docker Compose file that runs MongoDB and Mongo Express.

## Architecture

| Component | Role | Port |
|---|---|---|
| Node.js / Express app (`server.js`) | Serves the front end from `public/` and exposes the API | 5050 |
| MongoDB (`mongo` image) | Stores user records in the `users` collection of `apnacollege-db` | 27017 |
| Mongo Express (`mongo-express` image) | Web UI for browsing the database | 8081 |

**API endpoints**

- `GET /getUsers` returns all users.
- `POST /addUser` inserts a new user from the submitted form data.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine with the Compose plugin)
- [Node.js](https://nodejs.org/) 18 or later, to run the app outside a container

## Run it

**1. Start MongoDB and Mongo Express**

```bash
docker compose -f mongodb.yaml up -d
```

Mongo Express is then available at http://localhost:8081.

**2. Start the application**

```bash
npm install
node server.js
```

Open http://localhost:5050.

**3. Build the Docker image (optional)**

```bash
docker build -t docker-testapp .
```

**Stop everything**

```bash
docker compose -f mongodb.yaml down
```

## Known limitations

This is a learning project, and these are the things I would change before using it for anything real:

- Database credentials are set in `mongodb.yaml` and the Dockerfile for local development only. They should move to a git-ignored `.env` file.
- The MongoDB volume in `mongodb.yaml` uses a local Windows path. It should become a named volume so the setup works on any machine.
- The app connects to MongoDB at `localhost`. When the app runs inside its own container, it needs to use the Compose service name `mongodb` instead.
- The Dockerfile uses an unpinned base image and does not run `npm install` itself.

## What I practised

Writing a Dockerfile, running multi-container services with Docker Compose, persisting database data with volumes, mapping ports, and connecting a Node.js app to MongoDB.
