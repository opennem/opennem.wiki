Described OpenNEM servers

Tailnet servers 

## Opennem2

Production docker host

Hosted: AWS Sydney

Provides:

 * `ssh` (port 22)
 * Production docker host on default port on tailnet only
 * Firewalled to all but `http` and https`

**NOTE** will be deprecated for Fargate with `infraV2`

## Opennem3

Production database

Hosted: AWS Sydney

Provides:

 * `ssh` (port 22)
 * Postgres production on port `15433` with production database at `opennem`
 * Firewalled to all only available via tailnet or AWS VPC `oninet` 


## Opennem4

Development environment

Hosted: Hetzner

Provides:

 * `ssh` (port 22)
 * Development docker host on default port on tailnet only
 * Firewalled to all but `http` and https`
 * `postgres` running on default port with `opennem_dev` database


## Opennem4

Staging environment

Hosted: Hetzner

_largest server of all used for CPU tasks_

Provides:

 * `ssh` (port 22)
 * Staging docker host on default port on tailnet only
 * Firewalled to all but `http` and https`
 * `postgres` running on default port with `opennem_staging` database

