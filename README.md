# React Nginx Docker

A React application containerized using a multi-stage Docker build. Node.js handles the build process and Nginx serves the optimized static files in production.

## Tech Stack

- [React](https://reactjs.org/) bootstrapped with [Create React App](https://github.com/facebook/create-react-app)
- [Docker](https://www.docker.com/) with multi-stage build
- [Nginx 1.27](https://nginx.org/) as the production web server
- [Node.js 22 Alpine](https://hub.docker.com/_/node) as the build environment

## How It Works

The Dockerfile uses two stages:

### Stage 1 — Build

Uses `node:22-alpine` to install dependencies and compile the React app into static files.

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json .
RUN npm ci
COPY . .
RUN npm run build
```

### Stage 2 — Serve

Uses `nginx:1.27.0` to serve the compiled static files. No Node.js is present in the final image.

```dockerfile
FROM nginx:1.27.0
COPY --from=build /app/build /usr/share/nginx/html
```

## Custom App Message

The default Create React App template was edited in `src/App.js` to display a custom message. After editing the source code, the Docker image was rebuilt and a new container was spun up to reflect the changes.

This highlights an important concept about Docker and React:

### Hot Reloading vs Rebuilding the Image

When running the app locally with `npm start`, React's development server supports **hot reloading**. Any change you save in your editor is instantly reflected in the browser without restarting anything.

However when running inside a Docker container in production mode, there is no hot reloading. The app is already compiled into static files. Any change to the source code requires you to:

1. Edit your source file (e.g. `src/App.js`)
2. Rebuild the Docker image
```bash
docker build -t react-nginx-docker:v2 .
```
3. Stop the old container and spin up a new one from the updated image
```bash
docker run -d -p 80:80 react-nginx-docker:v2
```

This is expected behavior in production. The tradeoff is a stable, optimized, and reproducible artifact over the flexibility of live editing.

## Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed on your machine

### Build the Image

```bash
docker build -t react-nginx-docker:v1 .
```

### Run the Container

```bash
docker run -d -p 80:80 react-nginx-docker:v1
```

Open [http://localhost](http://localhost) to view the app in your browser.

### Run on a Different Port

```bash
docker run -d -p 8080:80 react-nginx-docker:v1
```

Open [http://localhost:8080](http://localhost:8080) to view the app.

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

### `npm run build`

Builds the app for production to the `build` folder.\
The build is minified and optimized for best performance.

### `npm test`

Launches the test runner in interactive watch mode.

## Project Structure

```
react-nginx-docker/
├── public/
├── src/
├── Dockerfile
├── .dockerignore
├── package.json
└── package-lock.json
```

## Learn More

- [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started)
- [React documentation](https://reactjs.org/)
- [Docker documentation](https://docs.docker.com/)
- [Nginx documentation](https://nginx.org/en/docs/)
