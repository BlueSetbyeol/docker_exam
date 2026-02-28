# Final Result - Container : Docker

## Aim of the exercice :

    Create your own architecure with a Docker Compose.
    It will have :
        - A container with a viable and runing code from the solution :
            - It will be based on a personalized Image;
        - A Data Base :
            - Accessible only on the Docker Compose network;
            - A permanent stocking device on the server;
        - A Container being used as a HTTP server for the application : it will be the only one open to use from outside of the network.

## The project used as a demonstration :

### Presentation :

This project was basically build to answer a test by a company in the aim to get an internship.
I might not have gotten the intership but I learnt much from it. The least not being the technologies that I never worked with before.
Started on the 4th of February in 2025, send at the end of the week and kept changing small bit for a while afterwhile.

The aim of the project was just to use an external API and build my own DB with a CRUD allowing for a small gamified project to take life.

### Technologie used :

- Next JS
- Tailwind
- PostgreSQL
- [Public API](https://pokebuildapi.fr/api/v1/pokemon/)

- As a side note : The original project is online using Vercel => [Pokemonster S.A.P.](https://pokemonster-eta.vercel.app/)

### Current Add-on & Changes so that it works with Docker and not Versel :

In the aim of answering the current Final exam on Docker, I am now basing this current project on Pokemonster S.A.P. to containairize it.

**To do so a few changes had to be made in the origin al project :**

- PostgreSQL was put back as a local DB and not the online one for Vercel;
- Connection and request in the DB has been changed in the app/lib/database.ts file so it based on the new local connection;
- Creation of Seed to put some data in the DB and start the project.
- instead of an `sql 'CREATE ...'` we now have a `connectionPool.query('CREATE...')` in the route.ts in /seed and /lib.
- local .env and .env.sample has been changed too;

**Hence, this project will include only four files :**

- Dockerfile : to create the Image of the Pokemonster S.A.P. project
- compose.yml : to build an architecture on which the project can fully run.
- README : current file to explain this project's aim and uses.
- .env.sample : contains all variable to fill out on a private copy to make => .env

## How to start the project :

### 1 - Clone the current project

use the command : _git clone git@github.com:BlueSetbyeol/docker_exam.git_

### 2 - Start Docker

Before starting Docker, copy/past the .env.sample and fill out the variables as to have every information for the following process in a .env file.

To launch the project use the command : _docker-compose up -d_

### 3 - Start stocking data in the Data Base

First of all, contrary to the original project README, you don't have to follow those instructions as it is now taken care off by this README.

**What you do have to do :**

- To seed the data base, go [here](http://poketmonster.localhost:82/seed)
- To play with the app, go [here](http://poketmonster.localhost:82/) and add more pokemonster to the db [here](http://poketmonster.localhost:82/pokemons/selling)

**Just in case :**
Command to save the day : _docker compose build --no-cache_

/saved me when the cloning wasn't up to date/

Now you are all setup, ENJOY !
