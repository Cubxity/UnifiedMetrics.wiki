[InfluxDB](https://www.influxdata.com/products/influxdb/) is an open-source time-series database supported by UnifiedMetrics.

## Configuration
The configuration file is located at `driver/influx.toml`. Metrics are pushed periodically to InfluxDB.

```toml
[influx]
url = "http://influxdb:8086"
bucket = "unifiedmetrics"
username = "influx"
password = "influx"
interval = 10 # Push interval in seconds
```

## Docker-compose example
**docker-compose.yml:**

```yml
version: "3"

services:
  influxdb:
    image: influxdb
    restart: always
    security_opt:
      - no-new-privileges:true
    networks:
      - influxdb
    volumes:
      - data-influxdb:/var/lib/influxdb
      - ./influx_init.iql:/docker-entrypoint-initdb.d/influx_init.iql
    environment:
      INFLUXDB_ADMIN_USER: influx
      INFLUXDB_ADMIN_PASSWORD: influx # CHANGE THIS IF YOU PLAN TO EXPOSE INFLUXDB TO THE INTERNET!
  minecraft:
    image: cubxity/minecraft-server:1.16.5-paper-adopt15
    restart: always
    security_opt:
      - no-new-privileges:true
    depends_on:
      - influxdb
    ports:
      - 25565:25565 # This will expose the container to the internet
    networks:
      - default
      - influxdb
    volumes:
      - ./data/:/data/ # You may want to use a volume instead
    environment:
      EULA: "true" # This signifies that you accept Minecraft's EULA

networks:
  influxdb:
    internal: true # You may want to change this

volumes:
  data-influxdb:
```

**influx_init.iql:**

```iql
CREATE DATABASE "unifiedmetrics";
```