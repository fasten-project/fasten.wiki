# ToC

- [Getting started](#getting-started)
- [Endpoints](#endpoints)
    - [Packages and package versions](#packages-and-package-versions)
    - [Dependencies](#dependencies)
    - [Modules](#modules)
    - [Binary Modules](#binary-modules)
    - [Callables](#callables)
    - [Edges](#edges)
    - [Files](#files)
    - [Resolution](#resolution)
    - [Vulnerabilities](#vulnerabilities)
    - [Stitching/Integration](#stitchingintegration)
- [Lazy ingestion](#lazy-ingestion)

# Getting started

Take a look at the [documentation](https://github.com/fasten-project/fasten/tree/develop/analyzer/restapi-plugin/README.md) to see how to launch the REST server.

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
		"metadata": json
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
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
{
	"id": bigint,
	"package_id": bigint,
	"version": text,
	"cg_generator": text,
	"created_at": timestamp,
	"metadata": json
}
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/metadata</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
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
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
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
<td><code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
"link to JSON RCG for downloading"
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
"link to JSON RCG for downloading"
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
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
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
		"metadata": json
	}
]
</code>
</td>
</tr>
</tbody>
</table>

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
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"id": bigint,
		"package_version_id": binint,
		"namespace": text,
		"created_at": timestamp,
		"metadata": json
	}
]
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/modules/metadata</code></td>
<td><code>POST</code></td>
<td><code>"module namespace"</code></td>
<td><code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>404</code>: Module namespace not found</li></ul></td>
<td>
<code>
[
	{
		"package_name": text,
        "version": text,
        "namespace": text,
        "metadata": json
	}
]
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/modules/files</code></td>
<td><code>POST</code></td>
<td><code>"module namespace"</code></td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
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
		"metadata": json
	}
]
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/modules/callables</code></td>
<td><code>GET</code></td>
<td><code>"module namespace"</code></td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li><li><code>404</code>: Module namespace not found</li></ul></td>
<td>
<code>
[
	{
		"id": bigint,
		"module_id": bigint,
		"fasten_uri": text,
		"is_internal_call": boolean,
		"created_at": timestamp,
		"line_start": int,
		"line_end": int,
		"metadata": json
	}
]
</code>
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
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"package_name": text,
        "version": text,
        "name": text,
        "metadata": json
	}
]
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;:warning:<br/><sub>Not tested due to missing data in KB.<br/>Also Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/binary-modules/{binary_module}/metadata</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li><li><code>404</code>: Binary name not found</li></ul></td>
<td>
<code>
[
	{
		"package_name": text,
        "version": text,
        "name": text,
        "metadata": json
	}
]
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;:warning:<br/><sub>Not tested due to missing data in KB.<br/>Also Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/binary-modules/{binary}/files</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li><li><code>404</code>: Binary name not found</li></ul></td>
<td>
<code>
[
	{
		"id": bigint,
		"package_version_id": bigint,
		"path": text,
		"checksum": bytea,
		"created_at": timestamp,
		"metadata": json
	}
]
</code>
</td>
</tr>
</tbody>
</table>

### Callables

Callable ID = module ID (package version) + FASTEN URI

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
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"id": bigint,
		"module_id": bigint,
		"fasten_uri": text,
		"is_internal_call": boolean,
		"created_at": timestamp,
		"line_start": int,
		"line_end": int,
		"metadata": json
	}
]
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/callable/metadata</code></td>
<td><code>POST</code></td>
<td><code>"fasten uri"</code></td>
<td><code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li><li><code>404</code>: FASTEN URI not found</li></ul></td>
<td>
<code>
{
  "package_name": text,
  "version": text,
  "fasten_uri": text,
  "metadata": json
}
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/callables</code></td>
<td><code>POST</code></td>
<td><code>List of fully qualified FASTEN URIs</code></td>
<td>—</td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
{
  "<uri1>": metadata:json,
  "<uri2>": metadata:json,
  ...
}
</code>
</td>
</tr>
</tbody>
</table>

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
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"source_id": bigint,
		"target_id": bigint,
		"receivers": [
			{
				"line": int,
				"type": text,
				"receiver_uri": text
			}
		],
		"metadata": json
  	}
]
</code>
</td>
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
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>artifactRepository</code>: <code>text</code>, <code>releaseDate</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>400</code>: Invalid limit value</li><li><code>400</code>: Invalid offset value</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"id": bigint,
		"package_version_id": bigint,
		"path": text,
		"checksum": bytea,
		"created_at": timestamp,
		"metadata": json
	}
]
</code>
</td>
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
<td>
<code>
[
	{
		"id": bigint
		"artifactId": text,
		"groupId": text,
		"version": text,
		"createdAt": timestamp,
		"url": text
	}
]
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/mvn/packages/{pkg}/{pkg_ver}/resolve/dependents</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>transitive</code>: <code>boolean</code>, <code>timestamp</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"id": bigint
		"artifactId": text,
		"groupId": text,
		"version": text,
		"createdAt": timestamp,
		"url": text
	}
]
</code>
</td>
</tr>
</tbody>
</table>

### Vulnerabilities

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
<td><code>/vulnerabilities</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>attributes</code>:<code>list:text</code></td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
[ {
   "id": BIGINT,
   "external_id": TEXT,
   "statement": JSON //if attributes provided, includes only listed fields
} ]
</code>
</td>
</tr>

