1.  Install mtgjson

    ```sh
    npm install
    ```

2.  Build all gatherer sets:

    ```sh
    node build/buildSet allsets
    ```

3.  Build all MagicCards.info sets:

    ```sh
    node build/importMCISet mcisets
    ```

4.  Build all foreign language json files:

    ```sh
    node build/buildLang all allsets
    ```

# Common problems

A lot of errors are caused by faulty downloads. The first thing that you
should try when you have an error is clearing the cache for the set and
trying again.

```sh
node util/clearCacheForSet <set code>
```
