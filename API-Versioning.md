### Interface

Let's separate the interface and implementation of API versioning. PostgREST inspects the `Accept` header to decide the version of a resource to serve. There is no change to the URL. ([Why not?](http://begriffs.com/posts/2014-02-10-api-versioning-best-practices-no-really.html)) For instance in

```HTTP
Accept: application/vnd.you.com+json; version=2
```

the version is two. For now the server actually ignores the other part as it currently supports only JSON. If the version (or the entire header) is absent the version defaults to one. Versions must be specified as positive integers only. Semantic versioning with minor versions and patches is less important for an API than for local software packages because as long as no breaking changes happen your client can enjoy auto-upgrades.

### Implementation

Requests for `/foo` with version _n_ get translated internally to `n.foo`, meaning the view (or table) `foo` in schema `n`. An existing database is unlikely to have schemas named 1, 2 etc, so the first step in using PostgREST on an existing database is to add the schema 1 and create views in it that refer to underlying tables. This should handle both read and write operations because Postgres 9 supports auto-updatable views.

### Releasing a new version

Suppose you want to release a new version, version 2 say, where the `/foo` resource introduces a breaking change, `/bar` is removed and the other resources behave as they used to. You would do this by adding a new schema with overriding views and modifying the schema search path.