<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/vulnerabilities/{external_id}</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>attributes</code>:<code>list:text</code></td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
{
   "id": BIGINT,
   "external_id": TEXT,
   "statement": JSON //if attributes provided, includes only listed fields
}
</code>
</td>
</tr>

<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/vulnerabilities/{external_id}/purls</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
[{
   "vulnerability_id": BIGINT
   "purl": TEXT,
   "package_name": TEXT,
   "package_version": TEXT,
   "forge": TEXT
}]
</code>
</td>
</tr>

<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/vulnerabilities/{external_id}/callables</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code></td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
[{
   "fasten_uri": TEXT,
   "callable_id": BIGINT
}]
</code>
</td>
</tr>

<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/vulnerabilities/coordinates</code></td>
<td><code>POST</code></td>
<td>List of Maven coordinates</td>
<td><code>attributes</code>:<code>list:text</code></td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
[{
   "$coordinate":"[{
                      "id": BIGINT,
                      "external_id": TEXT,
                      "statement": JSON //if attributes provided, includes only listed fields
                   }]"
}]
</code>
</td>
</tr>

<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/packages/{pkg}/{pkg_version}/vulnerabilities</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>limit</code>: <code>integer</code>, <code>offset</code>: <code>integer</code>, <code>attributes</code>:<code>list:text</code></td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
[ {
   "id": BIGINT,
   "external_id": TEXT,
   "statement": JSON //if attributes provided, includes only listed fields
} ]
</code>
</td>
</tr>
</tbody>
</table>


### Stitching/Integration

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
<td><code>/callable_uris</code></td>
<td><code>POST</code></td>
<td><code>List of GIDs (callable IDs)</code></td>
<td>—</td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
{
	"gid1": full_fasten_uri:text,
	"gid2": full_fasten_uri:text,
	...
}
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/metadata/callables</code></td>
<td><code>POST</code></td>
<td><code>List of full FASTEN URIs</code></td>
<td><code>allAttributes</code>: <code>boolean</code>, <code>attributes</code>: <code>list:text</code></td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
{
	"fasten_uri1": callable_metadata:json,
	"fasten_uri2": callable_metadata:json,
	...
}
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/resolve_dependencies</code></td>
<td><code>POST</code></td>
<td><code>List of Maven coordinates (dependencies)</code></td>
<td>—</td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
{
	"nodes": [
		node_id:bigint
	],
	"edges": [
		[
			source_id:bigint,
			target_id:bigint
		],
		...
	]
}
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/__INTERNAL__/packages/{pkg_version_id}/directedgraph</code></td>
<td><code>GET</code></td>
<td><code>—</code></td>
<td><code>needStitching</code>: <code>boolean</code>, <code>timestamp</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
{
	"nodes": [
		node_id:bigint
	],
	"edges": [
		[
			source_id:bigint,
			target_id:bigint
		],
		...
	]
}
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/__INTERNAL__/packages/{pkg}/{pkg_ver}/vulnerabilities</code></td>
<td><code>GET</code></td>
<td><code>—</code></td>
<td><code>precise</code>: <code>boolean</code></td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>
<code>
{
    "<vulnerability1>": [
        {"id": <callable_id>, "fasten_uri": "<callable uri>"},
        ...
    ],
    "vulnerability2": [...]
}
</code>
</td>
</tr>
<tr>
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/__INTERNAL__/ingest/batch</code></td>
<td><code>POST</code></td>
<td><code>[
  {
    "groupId": "...",
    "artifactId": "...",
    "version": "...:,
    "artifactRepository": "...",   // Optional! Default is Maven Central repository
    "releaseDate": 1417709863000   // Optional! POMAnalyzer will try to automatically find the release date if not provided
  }
]</code></td>
<td>-</td>
<td><ul><li><code>200</code>: OK</li></ul></td>
<td>-</td>
</tr>
</tbody>
</table>

# Lazy ingestion

Every endpoint that has `{pkg}/{pkg_version}` in the URL also support the lazy ingestion. This means that if the requested artifact is not found in the database, this artifact will be added to the processing queue i.e. the pipeline input.

## Workflow example

When sending the request to the following URL for the first time `GET /mvn/packages/junit:junit/4.12`, the artifact will not be found and 201 CREATED will be sent as a response. Later, when the processing have completed, sending the same request will result in successfully obtaining the requested information (200 OK).
However, before ingesting the artifact, it is checked for existence in the given artifact repository (or default repository - Maven Central). If the artifact is not found there, the user might have mistyped the artifact's name or repository, therefore a 400 BAD REQUEST response is returned.

## Different artifact repositories

Lazy ingestion also supports retrieving artifacts from repositories other than Maven Central. Each lazy ingestion endpoint has optional `artifactRepository` request parameter. Your artifact repository base URL must be passed there.

Example: `GET /mvn/packages/android.arch.code:common/1.1.1?artifactRepository=https://dl.google.com/android/maven2/`

If `artifactRepository` is not specified then it is assumed to have the default value of Maven Central Repository (`https://repo.maven.apache.org/maven2/`).

Also, if the release date of the artifact is known, it can be passed to the same request as another optional parameter `releaseDate: long`. If `releaseDate` is not specified then POMAnalyzer will try to automatically retrieve it from the artifact repository by looking at the `Last-Modified` header of the POM file.
