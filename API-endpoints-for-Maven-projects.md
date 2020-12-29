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

<table>
<thead>
<tr>
<th align="center">Done</th>
<th>Resource</th>
<th>Method</th>
<th>Req. body</th>
<th>Query params</th>
<th>Response codes</th>
<th>Response body</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: Packages returned</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li></ul></td>
<td>
<code>
{
	"id": bigint,
	"package_name": text,
	"forge": text,
	"project_name": text,
	"repository": text,
	"created_at": timestamp,
	"version": text
}
</code>
<br /><br />
<ul>
<li>Search packages</li>
</ul>
</td>
</tr>
<tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/search</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>packageName</code>: <code>text</code>, <code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: Packages returned</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li></ul></td>
<td>
<code>
[
	{
		"id": bigint,
		"package_name": text,
		"forge": text,
		"project_name": text,
		"repository": text,
		"created_at": timestamp
	}
]
</code>
<br /><br />
<ul>
<li>All packages</li>
</ul>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}</code></td>
<td><code>GET</code></td>
<td>—</td>
<td>—</td>
<td><ul><li><code>200</code>: Package returned</li></ul></td>
<td>
<code>
[
	{
		"id": bigint,
		"package_name": text,
		"forge": text,
		"project_name": text,
		"repository": text,
		"created_at": timestamp
	}
]
</code>
<br /><br />
<ul>
<li>One package with its <a href="https://github.com/fasten-project/fasten/issues/129">latest version</a> number.</li>
</ul>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/versions</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: Package versions returned</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li></ul></td>
<td>
<code>
[
	{
		"id": bigint,
		"package_id": bigint,
		"version": text,
		"cg_generator": text,
		"created_at": timestamp,
		"metadata": jsonb
	}
]
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
{
	"id": bigint,
	"package_id": bigint,
	"version": text,
	"cg_generator": text,
	"created_at": timestamp,
	"metadata": jsonb
}
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/metadata</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
{
	"package_name": text,
	"version": text,
	"metadata": json
}
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/callgraph</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"source_id": bigint,
		"target_id": bigint
	}
]
</code>
<br /><br />
<p>Could be retrieved directly from graph DB.</p>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/rcg</code></td>
<td><code>GET</code></td>
<td>—</td>
<td>—</td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
"link to JSON RCG for downloading>"
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/package_version/{pkg_version_id}/rcg</code></td>
<td><code>GET</code></td>
<td>—</td>
<td>—</td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
"link to JSON RCG for downloading>"
</code>
</td>
</tr>
</tbody>
</table>

### Dependencies

<table>
<thead>
<tr>
<th align="center">Done</th>
<th>Resource</th>
<th>Method</th>
<th>Req. body</th>
<th>Query params</th>
<th>Response codes</th>
<th>Response body</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/deps</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"package_version_id": bigint,
		"dependency_id": bigint,
		"version_range": [
			text
		],
		"metadata": jsonb
	}
]
</code>
</td>
</tr>
</tbody>
</table>
<!--
| :hourglass_flowing_sand:<br/><sub>Not yet</sub> | `/mvn/packages/{pkg}/{pkg_ver}/deps` | `GET` | — | `limit`: `integer`, `offset`: `integer`, `resolve`: `dateTime` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`400`: Invalid timestamp</li><li>`404`: Package not found</li><li>`404`: Package version not found</li></ul> | ? | Depends on `/mvn/packages/{pkg}/{pkg_ver}/callgraph`. |
-->

### Modules

<table>
<thead>
<tr>
<th align="center">Done</th>
<th>Resource</th>
<th>Method</th>
<th>Req. body</th>
<th>Query params</th>
<th>Response codes</th>
<th>Response body</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/modules</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"id": bigint,
		"package_version_id": binint,
		"namespace": text,
		"created_at": timestamp,
		"metadata": jsonb
	}
]
</code>
</td>
</tr>
<tr>
<td align="center">&#x1F41E;<br/><sub><a href="https://github.com/fasten-project/fasten/issues/130">Unsupported encoded URI</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/modules/{namespace}/metadata</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li><li><code>404</code>: Module namespace not found</li></ul></td>
<td>
<code>
[
	{
		"package_name": text,
        "version": text,
        "namespace": text,
        "metadata": jsonb
	}
]
</code>
<br /><br />
<p>Only one element, <a href="https://github.com/fasten-project/fasten/issues/131">it won't be an array soon</a>.</p>
</td>
</tr>
<tr>
<td align="center">&#x1F41E;<br/><sub><a href="https://github.com/fasten-project/fasten/issues/130">Unsupported encoded URI</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/modules/{namespace}/files</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li><li><code>404</code>: Module namespace not found</li></ul></td>
<td>
<code>
[
	{
		"id": bigint,
		"package_version_id": bigint,
		"path": text,
		"checksum": bytea,
		"created_at": timestamp,
		"metadata": jsonb
	}
]
</code>
</td>
</tr>
<tr>
<td align="center">&#x1F41E;<br/><sub><a href="https://github.com/fasten-project/fasten/issues/130">Unsupported encoded URI</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/modules/{namespace}/callables</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li><li><code>404</code>: Module namespace not found</li></ul></td>
<td>
<code>
callables:*
</code>
<br /><br />
<p>Retrievably directly from graph DB, one-line query.</p>
</td>
</tr>
</tbody>
</table>

