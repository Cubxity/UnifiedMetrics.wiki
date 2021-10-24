The main configuration file (`config.yml`) can be located in `plugins/UnifiedMetrics` or `config/unifiedmetrics`.

**Default config:**
```yml
server:
  name: "global" # This is used for push-based drivers

metrics:
  enabled: true # The main switch
  driver: "prometheus" # Valid values: prometheus, influx
  collectors:
    systemGc: true
    systemMemory: true
    systemProcess: true
    systemThread: true
    server: true
    world: true
    tick: true
    events: true
```
> **Tip:** You can set the server name by using the `UNIFIEDMETRICS_SERVER_NAME` environment variable.

The driver configuration file is located at `UnifiedMetrics/driver/{name}.yml`.
Please refer to the driver's wiki page for more info.
