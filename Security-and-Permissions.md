## DEPRECATION WARNING

PostgREST v0.3 changes how security works. The new docs are available at [http://postgrest.com/admin/security](http://postgrest.com/admin/security/).

For additional support please visit the project [chat room](https://gitter.im/begriffs/postgrest).


***

### Scaffolding roles

PostgREST supports both anonymous and authenticated access. It requires information about two database roles (not necessarily distinct).

The first is the anonymous role, the role used to execute all database queries for users who do not specify HTTP authentication headers. To set access for anonymous users create a database role with the desired permissions and specify it with the `--anonymous` command line argument.

All other users route through the "authenticator" role which is created with enough database privileges to be able to `SET ROLE` to the other users. It is specified by the `--db-user` command line argument.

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

#### Scenario: Read-only access to everything for everyone

Quite easy really, you don't even need to create the auth table. Just create a role with read-only access to some or all tables in a schema:

```SQL
CREATE ROLE anon NOLOGIN;
GRANT USAGE ON SCHEMA "1" TO anon;
GRANT SELECT ON ALL TABLES IN SCHEMA "1" TO anon;
```

The reason for the schema called "1" can be found in the [versioning guide](https://github.com/begriffs/postgrest/wiki/API-Versioning).

#### Scenario: Signed in authors can edit own content

For this example you'll need the auth table outlined above. You'll also need a special role that we'll call "authenticator" (but which you can name however you like). Our system will have anonymous users, authors, and the authenticator.

So the system needs a notion of author:

```SQL
CREATE ROLE author NOLOGIN;
GRANT USAGE ON SCHEMA "1" TO author;
GRANT author TO authenticator;
```

That last line allows the authenticator to assume the identity of an author when requested by a web client. It's important for security that the authenticator is not a member of any highly privileged groups.

Say we want to create a new user, in particular an author. How do we do this? If the anonymous user has write-access to the `postgrest.auth` table then a web client can request an account through a post-only PostgREST route:

```
POST /postgrest/users
{
  "id": "jdoe",
  "pass": "supersecret",
  "role": "author"
}
```

**Important:** do not try to insert rows into the auth table by hand. Use the above route as it encrypts the password with specific settings of `bcrypt`.

Notice the server abilities are themselves determined by database permissions. If you want to prohibit anonymous user creation then don't give the anonymous user write access to the table.

At this point a web client can use jdoe/supersecret in HTTP Basic auth headers and the authenticator will switch to the author role when executing commands. So if we have an `articles` table that anonymous users cannot see but authors can then we're almost done.

Here's the remaining challenge: preventing authors from tampering with each others' articles. This is known as row-level security and we can implement it using update/insert triggers and a view.
PostgREST exposes the current user id as `user_vars.user_id`, which is a variable we can use inside triggers and functions.

```SQL
-- underlying source table
CREATE TABLE "1".all_articles (
  body text,
  id serial NOT NULL,
  owner character NOT NULL,
  CONSTRAINT articles_pkey PRIMARY KEY (id)
) WITH ( OIDS=FALSE );

-- view for reading/writing
CREATE OR REPLACE VIEW "1".articles AS 
 SELECT articles.body,
    articles.id,
    articles.owner
   FROM "1".all_articles
  WHERE articles.owner = current_setting('user_vars.user_id');

GRANT ALL ON TABLE "1".articles TO author;
GRANT ALL ON SEQUENCE "1".all_articles_id_seq TO author;

-- the trigger function to bookkeep owners
CREATE OR REPLACE FUNCTION postgrest.update_owner()
  RETURNS trigger AS
$BODY$
BEGIN
   NEW.owner = current_setting('user_vars.user_id'); 
   RETURN NEW;
END;
$BODY$
  LANGUAGE plpgsql VOLATILE
  COST 100;

-- activate it on all_articles
CREATE TRIGGER articles_owner_track
  BEFORE INSERT OR UPDATE
  ON "1".all_articles
  FOR EACH ROW
  EXECUTE PROCEDURE postgrest.update_owner();
```

Now a user connected as an author role will see `/articles` filtered to the ones they own. Because the filtering on the view was straightforward (no complicated joins) PostgreSQL makes the view updatable too and knows how to pass the updates down to `all_articles`. However, for an updatable view to work notice that we also had to grant privileges on the sequence `all_articles_id_seq`. Also an anonymous user can see neither `articles` nor `all_articles`.

### JSON Web Tokens

[JWT](https://en.wikipedia.org/wiki/JSON_Web_Token) allows the server to cryptographically sign claims held by the client. A server signed token provides a stateless way for the client to authenticate, as well as the ability for expiring access and other features.

To acquire a token, post a json payload to `/postgrest/tokens`. The request should have the form

```json
{ "id": "user", "pass": "abc123" }
```

Include the response token in future HTTP requests in the Authorization header

```HTTP
GET /foo
Authorization: Bearer [token]
```