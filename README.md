# Docker 04 — Infrastructure

Infrastructure repository for **Project 04 of the Docker Engineering Lab**.

This repository is responsible for running the independently built frontend and backend Docker images together using Docker Compose.

## Learning Focus

* Docker Compose
* Multi-container architecture
* Docker networking
* Service discovery
* Image-based deployment
* Application and infrastructure separation

## Architecture

```text
Frontend Image ──────┐
                     ↓
              Docker Compose
                     ↓
              Docker Network
                     ↓
             ┌───────┴───────┐
             ↓               ↓
         Frontend          Backend
```

## Project Role

This repository is responsible for:

* Docker Compose configuration
* Service configuration
* Docker networking
* Running the complete application stack

It does **not** contain frontend or backend application source code.

## Status

🚧 In Progress
