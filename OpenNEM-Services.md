This is a list of OpenNEM services used to run the public facing infrastructure

## GitHub

https://github.com/opennem/

Provides

* Source code repository
* Issue tracking and project boards
* GitHub actions build + test and deploy docker images

## AWS

Provides

* Hosting of production and database server
* S3 for static hosts


## Google

Provides

* Identity provider via Workspaces and `opennem.org.au` email
* Analytics on Frontend 
* Search console 

## Slack

https://opennem.slack.com

Provides

* Internal chat + collab
* Monitoring logs at high level and profiling logs as webhooks
* @TODO OpenNEM slack app for facility approvals and updates, summaries

## Cloudflare

Provides

* Cloudflare Pages for front-end branch builds
* Photo hosting for facility page images, charts in daily summaries etc.
* TODO: DNS Hosting and domain registration

## Auth0

https://auth0.com

Provides

 * User auth for API and FE

## Sentry

https://opennem.sentry.io/issues/

Provides

* Error logs and tracking
* Performance profiling

## Pingdom

https://my.pingdom.com

Provides

* Uptime monitoring of both OpenNEM resources and external data providers

## Atlassian StatusPage

https://www.atlassian.com/software/statuspage

Provides

* Status page at status.opennem.org.au
* Hooks up to pingdom and internal monitoring tools

## Mapbox

https://www.mapbox.com/

* Provides maps for facility pages
