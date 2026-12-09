# FastApiTemplate
Template to create FastApi projects using dependency injection and repository pattern.
## How to install the app?
**Prerequisites**: 
[Docker](https://docs.docker.com/get-docker/) and [docker-compose](https://docs.docker.com/compose/install/)
```sh
    [root_directory] make up
```
## How to install from scratch?
```sh
    [root_directory] make install_from_scratch
```
## How to reboot the app?
```sh
    [root_directory] make reboot
```
## How to run the tests?
```sh
    [root_directory] make tests
```

## How to run the coverage report?
```sh
    [root_directory] make coverage
```
## How to check the logs?
```sh
    [root_directory] make logs
```

## How to enter in the app containers?
```sh
    [root_directory] make backend_sh
```
```sh
    [root_directory] make db_sh
```
```sh
    [root_directory] make test_db_sh
```

## How to down the app?
```sh
    [root_directory] make down 
```

## Screenshots

The API in use from Swagger UI (`http://localhost:8000/docs`) with the dev stack running
(`make up`). Captured with [Playwright](https://playwright.dev/); the images live in
[`docs/screenshots/`](docs/screenshots/).

**Swagger UI**

![Swagger UI overview](docs/screenshots/01-swagger-overview.png)

**1. Log in** with the seeded `admin@gmail.com` / `admin`. The `scope` field selects the
scopes embedded in the JWT (`users:read`, `users:write`, `users:all`):

![POST /v1/users/token](docs/screenshots/02-login-token.png)

**2. Authorize** Swagger with the token (padlock button) and read your own profile:

![GET /v1/users/me](docs/screenshots/03-get-me-200.png)

**3. Create a user** (requires `users:write` or `users:all`):

![POST /v1/users/{user_id} returns 201](docs/screenshots/04-create-user-201.png)

A token issued only with `users:read` is rejected on the write route:

![POST with a read-only token returns 400 Not enough permissions](docs/screenshots/05-create-user-read-scope-denied.png)

**ReDoc** (`http://localhost:8000/redoc`)

![ReDoc](docs/screenshots/06-redoc.png)

# TODO:

Missing:
    Resolve TODOs(Fix poetry dependencies)
