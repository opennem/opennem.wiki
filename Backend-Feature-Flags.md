In the settings schema there are a number of backend feature flags set by environment variables.

The flags can be found in [`settings_schema.py`](https://github.com/opennem/opennem/blob/master/opennem/settings_schema.py#L142)

The environment variable is just the uppercase form of each variable

## Flags

### Run Crawlers

Feature flag: `run_crawlers` 

If the crawlers should run or not. Useful in testing environment where you only want the other aggregate workers to run

### OpenNEM Power Flows

Feature flag: `opennem_power_flows`

Run the OpenNEM derived net-flows and emissions 

### OpenNEM Flows v3

Feature flag: `opennem_flows_v3`

All flows and emissions are calculated using the new OpenNEM flow solver

### Redirect Static API

Feature flag: `redirect_api_static`

Will redirect some of the common API endpoints to the static outputs on AWS 

### Per Interval Aggregate Processing

Feature flag: `per_interval_aggregate_processing`

Will run aggregates per-interval rather than batching them overnight

## Flag Status

| Flag | Dev | Staging | Prod |
|:--|:--:|:--:|:--:|
|`run_crawlers` | `true` | `false` | `true` |
|`opennem_power_flows` | `true` | `true` | `true` |
|`opennem_flows_v3` | `false` | `false` | `false` |
|`redirect_api_static` | `true` | `true` | `true` |
|`per_interval_aggregate_processing` | `true` | `false` | `false` |