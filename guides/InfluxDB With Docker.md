This guide will show you how to set up InfluxDB with Docker.

## Prerequisites

- `docker`
- `docker-compose`
- Linux server administration basics

## Installation

We will be using docker-compose to install and configure InfluxDB. Make a directory for the docker-compose file,
e.g. `~/.docker/influxdb`.

```bash
$ mkdir -p ~/.docker/influxdb
$ cd ~/.docker/influxdb
```

Next, we'll create a file named `docker-compose.yml` in the directory with the following content:

```yaml
version: "3"

services:
  influxdb: # This will be the name used to communicate with the service
    image: influxdb
    container_name: influxdb
    restart: always
    security_opt:
      - no-new-privileges:true
    networks:
      - influxdb
    volumes:
      - data-influxdb:/var/lib/influxdb
    environment:
      DOCKER_INFLUXDB_INIT_MODE: setup
      DOCKER_INFLUXDB_INIT_USERNAME: influx
      DOCKER_INFLUXDB_INIT_PASSWORD: A$ecurePassword # Change this to something secure
      DOCKER_INFLUXDB_INIT_ORG: yourorg # Feel free to change this
      DOCKER_INFLUXDB_INIT_BUCKET: unifiedmetrics # Feel free to change this

networks:
  influxdb:
    external: true

volumes:
  data-influxdb:
```

### Network Configuration

The following config is configured to use the `influxdb` network. If you are using a frontend like **Pterodactyl**,
change it to `pterodactyl_new`.

```diff
    security_opt:
      - no-new-privileges:true
    networks:
-      - influxdb
+      - pterodactyl_nw
 ```

```diff
networks:
-  influxdb:
+  pterodactyl_nw:
    external: true
```

If you are using the `influxdb` network, make sure to create it with the following command:

```bash
$ docker network create influxdb
```

### Running

To run the InfluxDB stack, run the following comamnd:

```bash
$ docker-compose up -d --remove-orphans
```

## Generating tokens

We need to generate token(s) to interact with InfluxDB. Enter the InfluxDB container with the following command:

```bash
$ docker exec -it $(docker-compose ps -q) bash
```

Then, we'll retrieve the bucket id. Store the bucket id for UnifiedMetrics somewhere safe. We'll be using it later.

```bash
$ influx bucket list
```

We'll create a token allowing UnifiedMetrics to write.

```bash
$ influx auth create -d UnifiedMetrics -o myorg --write-bucket <bucket id>
```

Optionally, create a read-only token for Grafana.

```bash
$ influx auth create -d Grafana -o myorg --read-bucket <bucket id>
```

Store the token(s) somewhere safe.

## Configuring UnifiedMetrics

`driver/influx.yml`:

```yaml
output:
  url: "http://influxdb:8086" # 'influxdb' is the name of the service specified in docker-compose.yml 
  organization: "myorg"
  bucket: "unifiedmetrics"
  interval: 10 # Interval in seconds 

authentication:
  scheme: "TOKEN"
  username: "influx" # Leave this as-is
  password: "influx" # Leave this as-is
  token: "insert_your_token" # Enter the (first) token you generated here 
```

Save the configuration and restart the server.

## Further reading

- [InfluxDB](InfluxDB)
- [Grafana](Grafana)
