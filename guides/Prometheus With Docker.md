This guide will show you how to set up Prometheus with Docker.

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
      - data-prometheus:/prometheus
    networks:
      - prometheus

networks:
  prometheus:
    external: true

volumes:
  data-prometheus:
```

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
      - targets: [ "172.18.0.2:9100" ] # Specify the targets here
```

### Network Configuration

The following config is configured to use the `prometheus` network. If you are using a frontend like **Pterodactyl**,
change it to `pterodactyl_nw`.

```diff
    security_opt:
      - no-new-privileges:true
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
