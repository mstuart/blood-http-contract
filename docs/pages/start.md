# Get started

Check HTTP responses against a supported subset of OpenAPI in Blood tests and track endpoint coverage.

<!-- download -->

## Verify your checkout

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a supported C compiler. Extract the source archive and run these commands in the library directory.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The script uses a temporary application and a fresh package cache. Allow Git access to fetch any dependencies. The examples use local fixtures.

## Install in a test project

Use a Git checkout of the library. For a source archive, create a local revision in the extracted directory first.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-http-contract 0.1.0"
```

From the root of your Blood project, set `lib` to the absolute checkout path. Use a path without spaces in the file URL.

```sh
lib=/absolute/path/to/blood-http-contract
blood pkg add "file://$lib" --name=httpcontract --rev="$(git -C "$lib" rev-parse HEAD)"
blood check --frozen
```

For a shared project, choose a Git URL and commit every build machine can fetch. Commit `package.blood` and `package.lock` together.

## Check a book response

Save this test as `books_tests.blood` in your package's source directory. Replace `examples` with your package name.

```blood
namespace examples

test "check a book by ID" {
    let spec = r#"{
        "openapi":"3.1.0",
        "info":{"title":"Books","version":"1"},
        "paths":{"/books/{id}":{
            "parameters":[{"name":"id","in":"path","required":true,"schema":{"type":"string"}}],
            "get":{"responses":{
                "200":{"description":"Book","content":{"application/json":{"schema":{
                    "type":"object","required":["title"],
                    "properties":{"title":{"type":"string"}}
                }}}},
                "404":{"description":"Missing"}
            }}
        }}
    }"#
    let api = httpcontract.Contract.parse(spec)?
    api.check("GET", "/books/7", 200, "application/json", r#"{"title":"Dune"}"#)?
    assert api.coverage().covered_responses == 1
    assert api.uncovered()[0].status == "404"
    api.check("GET", "/books/8", 404, "", "")?
    assert api.uncovered().is_empty()
}
```

Run `blood test --engine native --frozen`. After the first check, the operation has coverage but the 404 response still needs a test. The second check covers that declaration with an empty body.

Read the [guide](guide.md) for more examples and the [API reference](api.md) for signatures.
