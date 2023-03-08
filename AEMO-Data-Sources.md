This document describes data sourced from AEMO and how it is applied to OpenNEM

All AEMO NEM datetetimes are in UTC+10 offset

## Power Data

Crawl frequency: Every 5 minutes

Obtained for each interval from the `DISPATCH_UNIT_SCADA` table that is published at:

https://www.nemweb.com.au/Reports/CURRENT/Dispatch_SCADA/

as zip files of CSV files in the AEMO CSV format.

| *Field Name* | *Data Type* | *Example Value* | *Notes* |
|:--|:--|:--|:--|
|`SETTLEMENTDATE` | `datetime without time zone` | `8/3/2023  11:15:00 am` | This is not a standard date format | 
|`DUID` | `str` | `BARCSF1` |  | 
|`SCADAVALUE` | `float` | `3.2` | In MW |  

