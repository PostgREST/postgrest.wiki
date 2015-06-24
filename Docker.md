### Containerizing PostgREST

Some things are out of date here. TODO:
- Move this into a Dockerfile somewhere in the project
- The newest binaries are no longer stored at bin.begriffs.com, they are github release files

```dockerfile
FROM centos
 
RUN yum install -y tar wget postgresql-devel

ENV POSTGREST_VERSION 0.2.8.9

RUN wget http://bin.begriffs.com/dbapi/heroku/postgrest-${POSTGREST_VERSION}.tar.xz
RUN tar --xz -xvf postgrest-${POSTGREST_VERSION}.tar.xz
RUN mv postgrest-${POSTGREST_VERSION} /usr/local/bin/postgrest
 
CMD postgrest  --db-host localhost  --db-port 5432     \
               --db-name my_db      --db-user postgres \
               --db-pass foobar     --db-pool 200      \
               --anonymous postgres --port 3000        \
               --v1schema public
 
EXPOSE 3000
```