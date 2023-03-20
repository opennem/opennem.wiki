This document describes the various modules and code layout within the OpenNEM Backend project.

## Architecture Overview

@TODO 


## Services

There are two services that run, an API service and the background worker:

### API Service

Located at [opennem/api/app.py](https://github.com/opennem/opennem/blob/master/opennem/api/app.py).

The main entry module is located at `opennem.api.app` with the entry point being the `app` variable. To run the API locally, there is a script at `./scripts/run_server.py` which will run the API server with `uvicorn` in development mode:

```sh
❯ ./scripts/run_server.py
 * Loading OpenNEM ENV development
 * OpenNEM Version: 3.13.0-beta.25. Python version: 3.11.2. System: macOS-13.2.1-arm64-arm-64bit
 * Loading env file: /Users/n/Dropbox/Projects/Opennem/opennem/.env
 * Loading env file: /Users/n/Dropbox/Projects/Opennem/opennem/.env.development
 * Using database connection: postgresql://opennem:*****@opennem05/opennem
 * Current timezone: AEDT (settings: Australia/Sydney)
 * Running from /Users/n/Dropbox/Projects/Opennem/opennem
[2023-03-20 12:34:40,913] asyncio                                DEBUG] Using selector: KqueueSelector
[2023-03-20 12:34:42,922] opennem.clients.slack                   INFO] Slack endpoint not enabled. See SLACK_NOTIFICATIONS env var
INFO:     Started server process [11788]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

In development mode, any edits are automatically refreshed. The OpenAPI documentation is available at `/docs` endpoint of the API. Example https://api.opennem.org.au/docs

In production the API is run with `hypercorn` ASGI server, as can be seen in the [development docker stack](https://github.com/opennem/opennem/blob/master/infra/stacks/dev/docker-compose.yml#L93-L100)

```yml
    command:
      [
        "wait-for",
        "opennem03:15433",
        "--",
        "hypercorn",
        "opennem.api.app:app",
        "--bind",
        "0.0.0.0:8000",
        "--access-log",
        "-",
        "--error-log",
        "-"
      ]
```


### Worker Service

The worker service runs background and scheduled tasks. It is based on the [Huey project](https://huey.readthedocs.io/en/latest/). The scheduler is located at [opennem/workers/scheduler.py](https://github.com/opennem/opennem/blob/master/opennem/workers/scheduler.py).

To run the scheduler locally, run the `huey_consumer` command ([documentation for the command](https://huey.readthedocs.io/en/latest/consumer.html#consuming-tasks))

Example:

```sh
❯ huey_consumer -w4 -f opennem.workers.scheduler.huey
 * Loading OpenNEM ENV local
 * OpenNEM Version: 3.13.0-beta.25. Python version: 3.11.2. System: macOS-13.2.1-arm64-arm-64bit
 * Loading env file: /Users/n/Dropbox/Projects/Opennem/opennem/.env
 * Loading env file: /Users/n/Dropbox/Projects/Opennem/opennem/.env.local
 * Using database connection: postgresql://opennem:*****@127.0.0.1:15433/opennem
 * Current timezone: AEDT (settings: Australia/Sydney)
 * Running from /Users/n/Dropbox/Projects/Opennem/opennem
[2023-03-20 12:39:07,959] INFO:huey.consumer:MainThread:Huey consumer started with 4 thread, PID 12419 at 2023-03-20 01:39:07.959481
[2023-03-20 12:39:07,959] huey.consumer                           INFO] Huey consumer started with 4 thread, PID 12419 at 2023-03-20 01:39:07.959481
[2023-03-20 12:39:07,959] INFO:huey.consumer:MainThread:Scheduler runs every 1 second(s).
[2023-03-20 12:39:07,959] huey.consumer                           INFO] Scheduler runs every 1 second(s).
[2023-03-20 12:39:07,959] INFO:huey.consumer:MainThread:Periodic tasks are enabled.
[2023-03-20 12:39:07,959] huey.consumer                           INFO] Periodic tasks are enabled.
[2023-03-20 12:39:07,959] INFO:huey.consumer:MainThread:The following commands are available:
```

## Modules

### Aggregates

In `opennem.aggregates`