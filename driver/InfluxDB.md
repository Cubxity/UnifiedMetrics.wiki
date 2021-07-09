[InfluxDB](https://www.influxdata.com/products/influxdb/)
is an open-source time-series database supported by UnifiedMetrics.

## Configuration

The configuration file is located at `driver/influx.yml`. Metrics are pushed periodically to InfluxDB.

**Default config:**

```yml
output:
  url: "http://influxdb:8086"
  organization: "organization"
  bucket: "unifiedmetrics"
  interval: 10 # Interval in seconds 

authentication:
  scheme: "TOKEN" # Supported authentication schemes: SESSION, TOKEN 
  username: "influx" # Username for InfluxDB 1.x authentication
  password: "influx" # Password for InfluxDB 1.x authentication
  token: "insert_your_token" # Token for InfluxDB 2.x authentication
```

## Guides

- [InfluxDB With Docker](../guides/InfluxDB With Docker)
