If you need to get access to claims in your PostgreSQL functions, a helper function like this might be useful.
It is especially useful in the case of a PostgreSQL database running on Amazon's RDS service as the master account you have access to does not have sufficient privilege to set a database default for the claims which leads to an UNKNOWN_OBJECT exception if you attempt to get the current_setting for a claim that hasn't been set.

**NOTE:** The part of this example returning an actual jwt_claims type might be obsolete in PostgREST 0.4, but the general principle should still apply with a jsonb type.

```sql
BEGIN;

SET SEARCH_PATH TO application;
CREATE OR REPLACE FUNCTION get_jwt_claims()
  RETURNS application.jwt_claims
LANGUAGE plpgsql
SET SEARCH_PATH TO application AS $$
DECLARE
  _claims application.jwt_claims;
BEGIN
  BEGIN
    SELECT
      current_setting('postgrest.claims.iss')
      , current_setting('postgrest.claims.exp')
      , current_setting('postgrest.claims.sub')
      , current_setting('postgrest.claims.aud')
      , current_setting('postgrest.claims.jti')
      , current_setting('postgrest.claims.rol')
    INTO _claims;
    EXCEPTION WHEN UNDEFINED_OBJECT
    THEN
    -- Do nothing.
    WHEN INVALID_TEXT_REPRESENTATION
      THEN
    RAISE WARNING 'Invalid claims observed when calling get_jwt_claims()';
  END;

  RETURN _claims;
END;
$$;

COMMIT;
```

The function can then be used in other parts of your schema:
```sql
CREATE POLICY can_insert
  ON configuration
FOR INSERT WITH CHECK
  (current_user IN ('schema_delegate', 'priv_user')
   OR 'administrator' = (
    SELECT jwt.rol
    FROM application.get_jwt_claims() jwt));
```

```sql
CREATE OR REPLACE VIEW timezone_preferences AS (WITH corp AS (
  SELECT coalesce("value" -> 'corporate_timezones', '[]') AS timezones
  FROM application.tenant_configuration
  WHERE namespace = 'website'
        AND key = 'config'
  UNION ALL
  SELECT '[]'
  LIMIT 1
), pers AS (
  SELECT coalesce(user_preferences -> 'personal_timezones', '[]') AS timezones
  FROM application.users u, application.get_jwt_claims() c
  WHERE u.username = c.sub
  UNION ALL
  SELECT '[]'
  LIMIT 1
) SELECT
      'builtin' AS "group"
    , '[
    {
      "name": "System Default",
      "value": "UTC"
    }
  ]' :: JSONB   AS timezones
  UNION ALL
  SELECT
    'corporate'
    , timezones
  FROM corp
  UNION ALL
  SELECT
    'personal'
    , timezones
  FROM pers);
```

```sql
CREATE OR REPLACE VIEW who_am_i AS (
  SELECT
      jsonb_build_object(
        'value', iss
        , 'desc', 'the issue type of token')                  AS iss
    , jsonb_build_object(
        'value', exp
        , 'desc', format(
          'the expiration date (in %s)'
          , age(to_timestamp(exp),now())
        ))                                                    AS exp
    , jsonb_build_object(
        'value', sub
        , 'desc', 'the subject of the token')                 AS sub
    , jsonb_build_object(
        'value', aud
        , 'desc', 'the audience authorized to use the token') AS aud
    , jsonb_build_object(
        'value', jti
        , 'desc', 'the jwt token identifier')                 AS jti
    , jsonb_build_object(
        'value', rol
        , 'desc', 'the authorization role')                   AS rol
  FROM application.get_jwt_claims()
  LIMIT 1
);
```