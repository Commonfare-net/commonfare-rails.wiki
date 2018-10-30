This guide shows the steps to follow for updating the version of the SWAPI used in the *docker compose* file of commonfare.net.

## Step 1: Update SWAPI docker image
Clone [commonfare-swapi-docker](https://github.com/Commonfare-net/commonfare-swapi-docker) and run
```bash
make clean
make docker/build
```

After having verified that it works, push the updated image to [DockerHub](https://hub.docker.com/r/commonfare/social-wallet-api/)
```bash
make docker/push
```

### Step 1.1 (optional but recommended): try it with local standalone docker compose
Clone [commonfare-swapi-deploy](https://github.com/Commonfare-net/commonfare-swapi-deploy) and run
```bash
docker-compose pull
docker-compose up
```
Verify that it works: you can run the tests of [social_wallet_ruby](https://github.com/Commonfare-net/social_wallet_ruby) to check that everything works

### Step 2: Udpate the compose files of commonfare.net
For each environment (`development`, `staging`, `production`) run
```bash
docker-compose pull <SERVICE_NAME> # e.g. swapi_commoncoin for development
```
Then restart the container.