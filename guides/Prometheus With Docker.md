This guide will show you how to set up Prometheus with Docker.

There are two approaches this guide cover:

- Writing metrics to a remote Prometheus server (such as Grafana Cloud) using remote_write
- Storing metrics on the Prometheus server

![Prometheus with remote_write](assets/diagram-prometheus-remote.png)

![Prometheus server](assets/diagram-prometheus-server.png)

## Prerequisites

- `docker`
- `docker-compose`
- Linux server administration basics

## Installation

We will be using docker-compose to install and configure Prometheus. Make a directory for the docker-compose file,
e.g. `~/.docker/prometheus`.

> **NOTE:** Prometheus does not require authentication by default. Avoid exposing Prometheus to the internet without authentication.

```bash
$ mkdir -p ~/.docker/prometheus
$ cd ~/.docker/prometheus
```

Next, we'll create a file named `docker-compose.yml` in the directory with the following content:

**docker-compose.yml:**

```yml
version: "3"

services:
  prometheus:
    image: prom/prometheus
    restart: always
    security_opt:
      - no-new-privileges:true
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - data-prometheus:/prometheus # Remove this line if remote_write is used
    networks:
      - prometheus

networks:
  prometheus:
    external: true

volumes: # Remove this section if remote_write is used
  data-prometheus:
```

> **Note:** Some sections are not required for `remote_write`, please read the comments.

Create a file named `prometheus.yml` in the same directory.

```yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: [ "localhost:9090" ]

  - job_name: "minecraft"
    static_configs:
      # Put your Minecraft server hosts here.
      # Ensure that the exporter port is accessible from prometheus.
      - targets:
          - "172.18.0.1:9100"
```

Append the following __**ONLY IF**__ remote_write is used.

```yml
# Create an account at https://grafana.com/ and create an organization.
# Put Prometheus remote write credentials here. Make sure to update the push URL to match yours.
remote_write:
  - url: https://prometheus-us-central1.grafana.net/api/prom/push
    # Create an API key with write scope on Grafana Cloud 
    basic_auth:
      username: <instance id / remote_write username>
      password: <api key / remote_write password>
```

### Network Configuration

The following config is configured to use the `prometheus` network. If you are using a frontend like **Pterodactyl**,
change it to `pterodactyl_nw`.

```diff
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - data-prometheus:/prometheus # Remove this line if remote_write is used
    networks:
-      - prometheus
+      - pterodactyl_nw
 ```

```diff
networks:
-  prometheus:
+  pterodactyl_nw:
    external: true
```

If you are using the `prometheus` network, make sure to create it with the following command:

```bash
$ docker network create prometheus
```

### Running

To run the Prometheus stack, run the following command:

```bash
$ docker-compose up -d --remove-orphans
```

Prometheus should now start scraping metrics from the server(s).

## Further reading

- [Prometheus](Prometheus)
- [Grafana](Grafana)
