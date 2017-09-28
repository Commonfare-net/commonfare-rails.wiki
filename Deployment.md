# Staging

NOTE: This is a sort of manual deployment. It has a downtime due to build time.

- Step 1: copy `docker-compose.staging.yml` to staging machine
- Step 2: do the following on staging machine

```bash
$ git checkout staging
$ docker-compose -f docker-compose.staging.yml down
$ git pull origin staging
$ docker-compose -f docker-compose.staging.yml build
$ docker-compose -f docker-compose.staging.yml run --rm app rails db:migrate
$ docker-compose -f docker-compose.staging.yml up -d
```
# Production

TBD