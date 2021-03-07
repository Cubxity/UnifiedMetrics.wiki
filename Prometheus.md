[Prometheus](https://prometheus.io) is an open-source monitoring solution supported by UnifiedMetrics.

## Configuration
The configuration file is located at `driver/prometheus.toml`. Metrics are accessible by HTTP on the configured port.

```toml
[prometheus]
port = 8080
```

## Docker-compose example
> **NOTE:** Prometheus does not require authentication by default. Avoid exposing Prometheus to the internet without authentication.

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
  minecraft:
    image: cubxity/minecraft-server:1.16.5-paper-adopt15
    restart: always
    security_opt:
      - no-new-privileges:true
    ports:
      - 25565:25565 # This will expose the container to the internet
    networks:
      - default
      - prometheus
    volumes:
      - ./data/:/data/ # You may want to use a volume instead
    environment:
      EULA: "true" # This signifies that you accept Minecraft's EULA

networks:
  prometheus:
    internal: true # You may want to change this

volumes:
  data-prometheus:
```

**prometheus.yml:**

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
      - targets: [ "minecraft:8080" ]
```