Real APIs often need to go beyond directly exposing tables with simple filters. They need to shape the response and consolidate information from several sources. Here are some examples.

### Filtering by computed columns

Sometimes we may want to filter a view based on a computed column that we do not want included in our response body. To do so, instead of computing the column as an expression in the view definition, you should create a function receiving the composite type of the view that will act as a [computed column](http://www.postgresql.org/docs/current/interactive/xfunc-sql.html#XFUNC-SQL-COMPOSITE-FUNCTIONS).

This is very useful when one needs to apply a transformation in a column before filtering, but does not want the transformation to be visible in the result set. A good example is for concatenating text fields in order to perform a LIKE/ILIKE query.

Assuming a view ```projects``` where I want to match a search string with a concatenation of fields such as:
```sql
SELECT * 
FROM projects 
WHERE name || ' ' || author || ' ' || description ILIKE '%search string%';
```

So instead of modelling the above concatenation as a field in the view, a function that will act as a column can be defined as:
```sql
CREATE FUNCTION search_text(projects) RETURNS text AS $$
SELECT $1.name || ' ' || $1.author || ' ' || $1.description
$$ STABLE LANGUAGE SQL;
```

And the query becomes much simpler:
```sql
SELECT * 
FROM projects 
WHERE projects.search_text ILIKE '%search string%';
```

Now PostgREST won't include the ```search_text``` column in the result set, for it is not a column defined in the view, but it can be used as a filter in your requests nevertheless.


### Views and joins

TODO - write this
* disjunction in where clause
* a join
* auto-updating on write
* updating with triggers

### Remote procedure calls

* postgis
* where clause inside group by