### URLs

Every view and table accessible by the active db role is exposed in a one-level deep route. There are no `deeply/nested/routes`. Each route provides `OPTIONS`, `GET`, `POST`, `PUT`, and `DELETE` verbs depending entirely on database permissions. (POST data must be JSON, not `x-www-form-urlencoded`.)

This means you don't have to create "models," "controllers," or security logic. If you want a new resource `/foo`, just create a new table or view called `foo` in a schema named after the current version number, starting at "1". For more details about versioning and the schemas see [this](https://github.com/begriffs/postgrest/wiki/API-Versioning).

### Filtering and ordering

Any column in a table can be filtered or ordered through URL query parameters. For instance to find all children in a `/people` route you might request

```HTTP
GET /people?age=lt.13
```

which retrieves everyone who is less than thirteen years old. Adding multiple params conjoins the conditions. The available operators are

<table>
<thead>
<tr><th>abbreviation</th><th>meaning</th></tr>
</thead>
<tbody>
<tr><td>eq</td><td>equals</td></tr>
<tr><td>gt</td><td>greater than</td></tr>
<tr><td>lt</td><td>less than</td></tr>
<tr><td>gte</td><td>greater than or equal</td></tr>
<tr><td>lte</td><td>less than or equal</td></tr>
<tr><td>neq</td><td>not equal</td></tr>
</tbody>
</table>

For more complicated conditions, joins, or statistical functions you will have to create a new view in the database.

One of the param words is reserved, and that is `order`. It's a reserved word in SQL too so you probably wouldn't want to name a column that anyway. It uses a comma-separated list of columns and directions like so

```HTTP
GET /people?order=age.desc,height.asc
```

If no direction is specified it defaults to descending order, e.g. this is valid

```HTTP
GET /people?order=age
```

### Limiting

PostgREST uses HTTP range headers for limiting and describing the size of results. Every response contains the current range and total results:

```
Range-Unit: items
Content-Range → 0-14/15
```

This means items zero through fourteen are returned out of a total of fifteen -- i.e. all of them. This information is available in every response and can help you render pagination controls on the client. This is a RFC7233-compliant solution that keeps the response JSON cleaner.

To request limits and offsets translate into ranges and then set the request headers

```
Range-Unit: items
Range: 0-4
```

You can also use open-ended ranges for an offset with no limit: `Range: 10-`.