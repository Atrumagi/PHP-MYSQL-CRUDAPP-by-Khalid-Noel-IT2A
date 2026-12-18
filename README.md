# PHP MySQL CRUD Application

Employee CRUD application built with PHP, Apache, and MySQL.

## Database configuration

Import [`SQL/crud_db.sql`](SQL/crud_db.sql) into the MySQL database, then configure
these environment variables for the application:

- `DB_SERVER`
- `DB_PORT` (usually `3306`)
- `DB_USERNAME`
- `DB_PASSWORD`
- `DB_NAME` (usually `crud_db`)

Do not commit database credentials to this repository.

## Deploying on Render

Create a Render **Web Service** from the `main` branch and use the repository's
Dockerfile. Apache listens on Render's `PORT` environment variable (default
`10000`). Add the database environment variables above in the Render dashboard,
then trigger a deploy.

If the site responds with `502` and `x-render-routing: no-deploy`, Render has no
active deployment for the service. Check the service's **Deploys** page and
deploy the latest commit; the database must also be reachable from Render.
