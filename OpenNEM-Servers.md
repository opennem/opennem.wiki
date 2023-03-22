Described OpenNEM servers

Tailnet servers - auth into [Tailscale](https://tailscale.com) using `opennem.org.au` Google Worksaces SSO

NOTE: Server 1 (old dev) and 5 (old dev) removed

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

* Tailnet host: `opennem03`
* Login user: `ubuntu`
* Role: Production database
* Hosted: AWS Sydney

Provides:

 * `ssh` (port 22)
 * Postgres production on port `15433` with production database at `opennem`
 * Firewalled to all only available via tailnet or AWS VPC `oninet` 

## OpenNEM 5

* Tailnet host: `opennem05`
* Login user: `ubuntu`
* Role: Development environment
* Hosted: Hetzner

Provides:

 * `ssh` (port 22)
 * Staging docker host on default port on tailnet only
 * Firewalled to all but `http` and https`
 * `postgres` running on default port with `opennem_staging` database


## OpenNEM 6

* Tailnet host: `opennem06`
* Login user: `ubuntu`
* Role: Staging Environment
* Hosted: OVH Sydney
* Specs: 128GB RAM, 4TB disk

_largest server of all used for CPU tasks_

Provides:

 * `ssh` (port 22)
 * Postgres staging on port `15433` with staging database at `opennem` (replica of prod)
 * Docker host for staging (DNS `*.staging.opennem.org.au` points here)
 * Firewalled to all but `http` and `https`