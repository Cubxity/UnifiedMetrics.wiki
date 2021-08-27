This guide will show you how to set up Grafana Agent with Docker. This allows you to push prometheus metrics directly to
Grafana Cloud using remote_write.

![Diagram](assets/diagram-prometheus-remote.png)

## Prerequisites

- `docker`
- `docker-compose`
- Linux server administration basics

## Installation

We will be using docker-compose to install and configure Grafana Agent. Make a directory for the required files,
e.g. `~/.docker/grafana-agent`.

```bash
$ mkdir -p ~/.docker/grafana-agent
$ cd ~/.docker/grafana-agent
```

Next, we'll create a file named `docker-compose.yml` in the directory with the following content:

**docker-compose.yml:**

```yml
version: "3"

services:
  agent:
    image: grafana/agent:latest
    restart: always
    container_name: agent
    security_opt:
      - no-new-privileges:true
    volumes:
      - ./agent.yml:/etc/agent-config/agent.yml
    entrypoint:
      - /bin/agent
      - -config.file=/etc/agent-config/agent.yml
      - -prometheus.wal-directory=/tmp/agent/wal
    networks:
      - prometheus

networks:
  # Change this to "pterodactyl_nw" and external to true IF you are using Pterodactyl
  prometheus:
    external: true
```

Create a file named `agent.yml` in the same directory.

```yml
prometheus:
  global:
    scrape_interval: 5s
  configs:
    - name: minecraft
      host_filter: false
      scrape_configs:
        - job_name: minecraft_scrape
          static_configs:
            # Put your server's IP here
            - targets: [ "172.18.0.2:9100" ]
              # Feel free to add any labels here
              labels:
                node: "node-1"
      remote_write:
        # Create an account at https://grafana.com/ and create an organization.
        # Put Prometheus remote write credentials here. Make sure to update the push URL to match yours.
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
    entrypoint:
      - /bin/agent
      - -config.file=/etc/agent-config/agent.yml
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

To run the Grafana Agent stack, run the following command:

```bash
$ docker-compose up -d --remove-orphans
```

Grafana Agent should now start scraping metrics from the server(s).

## Further reading

- [Prometheus](Prometheus)
- [Grafana](Grafana)
