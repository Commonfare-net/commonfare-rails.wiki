NOTE: This is a sort of manual deployment. It has a downtime due to build time.

# Staging

- Step 1: copy `docker-compose.staging.yml` to staging machine
- Step 2: do the following on staging machine

```bash
$ git checkout staging
$ docker-compose -f docker-compose.staging.yml down
$ git pull origin staging
$ docker-compose -f docker-compose.staging.yml build
$ docker-compose -f docker-compose.staging.yml run --rm app_staging rails db:migrate
$ docker-compose -f docker-compose.staging.yml up -d
```
# Production

- Step 1: copy `docker-compose.production.yml` to production machine
- Step 2: do the following on production machine

```bash
$ git checkout master
$ docker-compose -f docker-compose.production.yml down
$ git pull origin production
$ docker-compose -f docker-compose.production.yml build
$ docker-compose -f docker-compose.production.yml run --rm app_production rails db:migrate
$ docker-compose -f docker-compose.production.yml up -d