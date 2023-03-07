Described OpenNEM servers

Tailnet servers 

## OpenNEM 2

* Tailnet host: `opennem2`
* Login user: `ubuntu`
* Role: Production docker host
* Hosted: AWS Sydney

Provides:

* `ssh` (port 22)
* Login user: `ubuntu`
* Production docker host on default port on tailnet only
* Firewalled to all but `http` and https`

**NOTE** will be deprecated for Fargate with `infraV2`

## OpenNEM 3

* Tailnet host: `opennem3`
* Login user: `ubuntu`
* Role: Production database
* Hosted: AWS Sydney

Provides:

 * `ssh` (port 22)
 * Postgres production on port `15433` with production database at `opennem`
 * Firewalled to all only available via tailnet or AWS VPC `oninet` 


## OpenNEM 4

* Tailnet host: `opennem4`
* Login user: `root`
* Role: Development environment
* Hosted: Hetzner

Provides:

 * `ssh` (port 22)
 * Development docker host on default port on tailnet only
 * Firewalled to all but `http` and https`
 * `postgres` running on default port with `opennem_dev` database


## OpenNEM 5

* Tailnet host: `opennem4`
* Login user: `ubuntu`
* Role: Staging environment
* Hosted: Hetzner

_largest server of all used for CPU tasks_

Provides:

 * `ssh` (port 22)
 * Staging docker host on default port on tailnet only
 * Firewalled to all but `http` and https`
 * `postgres` running on default port with `opennem_staging` database

