[Prometheus](https://prometheus.io) is an open-source monitoring solution supported by UnifiedMetrics.

## Configuration

The configuration file is located at `driver/prometheus.yml`. Metrics are accessible by HTTP on the configured port.

```yaml
http:
  port: 9100
```

> **WARNING:** The prometheus exporter does __**NOT**__ have authentication.
> Avoid exposing the server to the internet without authentication.
> Use internal networks when possible.

## Guides

- [Prometheus With Docker](Prometheus-With-Docker)
