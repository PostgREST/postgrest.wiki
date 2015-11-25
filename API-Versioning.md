## DEPRECATION WARNING

PostgREST v0.3 changes how versioning works. The new docs are available at [http://postgrest.com/admin/versioning](http://postgrest.com/admin/versioning/).

For additional support please visit the project [chat room](https://gitter.im/begriffs/postgrest).


***


### Interface

Let's separate the interface and implementation of API versioning. PostgREST inspects the `Accept` header to decide the version of a resource to serve. There is no change to the URL. ([Why not?](http://begriffs.com/posts/2014-02-10-api-versioning-best-practices-no-really.html)) For instance in

```HTTP
Accept: application/vnd.you.com+json; version=2
```

the version is two. For now the server actually ignores the other part as it currently supports only JSON. If the version (or the entire header) is absent the version defaults to one. Versions must be specified as positive integers only. Semantic versioning with minor versions and patches is less important for an API than for local software packages because as long as no breaking changes happen your client can enjoy auto-upgrades.

### Implementation

Requests for `/foo` with version _n_ get translated internally to `n.foo`, meaning the view (or table) `foo` in schema `n`. An existing database is unlikely to have schemas named 1, 2 etc, but you can choose to designate an existing schema as version 1 with the `--v1schema` command line argument.

### Releasing a new version

Suppose you want to release a new version, version 2 say, where the `/foo` resource introduces a breaking change, `/bar` is removed and the other resources behave as they used to. You would do this by adding a new schema, adding the overriding views, and modifying the schema search path.

```SQL
CREATE SCHEMA "2";
GRANT USAGE ON SCHEMA "2" TO PUBLIC;
ALTER DATABASE your_db SET search_path = "2", "1";
```

To override `1.foo` create a `2.foo`:

```SQL
CREATE OR REPLACE VIEW "2".foo AS
  -- ... your view 

```

OK, we've seen how to override `/foo` but how do we remove `/bar`? The trick will be to override it but do so with a view that simulates a table-not-found exception. We'll need a helper function:

```SQL
CREATE FUNCTION "2".hide_view() RETURNS void LANGUAGE plpgsql AS
$BODY$  
BEGIN
  RAISE undefined_table;
END;
$BODY$
```

Then create `2.bar` to call the function and hence make requests for version two of `/bar` return HTTP status 404.

```SQL
CREATE OR REPLACE VIEW "2".bar AS 
 SELECT 1 FROM "2".hide_view()
```