### Binary Modules

<table>
<thead>
<tr>
<th align="center">Done</th>
<th>Resource</th>
<th>Method</th>
<th>Req. body</th>
<th>Query params</th>
<th>Response codes</th>
<th>Response body</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">&#x2705;:warning:<br/><sub>Not tested due to missing data in KB.<br/>Also Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/binary-modules</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td><code>binary_modules:*</code></td>
</tr>
<tr>
<td align="center">&#x2705;:warning:<br/><sub>Not tested due to missing data in KB.<br/>Also Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/binary-modules/{binary}/metadata</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li><li><code>404</code>: Binary name not found</li></ul></td>
<td><code>binary_modules:metadata</code></td>
</tr>
<tr>
<td align="center">&#x2705;:warning:<br/><sub>Not tested due to missing data in KB.<br/>Also Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/binary-modules/{binary}/files</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li><li><code>404</code>: Binary name not found</li></ul></td>
<td><code>files:*</code></td>
</tr>
</tbody>
</table>

### Callables

Callable ID = module ID (package version) + FASTEN URI + other

<table>
<thead>
<tr>
<th align="center">Done</th>
<th>Resource</th>
<th>Method</th>
<th>Req. body</th>
<th>Query params</th>
<th>Response codes</th>
<th>Response body</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/callables</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
callables:*
</code>
<br /><br />
<p>Retrievably directly from graph DB, one-line query.</p>
</td>
</tr>
<tr>
<td align="center">&#x1F41E;<br/><sub><a href="https://github.com/fasten-project/fasten/issues/130">Unsupported encoded URI</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/{fasten_uri}/metadata</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li><li><code>404</code>: FASTEN URI not found</li></ul></td>
<td>
<code>
callables:metadata
</code>
</td>
</tr>
</tbody>
</table>
<!--
| :hourglass_flowing_sand:<br/><sub>Not yet</sub> | `/mvn/packages/{pkg}/{pkg_ver}/{fasten_uri}/reach` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li><li>`404`: FASTEN URI not found</li></ul> | `dependencies:dependency_id` | There should be a query for this already. |
| :hourglass_flowing_sand:<br/><sub>Not yet</sub> | `/mvn/packages/{pkg}/{pkg_ver}/{fasten_uri}/vulnerabilities` | `GET` | — | `limit`: `integer`, `offset`: `integer` | <ul><li>`200`: OK</li><li>`400`: Invalid limit value</li><li>`400`: Invalid offset value</li><li>`404`: Package not found</li><li>`404`: Package version not found</li><li>`404`: FASTEN URI not found</li></ul> | `callables:metadata` | Vulnerabilities only. |
-->

### Edges

<table>
<thead>
<tr>
<th align="center">Done</th>
<th>Resource</th>
<th>Method</th>
<th>Req. body</th>
<th>Query params</th>
<th>Response codes</th>
<th>Response body</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/edges</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td><code>edges:*</code></td>
</tr>
</tbody>
</table>

### Files

<table>
<thead>
<tr>
<th align="center">Done</th>
<th>Resource</th>
<th>Method</th>
<th>Req. body</th>
<th>Query params</th>
<th>Response codes</th>
<th>Response body</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/files</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td><code>files:*</code></td>
</tr>
</tbody>
</table>

### Resolution

<table>
<thead>
<tr>
<th align="center">Done</th>
<th>Resource</th>
<th>Method</th>
<th>Req. body</th>
<th>Query params</th>
<th>Response codes</th>
<th>Response body</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/resolve/dependencies</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>transitive</code>: <code>boolean</code>, <code>timestamp</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td><code>revisions:*</code></td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/resolve/dependents</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>transitive</code>: <code>boolean</code>, <code>timestamp</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td><code>revisions:*</code></td>
</tr>
</tbody>
</table>
