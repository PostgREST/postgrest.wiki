## DEPRECATION WARNING

PostgREST v0.3 changes how routing works. The new docs are available at [http://postgrest.com/api/reading/](http://postgrest.com/api/reading/).

For additional support please visit the project [chat room](https://gitter.im/begriffs/postgrest).


***

### URLs

The list of accessible tables and views is returned at:

```HTTP
GET /
```

Every view and table accessible by the active db role is exposed in a one-level deep route. The full contents of table `people` is returned at:

```HTTP
GET /people
```

There are no `deeply/nested/routes`. Each route provides `OPTIONS`, `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` verbs depending entirely on database permissions. (POST data must be JSON, not `x-www-form-urlencoded`.)

This means you don't have to create "models," "controllers," or security logic. If you want a new resource `/foo`, just create a new table or view called `foo` in a schema named after the current version number, starting at "1". For more details about versioning and the schemas see [this](https://github.com/begriffs/postgrest/wiki/API-Versioning).

### Filtering Rows

Any column in a table can be filtered or ordered through URL query parameters. For instance, to return people aged under 13 years old:

```HTTP
GET /people?age=lt.13
```

Adding multiple parameters conjoins the conditions:

```HTTP
GET /people?age=lt.13&student=eq.true
```

These operators are available:

<table>
<thead>
<tr><th>abbreviation</th><th>meaning</th></tr>
</thead>
<tbody>
<tr><td><code>eq</code></td><td>equals</td></tr>
<tr><td><code>gt</code></td><td>greater than</td></tr>
<tr><td><code>lt</code></td><td>less than</td></tr>
<tr><td><code>gte</code></td><td>greater than or equal</td></tr>
<tr><td><code>lte</code></td><td>less than or equal</td></tr>
<tr><td><code>neq</code></td><td>not equal</td></tr>
<tr><td><code>like</code></td><td>LIKE operator (use * in place of %)</td></tr>
<tr><td><code>ilike</code></td><td>ILIKE operator (use * in place of %)</td></tr>
<tr><td><code>@@</code></td><td>full-text search using <code>to_tsquery</code></td></tr>
<tr><td><code>is</code></td><td>checking for exact equality (null,true,false)</td></tr>
<tr><td><code>isnot</code></td><td>checking for exact inequality</td></tr>
<tr><td><code>in</code></td><td>one of a list of values e.g. `?a=in.1,2,3`</td></tr>
<tr><td><code>notin</code></td><td>none of a list of values e.g. `?a=notin.1,2,3`</td></tr>
</tbody>
</table>

To negate any operator prefix it with `not` like `?a=not.eq=2`. The custom negative operators like `neq` are deprecated and will be removed in version three.

For more complicated conditions, joins, or statistical functions you will have to create a new view in the database.

### Filtering Columns

You can customize which columns are returned using the `select` parameter:

```HTTP
GET /people?select=age,height,weight
```

To cast the column types, add a double colon

```HTTP
GET /people?select=age::text,height,weight
```

Not all type coercions are possible, and you will get an error describing any problems from selection or type casting.

### Ordering

The reserved word `order` applies an `ORDER BY` clause.  It uses a comma-separated list of columns and directions:

```HTTP
GET /people?order=age.desc,height.asc
```

If no direction is specified it defaults to descending order:

```HTTP
GET /people?order=age
```

If you care where nulls are sorted, add `nullsfirst` or `nullslast`:

```HTTP
GET /people?order=age.nullsfirst
```

If you happen to have a field called `order` it can't be accessed this way.

### JSON columns

PostgreSQL >=9.4.2 supports native JSON columns and can even index them by internal keys using the `jsonb` column type. PostgREST allows you to filter results by internal JSON object values. Use the single- and double-arrows to path into and obtain values, e.g.

```HTTP
GET /stuff?json_col->a->>b=eq.2
```

This query finds rows in `stuff` where `json_col->'a'->>'b'` is equal to 2 (or "2" -- it coerces as needed). The final arrow must be the double kind, `->>`, or else PostgREST will not attempt to look inside the JSON.

### Single Inserts

To create a row in a database table post a JSON object whose keys are the names of the columns you would like to create. Missing keys will be set to default values if they are defined.

```HTTP
POST /table_name
{ "col1": "value1", "col2": "value2" }
```

The response will include a `Location` header describing where to find the new object. If you would like to get the full object back from your post, include the header `Prefer: return=representation`. That way you won't have to make another HTTP call to discover created properties such as an object ID.

### Bulk Inserts

While regular insertion uses JSON to encode the value, bulk insertion uses CSV. Simply post to a table route with `Content-Type: text/csv` and include the names of the columns as the first row. For instance

```HTTP
POST /people
name,age,height
J Doe,62,70
Jonas,10,55
```

An empty field (`,,`) is coerced to an empty string and the reserved word `NULL` is mapped to the SQL null value. Note that there should be no spaces between the column names and commas.

### Bulk Updates

To change parts of a row or rows use the `PATCH` verb. For instance, here is how to mark all young people as children.

```HTTP
PATCH /people?age=lt.13
{
  "person_type": "child"
}
```

This affects any rows matched by the url param filters, overwrites any fields specified in in the payload JSON and leaves the other fields unaffected. Note that although the payload is not in the JSON patch format specified by [RFC6902](https://tools.ietf.org/html/rfc6902), HTTP does not specify which patch format to use. Our format is more pleasant, meant for basic field replacements, and not at all "incorrect."

### Limiting and counting

PostgREST uses HTTP range headers for limiting and describing the size of results. Every response contains the current range and total results (unless ```count=none``` is used in a ```Prefer``` header):

```
Range-Unit: items
Content-Range → 0-14/15
```

This means items zero through fourteen are returned out of a total of fifteen -- i.e. all of them. This information is available in every response and can help you render pagination controls on the client. This is a RFC7233-compliant solution that keeps the response JSON cleaner.

The client can set the limit and offset of a request by setting the `Range` header. Translate the limit and offset into a range. To request the first five elements, use these headers:

```
Range-Unit: items
Range: 0-4
```

You can also use open-ended ranges for an offset with no limit: `Range: 10-`.

Sometimes knowing the total row count of a query is unnecessary and only adds extra cost to the database query. So you can skip the count total using a ```Prefer``` header as:

```
Prefer: count=none
```

So the PostgREST response will be something like:

```
Range-Unit: items
Content-Range → 0-14/*
```

### CSV

Query responses default to JSON but you can get them in CSV as well. Just make your request with the header

```HTTP
Accept: text/csv
```

### Stored Procedures

Be careful with this feature, in many cases there are alternatives. But if you do want to call a stored procedure, it is accessible at

```HTTP
POST /rpc/proc_name
```

If you include a JSON object in the request payload PostgREST will set a [named argument](http://www.postgresql.org/docs/9.4/static/sql-syntax-calling-funcs.html#SQL-SYNTAX-CALLING-FUNCS-NAMED) for each key/value of the object. CSV responses are not supported, only JSON.