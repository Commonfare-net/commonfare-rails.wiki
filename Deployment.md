NOTE: This is a sort of manual deployment. It may have a downtime due to build time when there are migrations.

# Staging

- Step 1: copy `docker-compose.staging.yml` and `Dockerfile.staging` to staging machine
- Step 2: do the following on staging machine

```bash
$ git checkout staging
$ docker-compose -f docker-compose.staging.yml down # needed if there are migrations or changes to assets
$ git pull origin staging
$ docker-compose -f docker-compose.staging.yml build
$ docker-compose -f docker-compose.staging.yml run --rm app_staging rails db:migrate
$ docker-compose -f docker-compose.staging.yml up -d
# Clean the Carrierwave cache
$ docker-compose -f docker-compose.staging.yml run --rm app_staging rake carrierwave:clean_cached_files
```

For 'ruby-only' deployments, do not `down`, just `pull` and run

```bash
$ docker-compose -f docker-compose.staging.yml up --no-deps --build -d app_staging
```

# Production

- Step 1: copy `docker-compose.production.yml` and `Dockerfile.production` to production machine
- Step 2: do the following on production machine

```bash
$ git checkout master
$ docker-compose -f docker-compose.production.yml down # needed if there are migrations or changes to assets
$ git pull origin master
$ docker-compose -f docker-compose.production.yml build
$ docker-compose -f docker-compose.production.yml run --rm app_production rails db:migrate
$ docker-compose -f docker-compose.production.yml up -d
# Clean the Carrierwave cache
$ docker-compose -f docker-compose.production.yml run --rm app_production rake carrierwave:clean_cached_files
```

For 'ruby-only' deployments, do not `down`, just `pull` and run

```bash
$ docker-compose -f docker-compose.production.yml up --no-deps --build -d app_production
```

# Troubleshooting
### Empty webpack manifest
Try to:
* **exec** assets:precompile
* down
* up

### After Gemfile update
Try to:
* **run --rm** bundle install