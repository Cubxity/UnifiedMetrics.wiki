Downloads can be found [here](https://github.com/Cubxity/UnifiedMetrics/releases).
Ensure that you download the correct plugin for your platform.

- Bukkit: `unifiedmetrics-bukkit-x.y.z.jar`
- Velocity: `unifiedmetrics-velocity-x.y.z.jar`

After downloading the plugin, proceed by placing the plugin in your `plugins` folder.

## Configuration
The main configuration file (`config.toml`) can be located in `plugins/UnifiedMetrics` or `config/UnifiedMetrics`.

```toml
[server]
name = "main" # This will be used for InfluxDB

[metrics]
enabled = true
driver = "prometheus" # Metrics driver to use; prometheus or influx
```

The driver configuration file is located at `UnifiedMetrics/driver/{name}.toml`. Please refer to the driver's wiki page for more info.

## Getting started
- [Prometheus](https://github.com/Cubxity/UnifiedMetrics/wiki/Prometheus)
- [InfluxDB](https://github.com/Cubxity/UnifiedMetrics/wiki/InfluxDB)