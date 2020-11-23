# ToC

- [Getting started](#getting-started)
    - [Useful links](#useful-links)
- [Endpoints](#endpoints)
    - [Packages and package versions](#packages-and-package-versions)
    - [Dependencies](#dependencies)
    - [Modules](#modules)
    - [Binary Modules](#binary-modules)
    - [Callables](#callables)
    - [Edges](#edges)
    - [Files](#files)

# Getting started

Take a look at the [documentation](https://github.com/fasten-project/fasten/blob/kbapi/analyzer/restapi-plugin/README.md) to see how to launch the REST server.

### Useful links

- [Branch](https://github.com/fasten-project/fasten/tree/kbapi)
- [Documentation](https://github.com/fasten-project/fasten/blob/kbapi/analyzer/restapi-plugin/README.md)
- [(Draft) PR](https://github.com/fasten-project/fasten/pull/80)

# Endpoints

### Packages and package versions

| Done | Resource | Method | Req. body | Query params | Response codes | Response body | Notes |
|:-:|-|-|-|-|-|-|-|
| :heavy_check_mark:<br/><sub>Missing:<br/> tests</sub> | `/mvn/packages/{pkg}` | `GET` | — | — | <ul><li>`200`: Package returned</li><li>`404`: Package not found</li></ul> | `package:*` ∪ `package_version:version` (last) | — |
| :heavy_check_mark:<br/><sub>Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/versions` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: Package versions returned</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li></ul> | `package_versions:*` | — |
| :heavy_check_mark:<br/><sub>Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | `package_versions:*` | — |
| :heavy_check_mark:<br/><sub>Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}/metadata` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | `package_versions:metadata` | — |
| :heavy_check_mark:<br/><sub>Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}/callgraph` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | `edges:(source_id, target_id)` | Could be retrieved directly from graph DB |
<!--
| :hourglass_flowing_sand:<br/><sub>Not yet</sub> | `/mvn/packages/{pkg}/{pkg_ver}/callgraph` | `GET` | — | `limit`: `integer`, `offset`: `integer`, `resolve`: `dateTime`, `full`: `boolean` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`400`: Invalid timestamp</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | ? | Graph stichting is a WIP. Will be retrievable through a simple `mvn` call. |
| :hourglass_flowing_sand:<br/><sub>Not yet</sub> | `/mvn/packages/{pkg}/{pkg_ver}/vulnerabilities` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | `callables:metadata` | — |
-->

### Dependencies

| Done | Resource | Method | Req. body | Query params | Response codes | Response body | Notes |
|:-:|-|-|-|-|-|-|-|
| :heavy_check_mark:<br/><sub>Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}/deps` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | `dependencies:*` | — |
<!--
| :hourglass_flowing_sand:<br/><sub>Not yet</sub> | `/mvn/packages/{pkg}/{pkg_ver}/deps` | `GET` | — | `limit`: `integer`, `offset`: `integer`, `resolve`: `dateTime` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`400`: Invalid timestamp</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | ? | Depends on `/mvn/packages/{pkg}/{pkg_ver}/callgraph`. |
-->

### Modules

| Done | Resource | Method | Req. body | Query params | Response codes | Response body | Notes |
|:-:|-|-|-|-|-|-|-|
| :heavy_check_mark:<br/><sub>Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}/modules` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | `modules:*` | — |
| :beetle::warning:<br/><sub>Unsupported encoded URI</sub> | `/mvn/packages/{pkg}/{pkg_ver}/modules/{namespace}/metadata` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li><li>`404`: Module namespace not found</li></ul> | `modules:metadata` | — |
| :beetle::warning:<br/><sub>Unsupported encoded URI</sub> | `/mvn/packages/{pkg}/{pkg_ver}/modules/{namespace}/files` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li><li>`404`: Module namespace not found</li></ul> | `files:*` | — |

### Binary Modules

| Done | Resource | Method | Req. body | Query params | Response codes | Response body | Notes |
|:-:|-|-|-|-|-|-|-|
| :heavy_check_mark::warning:<br/><sub>Not tested due to missing data in KB.<br/>Also Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}/binary-modules` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | `binary_modules:*` | — |
| :heavy_check_mark::warning:<br/><sub>Not tested due to missing data in KB.<br/>Also Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}/binary-modules/{binary}/metadata` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li><li>`404`: Binary name not found</li></ul> | `binary_modules:metadata` | — |
| :heavy_check_mark::warning:<br/><sub>Not tested due to missing data in KB.<br/>Also Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}/binary-modules/{binary}/files` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li><li>`404`: Binary name not found</li></ul> | `files:*` | — |

### Callables

Callable ID = module ID (package version) + FASTEN URI + other

| Done | Resource | Method | Req. body | Query params | Response codes | Response body | Notes |
|:-:|-|-|-|-|-|-|-|
| :heavy_check_mark:<br/><sub>Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}/callables` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | `callables:*` | Retrievably directly from graph DB, one-line query. |
| :beetle::warning:<br/><sub>Unsupported encoded URI</sub> | `/mvn/packages/{pkg}/{pkg_ver}/{fasten_uri}/metadata` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li><li>`404`: FASTEN URI not found</li></ul> | `callables:metadata` | All metadata. |
<!--
| :hourglass_flowing_sand:<br/><sub>Not yet</sub> | `/mvn/packages/{pkg}/{pkg_ver}/{fasten_uri}/reach` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li><li>`404`: FASTEN URI not found</li></ul> | `dependencies:dependency_id` | There should be a query for this already. |
| :hourglass_flowing_sand:<br/><sub>Not yet</sub> | `/mvn/packages/{pkg}/{pkg_ver}/{fasten_uri}/vulnerabilities` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li><li>`404`: FASTEN URI not found</li></ul> | `callables:metadata` | Vulnerabilities only. |
-->

### Edges

| Done | Resource | Method | Req. body | Query params | Response codes | Response body | Notes |
|:-:|-|-|-|-|-|-|-|
| :heavy_check_mark:<br/><sub>Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}/edges` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | `edges:*` | Edge IDs not stored in graph DB, hence SQL query is needed. |

### Files

| Done | Resource | Method | Req. body | Query params | Response codes | Response body | Notes |
|:-:|-|-|-|-|-|-|-|
| :heavy_check_mark:<br/><sub>Missing:<br/> tests</sub> | `/mvn/packages/{pkg}/{pkg_ver}/files` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | `files:*` | — |
