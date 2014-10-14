- cabal test:
  - options: `--show-details=always --test-options=--color`
  - focusing test(s): `--test-options="-m Module"`
  - .cabal file, have to restate dependencies?
  - `--enable-test` and cabal configure
- hspec:
  - auto discovery
  - `beforeAll`, `beforeAllWith`, with
  - hspec1 vs hspec2
  - auto discover with --no-main, manual Main.hs for specs
  - [hspec conf](https://github.com/hspec/hspec/blob/master/hspec-discover/integration-test/with-no-main/Spec.hs) and [before/after](https://github.com/hspec/hspec/blob/master/hspec-discover/integration-test/with-no-main/Main.hs)
  - use shouldReturn to get things out of a monad rather than shouldBe
- hspec-wai
  - always remember liftIO
  - `shouldRespondWith` is in a whole other world (monad) from basic hspec stuff like `shouldBe`
- HDBC
  - By default it does "auto-transactions"
  - Use the undocumented `connectPostgreSQL'` to manage your own transactions
  - pg information meta tables don't update during a transaction
  - pattern for our database-cleaner wannabe
- regexes
  - `regex-base` is the general interface (it supersedes Text.Regex)
  - You also have to pick an implementation, see the feature matrix of implementations at http://www.haskell.org/haskellwiki/Regular_expressions
- `cabal install` vs `cabal build`
  - one saves the binary in `dist/build/myapp/`, and the other in `dist/dist-sandbox-[hex]/build/myapp/`
- short guide to optparse-applicative. How do you do a custom validation (for instance checking that a url is really in url format)
- Using http basic auth + api keys + tls. Best practices and a demo. http://tools.ietf.org/html/draft-ietf-httpbis-p7-auth-19#section-4.4
- https://github.com/philopon/sandbox-move can come in handy as Brian can attest

Improvement to hspec-wai, written by sol.
```hs
request_ :: Method -> ByteString -> [Header] -> LB.ByteString -> WaiSession SResponse
request_ method path headers body = getApp >>= liftIO . runSession (Wai.srequest $ SRequest req body)
 where
   req = setPath defaultRequest {requestMethod = method, requestHeaders = headers} path
```
- There is some boilerplate in catching any exception
- hdbc timeout
- Consolidating Maybes with join, mapMaybes, catMaybes

```irc
begriffs
Is there a way to run an IO action around an entire hspec test suite? I see "after" but not "afterAll" in the docs. Specifically I want to clean up a database connection made in the beforeAll code.
Fuuzetsu
does ‘main = hspec spec >> cleanup’ not satisfy you?
solirc
begriffs: Currently there is no afterAll..
solirc
We should probably address this before 2.0
solirc
begriffs: If you want to do something similar to what Fuuzetsu says, you can still use hspec-discover.  Pass --no-main to hspec-discover and define your own main module.
solirc
begriffs: https://github.com/hspec/hspec/blob/master/hspec-discover/integration-test/with-no-main/Spec.hs
solirc
begriffs: https://github.com/hspec/hspec/blob/master/hspec-discover/integration-test/with-no-main/Main.hs
Fuuzetsu
didn't even know that was an option, I always copy + paste + change some existing spec setup
begriffs
Oh thanks, I do use the autodiscover to run the tests one after another and this looks like a good pattern.
begriffs
I'll go give that a try
f-a has joined (~f-a@se3x.mullvad.net)
Disconnected
You have joined the channel
begriffs has joined (~begriffs@173.228.102.82)
Topic: BDD for Haskell | http://hspec.github.io/ | https://github.com/sol/doctest-haskell#readme
solirc set the topic at: May 11, 2013, 4:57 AM
Mode: +gt
Created at: Apr 12, 2012, 11:41 AM
alpounet has joined (~alpounet@195-132-246-221.rev.numericable.fr)
begriffs
solirc: I got the --no-main working and now I'm wondering how to pass parameters into the generated spec. I will have a database connection created before the "hspec spec" line and I want to share it with the specs somehow.
alpounet has left IRC (Ping timeout: 255 seconds)
solirc
begriffs: There is no straight forward way to do this right now.
solirc
begriffs: Is it important to you to share the connection?
solirc
Or could you just have a new connection for each test?
solirc
if so, you can either use hspec2
solirc
or follow the pattern described here:
solirc
http://hspec.github.io/writing-specs.html
solirc
Search for withDatabaseConnection
begriffs
Ah cool. Yeah I can recreate the connection for each test. I am using hspec2, would you recommend another pattern for hspec2?
solirc
with hspec2 you can just use `around`
solirc
begriffs: Let me know if you have issues getting it running and I can paste some code somewhere...
solirc
but both work, `around` and the approach described in the docs
solirc
the approach in the docs is less involved as it is simple Haskell..
solirc
using `around` is more DRY
begriffs
OK, so I'll construct and destroy the db connection using an around. I also need to construct and destroy a wai application in some tests. I am currently using this "with" function as suggested in [1] and am not sure how to convert that to an around. [1]: https://github.com/hspec/hspec-wai
begriffs
The "with" thing is kind of intimidating. http://hackage.haskell.org/package/base-4.7.0.1/docs/Foreign-Marshal-Utils.html#v:with
solirc
begriffs: `with` is just an alias for `around`
solirc
ah, sorry, before...
f-a has left ()
solirc
begriffs: If you want to have both an app and a db connection you have to tuple them up...
solirc
begriffs: I'll give you an example
solirc
begriffs: But with hspec-wai it will not scale :(
begriffs
Oh why not?
aliennavigation has joined (~adam@173.228.102.82)
begriffs
My high-level problem is to wipe out the database, load a fixture, load my app, run some tests, unload the app and repeat. Maybe there's a more straightforward way than what I've been doing.
solirc
begriffs: If the fixture stays the same, you can just do it all when constructing the application
solirc
if it is different per test, you can do it in the example
begriffs
If I create a Wai application in the `with` (aka `before`) function I'm not sure yet how/when it gets "destructed."
begriffs
As it is I'm running into a problem with what appears to be the application not releasing a connection to the database and deadlocking the test when cleanup code tries messing with the db.
solirc
begriffs: Sorry for the delay https://github.com/hspec/hspec-wai/blob/fixture-example/foo.hs
solirc
You need to use `around` instead of before if you want to do cleanup.
begriffs
Thanks much for taking the time to help me with all this.
solirc
It's mocked code, but I hope it is enough to get you started
solirc
It's may be more complicated to do things than we would like it to
solirc
but this is why it's called experimental ;)
solirc
bottom line is, you will be able to do what you want to do
solirc
begriffs: Please look at that code and try to figure out if you can solve your use case
solirc
If you don't get anyway, ping me again ;)
begriffs
OK, I'll try it out tomorrow and let you know how it goes.
```