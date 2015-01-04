### Performance on small hardware

The server has good performance even on limited hardware. This is a load test of **PostgREST 0.2.4.9** on the **free tier of Heroku** (a single web dyno) connected to the **smallest Amazon RDS database** instance: db.t2.micro with 1 vcpu, 1 GiB ram. This database instance supports a database pool of up to 66 concurrent connections.

As you can see, we get sub-second response times for up to 2000 concurrent users as measured by [loader.io](http://loader.io/). The test measures doing unauthenticated GET requests to retrieve the contents of a small table.

![Heroku + db.t2.micro rds instance](https://cloud.githubusercontent.com/assets/911911/5571405/ea4b0280-8f45-11e4-9ede-3e04c9106b63.png)

### Deploying on Heroku

Follow the instructions in the [postgrest buildpack](https://github.com/begriffs/postgrest-heroku). Note you can scale the number of web servers to accommodate traffic by

```bash
heroku ps:scale web=n
```

or use a service like [HireFire](http://hirefire.io/) to autoscale based on speed measurements.