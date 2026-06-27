# superset-learning
superset-learning

## Docker Images
###  Postgres Setup
```
docker run -d --name superset-postgres --network superset_default -p 5432:5432 -e POSTGRES_USER=superset -e POSTGRES_PASSWORD=superset -e POSTGRES_DB=superset postgres:15
```