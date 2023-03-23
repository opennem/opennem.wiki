## Generation Data

| Network Name | Code | Fidelity | Timezone | Start Date | End Date | Data Source | Comments |  
|:--|:--|:--|:--|:--|:--|:--|:--|
| NEM | `NEM` | `5 minutes` | `+10:00` | `1998-12-07` | `current` | AEMO Nemweb and MMS | | 
| WEM | `WEM` | `30 minutes` | `+08:00` | `2006-09-20` | `current` | AEMO Nemweb and Dashboards | | 
| APVI | `APVI` | `15 minutes` | `+10:00` | `2013-05-07` | `current` | APVI API | `solar_rooftop` data | 
| AEMO Rooftop | `AEMO_ROOFTOP` | `30 minutes` | `+10:00` | `2018-03-01` | `current` | Nemweb and MMS | `solar_rooftop` data from AEMO |
| AEMO Rooftop Backfill | `AEMO_ROOFTOP_BACKFILL` | `1 month` | `+10:00` | `2005-04-01` | `2018-02-28` | Calculated | `solar_rooftop` monthly buckets estimated |

## Virtual Networks

| Network Name | Code | Fidelity | Timezone | Start Date | End Date | Data Source | Comments |  
|:--|:--|:--|:--|:--|:--|:--|:--|
| OpenNEM Rooftop Backfill | `OPENNEM_ROOFTOP_BACKFILL` | `1 day` | `+10:00` | `2013-05-07` | `2018-02-28` | APVI | Aggregate daily for backfill range from APVI |  
| Australia | `NETWORK_AU` | `5 minutes` | `+10:00` | `1998-12-07` | `current` | AU | Aggregate Australia network of NEM + WEM |  