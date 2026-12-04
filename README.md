# Spring Boot Recipe Application

[![Maven Build](https://github.com/dboeckli/sfg-recipe/actions/workflows/maven-build.yml/badge.svg)](https://github.com/dboeckli/sfg-recipe/actions/workflows/maven-build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_sfg-recipe&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=dboeckli_sfg-recipe)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_sfg-recipe&metric=coverage)](https://sonarcloud.io/summary/new_code?id=dboeckli_sfg-recipe)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_sfg-recipe&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_sfg-recipe)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_sfg-recipe&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_sfg-recipe)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_sfg-recipe&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_sfg-recipe)

This application is a Spring Boot-based recipe management system. It includes a web interface accessible at `localhost:8080`, built using Bootstrap for styling and Thymeleaf for server-side templating. The application uses an H2 in-memory database to store and retrieve recipe data.

## Features

- Web interface accessible at `http://localhost:8080` or `http://localhost:30080`
- Responsive design using Bootstrap
- Server-side rendering with Thymeleaf
- Data persistence using H2 in-memory database

## Architecture Overview

```mermaid
graph LR
    Client(["🌐 Browser"])

    subgraph App ["sfg-recipe :8080 / NodePort 30080"]
        UI["Thymeleaf + Bootstrap\nWeb UI"]
        MVC["Spring MVC\nController"]
        Service["RecipeService"]
        Repo["Spring Data JPA\nRepositories"]
        Actuator["Actuator\nHealth / Metrics / Info"]
    end

    subgraph Observability ["Observability"]
        OTel["Micrometer + OpenTelemetry\nTracing & Contextual Logging"]
    end

    subgraph Databases ["Databases"]
        H2[("H2\nIn-Memory")]
    end

    Client <-->|"HTTP"| UI
    Client <-->|"/actuator/*"| Actuator
    UI --> MVC
    MVC --> Service
    Service --> Repo
    Repo <--> H2
    MVC -.-> OTel
    Service -.-> OTel
    Actuator -.-> OTel
```

## Sandbox (local dev environment)

The sandbox is provisioned by the [opencode-sandbox-kit](https://codeberg.org/dboeckli/opencode-sandbox-kit)
and runs as a Docker container (MicroVM). It mounts this repo, starts the agent, and connects the
IntelliJ MCP server.

### Start the sandbox (OpenCode)

```powershell
sbx run docker.io/domboeckli/sbx-opencode:latest `
    --skills=off `
    --static-mcp idea,k8s,docker `
    . `
    "C:\development\maven-repo:ro"
```

### Sandbox quirk

The sandbox mounts the repo via filesystem passthrough, which blocks symlinks — Spotless's
`npm install` (prettier) fails with `EPERM` unless npm skips bin links. The kit sets
`npm_config_bin_links=false` globally, so no manual export is needed inside the kit sandbox. On a
normal host (Windows/CI) this does not apply.

## Build project

During `./mvnw install` a Docker image is built locally (it is **not** pushed to a registry).
Its name is `local/sfg-recipe:<chart-version>` (e.g. `local/sfg-recipe:0.0.1-snapshot.<git-sha>`)
with the additional tag `local/sfg-recipe:development`.

### Deployment with Helm

Be aware that we are using a different namespace here (not default).

To run maven filtering for destination target/helm

```bash
./mvnw clean install -DskipTests
```

Go to the directory where the tgz file has been created after 'mvn install'

```powershell
cd target/helm/repo
```

unpack

```powershell
$file = Get-ChildItem -Filter sfg-recipe-chart-*.tgz | Select-Object -First 1
tar -xvf $file.Name
```

install

```powershell
$APPLICATION_NAME = "sfg-recipe"
$CHART_DIR = "$APPLICATION_NAME-chart"
helm upgrade --install $APPLICATION_NAME ./$CHART_DIR --namespace sfg-recipe --create-namespace --wait --timeout 8m --debug --render-subchart-notes
```

show logs

```powershell
kubectl get pods -l app.kubernetes.io/name=$APPLICATION_NAME -n sfg-recipe
```

replace $POD with pods from the command above

```powershell
kubectl logs $POD -n sfg-recipe --all-containers
```

test

```powershell
helm test $APPLICATION_NAME --namespace sfg-recipe --logs
```

uninstall

```powershell
helm uninstall $APPLICATION_NAME --namespace sfg-recipe
```

delete all

```powershell
kubectl delete all --all -n sfg-recipe
```

create busybox sidecar

```powershell
kubectl run busybox-test --rm -it --image=busybox:1.36 --namespace=sfg-recipe --command -- sh
```

You can use the actuator REST call to verify the deployment via the NodePort 30080:

```powershell
curl http://localhost:30080/actuator/health
```

Ready-made requests for all actuator endpoints are in `httpRequests/actuator.http` (use the `k8s`
environment, port 30080).

## Credits

Many thanks to **John Thompson** ([@springframeworkguru](https://github.com/springframeworkguru), [springframework.guru](https://springframework.guru))
for his excellent Spring Framework / Spring Boot courses on Udemy.
