# ToC

- [Getting started](#getting-started)
- [Endpoints](#endpoints)
    - [Resolution](#resolution)

# Getting started

Take a look at the [documentation](https://github.com/fasten-project/fasten/tree/develop/analyzer/restapi-plugin/README.md) to see how to launch the REST server.

# Endpoints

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
<td><code>/pypi/packages/{pkg}/{pkg_ver}/resolve/dependents</code></td>
<td><code>GET</code></td>
<td>—</td>
<td><code>transitive</code>: <code>boolean</code>, <code>timestamp</code>: <code>long</code></td>
<td><ul><li><code>200</code>: OK</li><li><code>404</code>: Package not found</li><li><code>404</code>: Package version not found</li></ul></td>
<td>
<code>
[
	{
		"id": bigint
		"package": text,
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
<td align="center">&#x2705;<br/><sub>Missing:<br/> <a href="https://github.com/fasten-project/fasten/issues/89">tests</a></sub></td>
<td><code>/pypi/packages/{pkg}/{pkg_ver}</code></td>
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
</tbody>
</table>
