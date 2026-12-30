# Get started

Check both responses declared for `GET /books/{id}`. A successful lookup must return a JSON object with a string title. A missing book must return a 404 with an empty body.

## Install in a test project

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native compiler supported by Blood. The first install needs GitHub access. The checker uses only the standard library.

For a new project, run `git init` in an empty directory and save this file as `package.blood`. Skip this step if you have a package.

```text
Package {
    name: "examples"
    toolchain: "0.0.27"
    caps: []
}
```

From your package root, add `httpcontract` as a test dependency.

```sh
blood pkg add https://github.com/mstuart/blood-http-contract.git --name=httpcontract --rev=20847e9b0eec2e4af8ba72717ff7b8a36c208a60 --test
```

The `--test` flag puts the package in `test_deps`. Commit `package.blood` and `package.lock` together.

## Check a book response

Save `books_tests.blood` beside the example manifest. In an existing package, use its source directory and namespace.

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

Run these commands from the package root.

```sh
blood check --frozen
blood test --engine native --frozen
```

Both targets match the same operation. After the 200 response passes, the only remaining declaration is `404`. The second check covers it.

Try removing `title` from the response body while leaving the schema unchanged. The first check fails with `.MissingRequired` at depth 0 because the root object lacks a required key. Restore the title to make the test pass again.

See the [contract guide](guide.md) for status classes, the supported schema subset, and coverage. The [API reference](api.md) lists the error variants.

## Run all examples

You can run the [example project](https://github.com/mstuart/blood-http-contract/tree/main/examples) with its own `package.blood`. Extract the example ZIP into an empty directory and run these commands there. Git needs access to GitHub for the first install.

<!-- examples -->

```sh
git init -q
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=6` and `failed=0`. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

## Verify your checkout

To test a change to the library, download and extract the source archive. Run the following commands from the library root.

<!-- download -->

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the examples against a snapshot of your working sources in a separate project.
