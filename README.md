# User Manager

A containerized three-tier user management application built with
**React**, **Node.js**, **Express**, and **MySQL**. The application
allows users to add and view records, and export the user list to a CSV
file.

## Features

-   Add users with an email, first name, and last name.
-   View all registered users.
-   Export user records to a CSV file.
-   Run the frontend, backend, and database as separate Docker
    containers.
-   Persist database records using a Docker named volume.

## Tech Stack

  Layer              Technologies
  ------------------ ------------------------
  Frontend           React, Vite
  Backend            Node.js, Express
  Database           MySQL 8.0
  Containerization   Docker, Docker Compose

## Project Structure

``` text
user-manager/
├── backend/
│   ├── data/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── db/
│   ├── Dockerfile
│   └── init.sql
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   └── package.json
└── docker-compose.yml
```

## Requirements

-   [Docker Desktop](https://www.docker.com/products/docker-desktop/)
-   Docker Compose (included with current Docker Desktop versions)

## Run the Application

1.  Clone the repository:

    ``` bash
    git clone <repository-url>
    ```

2.  Open the project directory:

    ``` bash
    cd user-manager
    ```

3.  Build and start all services:

    ``` bash
    docker compose up --build
    ```

4.  Open the frontend in your browser:

    **http://localhost:5173**

## Services

  Service      Address                          Description
  ------------ -------------------------------- ----------------------
  Frontend     http://localhost:5173            React user interface
  Backend      http://localhost:3000            Express API
  Users API    http://localhost:3000/users      Retrieve all users
  CSV Export   http://localhost:3000/save-csv   Generate CSV export

The MySQL database is available to the other containers on the internal
Docker network. Its port is not published to the host.

## API Endpoints

  Method   Endpoint      Description
  -------- ------------- ---------------------
  `GET`    `/users`      Retrieve all users
  `POST`   `/users`      Add a new user
  `GET`    `/save-csv`   Export users to CSV

### Add a User

Send a `POST` request to `http://localhost:3000/users` with a JSON body:

``` json
{
  "email": "user@example.com",
  "firstname": "John",
  "lastname": "Doe"
}
```

## CSV Export

Use the **Save Users to CSV** button in the frontend or send a `GET`
request to:

``` text
http://localhost:3000/save-csv
```

The generated file is saved to:

``` text
backend/data/users_dump.csv
```

The backend container writes to `/app/data`, which is mapped to the
host's `backend/data` directory through a Docker bind mount.

## Useful Docker Commands

Start the application:

``` bash
docker compose up
```

Build and start:

``` bash
docker compose up --build
```

Run in the background:

``` bash
docker compose up --build -d
```

Stop and remove containers and the network:

``` bash
docker compose down
```

View running containers:

``` bash
docker compose ps
```

View backend logs:

``` bash
docker logs lab5_backend
```

> **Database persistence:** The MySQL data is stored in the `db_data`
> named volume. Running `docker compose down` keeps this volume. Running
> `docker compose down -v` removes it and deletes the stored database
> data.

## Notes

-   The frontend uses `http://localhost:3000` to communicate with the
    backend from the browser.
-   Inside the Docker network, the backend connects to MySQL using the
    service name `db`.
-   The database initialization script runs when MySQL initializes a
    fresh data directory. It does not run again every time the container
    starts.
-   The default database credentials in this project are intended for
    local development only. Change them and configure secure
    authentication before using the application in production.
