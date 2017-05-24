### Troubleshooting Heroku deployments

<a href="https://heroku.com/deploy?template=https://github.com/begriffs/postgrest">
  <img src="https://raw.githubusercontent.com/begriffs/postgrest/master/static/heroku.png" alt="Deploy">
</a>

*Note that the Heroku PostgreSQL addon will not work* because it does not support having multiple database roles.  Instead, it is recommended to create an instance of Postgres using Amazon RDS.  

Here are some general tips when creating a Postgres instance on RDS:
* Be sure to use the Virginia data center because that's where Heroku's dynos are. Heroku apps in Europe though are [more likely to be hosted in Ireland](https://techcrunch.com/2013/04/24/heroku-launches-europe-region/). You want to select eu-west-1 data center for them
* Make sure that the your new RDS instance is accessible from the Heroku dyno. If you choose "Create new Security Group," when initializing the db, the default security group will white-list only your current IP. To get around this
  * Open up the security group to all incoming traffic.  To do this, select "Create new Security Group" when creating the RDS instance.  Once the instance is up and running, you can inspect the instance from the RDS Dashboard and follow the link under Security Groups to edit it.  Under actions select "Edit inbound rules" and select source "Anywhere" or ip range 0.0.0.0/0.  Note this probably is not a good idea for production type environments.
   * Alternatively, you can add your Heroku app to the ip whitelist.  Unfortunately, Heroku dynos are dynamic and don't have fixed ips.  To make this work, you will need to use an HTTP proxy add-on like Proximo.

Once you have created the postgres instance, you can create your Heroku app.  First, install the [Heroku Toolbelt](https://toolbelt.heroku.com/) if you have not already.  

Make a git repo with anything in it. The repo is just a pretext to push to Heroku.

Then, run the following:

```bash
# first set up a new app
heroku create YOUR_APP_NAME --stack=cedar --buildpack https://github.com/begriffs/postgrest-heroku.git

# now fill in the values specific to your database
heroku config:set AUTH_ROLE=foo
heroku config:set AUTH_PASS=abc
heroku config:set ANONYMOUS_ROLE=bar
heroku config:set DB_NAME=my_db
heroku config:set DB_HOST=foo.rds.amazonaws.com
heroku config:set DB_PORT=5432
heroku config:set DB_POOL=10

heroku config:set POSTGREST_VER=0.2.6.0

git push heroku master
```

To determine the best value for `DB_POOL` ask the database by
running this SQL:

```SQL
show max_connections;
```

Now, try navigating to your new app.  From the command line try:

```bash
heroku open -a YOUR_APP_NAME
```