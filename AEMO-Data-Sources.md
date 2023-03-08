## Introduction

This document describes data sourced from AEMO and how it is applied to OpenNEM. AEMO publish data on [nemweb.com.au](http://nemweb.com.au/Reports/)

All AEMO NEM datetetimes are in UTC+10 offset

AEMO-defined date formats are parsed in [`opennem.utils.dates` with the `optimized_date_parser` method](https://github.com/opennem/opennem/blob/master/opennem/utils/dates.py#L43)

Each of these files are crawled in `opennem.crawlers.nem` and processed in [`opennem.controllers.nem`](https://github.com/opennem/opennem/blob/master/opennem/controllers/nem.py)

## Overview

Data source for OpenNEM

 * Per-interval generation data for all facilities from `DISPATCH_UNIT_SCADA`
 * Overnight non-scheduled generation from `METER_DATA_GEN_DUID`

## Power Generation Data

Crawl frequency: Every 5 minutes

Obtained for each interval from the `DISPATCH_UNIT_SCADA` table that is published at:

https://www.nemweb.com.au/Reports/CURRENT/Dispatch_SCADA/

as zip files of CSV files in the AEMO CSV format.

Contains a single record for each `DUID` (facility) in the NEM - approximately `427` records as of writing.

`DISPATCH_UNIT_SCADA` table

| Field Name | Data Type | Example Value | Notes |
|:--|:--|:--|:--|
|`SETTLEMENTDATE` | `datetime without time zone` | `8/3/2023  11:15:00 am` | Not a standard date format - double space intentional | 
|`DUID` | `str` | `BARCSF1` |  | 
|`SCADAVALUE` | `float` | `3.2` | In MW |  

Power data is rendered on OpenNEM in the OpenNEM frontend in the power series stacked area line charts (7 days and less) and does not include rooftop or imports and exports.

<img width="1083" alt="image" src="https://user-images.githubusercontent.com/39009487/223595763-10a71335-a339-4e6e-8537-671ec6063d96.png">


## Overnight Non-scheduled Generation Data 

Crawl frequency: Overnight from 4am at `UTC+10`

Obtain for each day both scheduled and non-scheduled actual power and energy values.

Data is obtained from:

https://www.nemweb.com.au/Reports/CURRENT/Next_Day_Actual_Gen/

Contains a record for every facility for every interval for an entire day. `288` intervals per day, approximately `427` facilities meaning approximately 122k records.

Files contain a single table, `METER_DATA_GEN_DUID` which contains recorded actual generation of non-scheduled units where SCADA data is available (missing `DUID` for an interval is assumed to be `0`)

| Field Name | Data Type | Example Value | Notes |
|:--|:--|:--|:--|
| `INTERVAL_DATETIME` | `datetime without time zone` | `7/3/2023  4:05:00 am` | Not a standard date format - double space intentional |
|`DUID` | `str` | `BARCSF1` |  | 
|`MWH_READING` | `float` | `7.199998` | In MW  (Field name unit does not match actual value) |
|`LASTCHANGED` | `datetime without time zone` | `7/3/2023  4:05:00 am` |  |  

Overnight scheduled energy data is rendered in energy views on OpenNEM in `30d` or larger time period views

<img width="1079" alt="image" src="https://user-images.githubusercontent.com/39009487/223596902-ba334f6e-f5e6-4cc2-874c-6d1f84b38aa4.png">
