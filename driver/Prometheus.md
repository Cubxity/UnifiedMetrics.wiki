[Prometheus](https://prometheus.io) is an open-source monitoring solution supported by UnifiedMetrics.

## Configuration

The configuration file is located at `driver/prometheus.yml`. Metrics are accessible by HTTP on the configured port.

```yaml
mode: "HTTP" # "HTTP" or "PUSHGATEWAY"

# Applies to "HTTP" mode.
http:
  host: "0.0.0.0"
  port: 9100 # The default in 0.4.x will be 9970.
  authentication:
    scheme: "NONE" # "NONE" or "BASIC"
    username: "username"
    password: "password"

# Applies to "PUSHGATEWAY" mode.
# Note that this is NOT compatible with remote_write.
pushGateway:
  job: "unifiedmetrics"
  url: "http://pushgateway:9091"
  authentication:
    scheme: "BASIC" # "NONE" or "BASIC"
    username: "username"
    password: "password"
  interval: 10
```

> **WARNING:** The prometheus exporter does __**NOT**__ have authentication by default.
> Avoid exposing the server to the internet without authentication.
> Use internal networks when possible.

> **WARNING:** The default port for HTTP mode will change to `9970` in 0.4.x.
> This will not affect existing configurations.

> **NOTE:** PushGateway is **NOT** `remote_write`, meaning you cannot push metrics
> to Grafana Cloud directly using PushGateway mode.

## Guides

- [Prometheus With Docker](Prometheus-With-Docker)
