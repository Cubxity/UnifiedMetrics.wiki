This guide will show you how to set up and configure Grafana dashboard for UnifiedMetrics.

![Grafana Dashboard](https://raw.githubusercontent.com/Cubxity/UnifiedMetrics/dev/0.3.x/.github/assets/grafana.png)

## Setting up Grafana

### Grafana Cloud

- Sign up on [Grafana](https://grafana.com) and create an organization.
- Follow the given instructions.
- Launch Grafana from Grafana Cloud dashboard.

### Self-hosted Grafana

TODO

## Data Source

### Grafana Cloud (Prometheus)

You don't have to do anything.

### Self-hosted Grafana (Prometheus)

Go to `Configuration > Data sources` and create a new Prometheus data source.

Ensure that Grafana is on the **same** Docker network as Prometheus. Enter the service's URL in the configuration,
e.g. `http://prometheus:9090`.

Proceed by clicking `Save & Test`, then you should see an alert saying `Data source is working`.

### InfluxDB

Go to `Configuration > Data sources` and create a new InfluxDB data source. Select `Flux` as the query language *(
UnifiedMetrics > 0.3.x & InfluxDB > 1.8)*.

**Grafana Cloud:**
It is highly recommended that you put InfluxDB behind a reverse-proxy with proper security measures. Enter the public
URL of your InfluxDB server, e.g. `https://influx.example.org`.

**Self-hosted Grafana:**
Ensure that Grafana is on the **same** Docker network as InfluxDB. Enter the service's URL in the configuration,
e.g. `http://influxdb:8086`.

Uncheck `Basic Auth` under Auth, you may leave it on if you know what you are doing. Enter the details of your InfluxDB
database under `ÌnfluxDN Details`. Proceed by clicking `Save & Test`, then you should see an alert
saying `Data source is working`.

## Dashboards

Select the appropriate dashboard for your setup. Then, import it to Grafana by using the `+` button. Configure the
appropriate data source, and you should be good to go.

### UnifiedMetrics 0.2.x (stable)

- [InfluxDB (InfluxQL)](https://grafana.com/grafana/dashboards/13860)
- [Prometheus](https://grafana.com/grafana/dashboards/14017)

### UnifiedMetrics 0.3.x (development)

- [InfluxDB (Flux)](https://grafana.com/grafana/dashboards/14755)
- [Prometheus](https://grafana.com/grafana/dashboards/14756)
