[Prometheus](https://prometheus.io) is an open-source monitoring solution supported by UnifiedMetrics.

## Configuration

The configuration file is located at `driver/prometheus.yml`. Metrics are accessible by HTTP on the configured port.

```yaml
http:
  port: 9100
```

## Guides

- [Prometheus With Docker](../guides/Prometheus-With-Docker)
