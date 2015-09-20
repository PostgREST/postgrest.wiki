[Stack](https://github.com/commercialhaskell/stack) makes it easy to build PostgREST from source. It will install all Haskell paraphernalia on your system as needed.

1. [Install Stack](https://github.com/commercialhaskell/stack#how-to-install) for your platform
2. Build the project
    ```bash
    git clone https://github.com/begriffs/postgrest.git
    cd postgrest
    stack build
    ```

3. Run the server
    ````bash
    stack exec postgrest -- arg1 arg2  # ... your arguments after the double dashes
    ````

If you want to run the test suite, stack can do that too: `stack test`.