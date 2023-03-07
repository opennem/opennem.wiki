## Local Build 

The `scripts` folder in the base `opennem` repository contains a `make_release.sh` script. The script executes all tests, linters, tags a new release version in `pyproject.toml` and uses this version to create a new git tag, and it will push both `master` and that tag.

```sh
$ ./scripts/make_release
```

OpenNEM follows [semantic versioning](https://semver.org/).


By default it will bump a pre-release version, ie. the local version `3.12.0-alpha.0` will become `3.12.0-alpha.1`

It accepts a parameter for bumping major, minor and patch releases, ex. These are just parameters to the `poetry` `version` command, more details [at the documentation for that command](https://python-poetry.org/docs/cli/#version)

```sh
$ ./scripts/make_release patch
```

Will bump `3.12.0-alpha.1` to `3.12.0`. Running with `minor` will bump it to `3.13.0`, etc. 

## Build Actions

On push to master, any tag or any pull release the GitHub actions for the project will trigger. The [docker build action](https://github.com/opennem/opennem/blob/master/.github/workflows/dockerimage.yml) will build a docker image for both `x86` and `arm64` architectures and push them to the GitHub package repository at `docker.pkg.github.com`

![image](https://user-images.githubusercontent.com/39009487/223561354-bc56250f-3e7d-4bf7-bc7d-27a3536df8ce.png)

The full image path is:

`docker.pkg.github.com/opennem/opennem/opennem`

The `latest` docker tag is always the most recent release.

```sh
$ docker pull docker.pkg.github.com/opennem/opennem/opennem
```

To pull the latest image

## Server releases

The `opennem/infra/stacks` folder contains the various `docker compose` stacks for `dev`, `staging` and `production`. To deploy a version specify the `VERSION` environment variable and bring the docker stack up.

```sh
❯ VERSION=latest docker-compose up -d
[+] Running 22/22
 ⠿ worker Pulled                                                                                                                                                                                              14.6s
 ⠿ api Pulled                                                                                                                                                                                                 14.7s
   ⠿ f2f58072e9ed Already exists                                                                                                                                                                               0.0s
   ⠿ 5c8cfbf51e6e Already exists                                                                                                                                                                               0.0s
   ⠿ aa3a609d1579 Already exists                                                                                                                                                                               0.0s
   ⠿ 094e7d9bb04e Already exists                                                                                                                                                                               0.0s
   ⠿ 2cbfd734f382 Already exists                                                                                                                                                                               0.0s
   ⠿ aa86ac293d0f Already exists                                                                                                                                                                               0.0s
   ⠿ 32d1faaefc30 Already exists                                                                                                                                                                               0.0s
   ⠿ 2ccd92605074 Already exists                                                                                                                                                                               0.0s
   ⠿ 9a35eb2be5d4 Already exists                                                                                                                                                                               0.0s
   ⠿ feb1079ca71b Pull complete                                                                                                                                                                                2.4s
   ⠿ bbda55510c47 Pull complete                                                                                                                                                                                2.8s
   ⠿ 7e0b328d8c73 Pull complete                                                                                                                                                                                3.1s
   ⠿ a444dee41b9b Pull complete                                                                                                                                                                                3.6s
   ⠿ 90351d48ab37 Pull complete                                                                                                                                                                                3.9s
   ⠿ 2f18e268e8cc Pull complete                                                                                                                                                                                8.2s
   ⠿ dd6cf4ff9011 Pull complete                                                                                                                                                                                8.3s
   ⠿ cdfd32a0afca Pull complete                                                                                                                                                                                8.8s
   ⠿ 7cd42c86b20c Pull complete                                                                                                                                                                                9.3s
   ⠿ 981634d91590 Pull complete                                                                                                                                                                                9.5s
   ⠿ 956463af109b Pull complete                                                                                                                                                                                9.8s
[+] Running 4/4
 ⠿ Container opennem-traefik-1  Running                                                                                                                                                                        0.0s
 ⠿ Container opennem-redis-1    Started                                                                                                                                                                       39.4s
 ⠿ Container opennem-worker-1   Started                                                                                                                                                                       20.2s
 ⠿ Container opennem-api-1      Started                                                                                                                                                                       20.5s
```

## Verifying

The running version can be verified on the API in each JSON return envelope and [on the documentation site](https://api.dev.opennem.org.au/docs):

<img width="467" alt="image" src="https://user-images.githubusercontent.com/39009487/223561884-ba3207b4-5e99-4123-92bc-87353d0d04d6.png">


and in the footer of the frontend:

<img width="284" alt="image" src="https://user-images.githubusercontent.com/39009487/223561771-610c9b4f-6a86-4bf7-8f61-be7fc74b1ead.png">


