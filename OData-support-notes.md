This is more of a mind map of my notes researching the introduction of OData v4 support

https://github.com/PostgREST/postgrest/blob/90e3a5e29fa1f73807e474dc4fc1342667feffce/src/PostgREST/ApiRequest/QueryParams.hs#L114 is the existing query params parser

https://docs.oasis-open.org/odata/odata/v4.01/cs01/abnf/odata-abnf-construction-rules.txt has whole set of ABNF rules to produce a complete parser

https://github.com/Xandaros/abnf/ parses ABNF rules and produces an attoparsec Parser out of them (https://github.com/Xandaros/abnf/blob/master/src/Text/ABNF/Document/Parser.hs is probably the module we need on start, at least)

Do we need to advertise OData service somehow. Can we?