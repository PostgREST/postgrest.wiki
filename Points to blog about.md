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
- Data.Coerce for newtypes like Any/All Bool monoids
- Hasql craziness
  - Session unlifting
  - Do things inside Tx as much as possible to work within a single connection