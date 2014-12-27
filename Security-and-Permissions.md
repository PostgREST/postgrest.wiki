### Scaffolding roles

PostgREST supports both anonymous and authenticated access. It requires information about two database roles (not necessarily distinct) to operate.

The first is the anonymous role, the role used to execute all database queries for users who do not specify HTTP authentication headers. To set access for anonymous users, create a database role with the desired permissions and specify it with the `--anonymous` command line argument.

All other users route through the "authenticator" role, which is created with enough database privileges to be able to `SET ROLE` to the other users. It is specified by the `--db-user` command line argument.

### Example scenarios

To support HTTP authentication you need to create a schema and table that PostgREST will use to associate external logins with internal roles. Run these commands in the database to set things up:

```SQL
CREATE SCHEMA postgrest;
SET search_path = postgrest, pg_catalog;

CREATE TABLE postgrest.auth (
  id character varying NOT NULL,
  rolname name NOT NULL,
  pass character(60) NOT NULL,
  CONSTRAINT auth_pkey PRIMARY KEY (id)
) WITH ( OIDS=FALSE );

CREATE FUNCTION check_role_exists() RETURNS trigger
    LANGUAGE plpgsql
    AS $$
begin 
if not exists (select 1 from pg_roles as r where r.rolname = new.rolname) then
   raise foreign_key_violation using message = 'Cannot create user with unknown role: ' || new.rolname;
   return null;
 end if;
 return new;
end
$$;

CREATE CONSTRAINT TRIGGER ensure_auth_role_exists
  AFTER INSERT OR UPDATE
  ON postgrest.auth
  FOR EACH ROW
  EXECUTE PROCEDURE postgrest.check_role_exists();
```

Rather than having the database do password hashing for us, PostgREST does it all internally with bcrypt so that no plaintext passwords can leak into the server logs.

Now let's consider how we might implement various security scenarios.

#### Read-only access to everything for everyone

Quite easy really, you don't even need to create the auth table. Just create a role with read-only access to some or all tables in a schema:

```SQL
CREATE ROLE anon NOLOGIN;
GRANT USAGE ON SCHEMA "1" TO anon;
GRANT SELECT ON ALL TABLES IN SCHEMA "1" TO anon;
```

The reason for the schema called "1" can be found in the [versioning guide](https://github.com/begriffs/postgrest/wiki/API-Versioning).

#### Read-only access but with a superuser

#### Collaborative site where authors can access only own content
