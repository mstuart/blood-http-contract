# blood-http-contract

[![Blood checks](https://github.com/mstuart/blood-http-contract/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-http-contract/actions/workflows/check.yml)

Check a response against an OpenAPI document and see which status codes your Blood tests still need to cover. Pass the method, request target, status, media type, and body bytes directly. No server or HTTP client is required.

[Install](#install-in-a-test-project) · [Get started](docs/pages/start.md) · [Contract guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

```blood
namespace examples

test "check the stock count" {
    let api = httpcontract.Contract.parse(r#"{
        "openapi":"3.1.0",
        "info":{"title":"Stock","version":"1"},
        "paths":{"/stock":{"get":{"responses":{
            "200":{"description":"Count","content":{
                "application/json":{"schema":{"type":"integer"}}
            }},
            "404":{"description":"Missing"}
        }}}}
    }"#)?
    api.check("GET", "/stock", 200, "application/json", "7")?
    assert api.uncovered()[0].status == "404"
}
```

The JSON number `7` satisfies the integer schema. The operation now counts as covered, but its 404 response still needs a test. A JSON string containing the same digit would fail with `.WrongType`.

## Install in a test project

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native compiler supported by Blood. The checker has no package dependencies and requests no capabilities.

From your package root, add `httpcontract` as a test dependency.

```sh
blood pkg add https://github.com/mstuart/blood-http-contract.git --name=httpcontract --rev=20847e9b0eec2e4af8ba72717ff7b8a36c208a60 --test
```

Save the [stock test](examples/stock_tests.blood) as `stock_tests.blood` in your source directory. Change `namespace examples` to your package name. Run the following commands from the package root.

```sh
blood check --frozen
blood test --engine native --frozen
```

Commit `package.blood` and `package.lock` together.

## Match a response

- Use an uppercase method and a target such as `/books/7?lang=en`. The matcher ignores the query and prefers a literal path over a [template](examples/books_tests.blood). Each placeholder matches one nonempty segment.
- An exact status takes precedence over a [status class or fallback](examples/coverage_tests.blood). If the selected response fails a check, the checker reports that failure without trying a broader declaration.
- Supply the [media type](examples/media_tests.blood) without parameters. Use an empty body for `HEAD`, 1xx, 204, 205, and 304, and for responses that declare no content.

## Check JSON values

Use this checker with a [supported subset](docs/pages/guide.md#check-json-values) of OpenAPI 3.0.x and 3.1.x JSON. It checks inline JSON types, required keys, object properties, and [array items](examples/schema_tests.blood). It rejects unsupported response constraints such as `$ref`, `minimum`, and `oneOf` during parsing, even for an operation the test never calls.

Use a full validator for general OpenAPI or JSON Schema conformance. This package doesn't parse YAML, resolve external files, or validate request parameters, authentication, or response headers.

## Measure coverage

Reuse the parsed contract across checks. `coverage()` reports counts. `uncovered()` lists untested declarations in document order. A failed check leaves the counts unchanged. To start another run without parsing the document again, call `reset()`.

## Input limits

The document and each body can contain up to 1 MiB apiece. A contract can contain 256 operations and 1,024 response declarations. See [all input limits](docs/pages/guide.md#input-limits) and the [error reference](docs/pages/api.md#error) for the other bounds.

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=6` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify the package

To check local changes, run these commands from the library root.

```sh
blood check --frozen --offline
blood lint
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script tests a snapshot of the working source with a fresh package cache.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP. Run these commands from the repository root.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

Open `localhost:4188` in your browser. To use an installed Chromium, set `CHROMIUM_PATH` to its executable and skip the browser installation.

## License

[MIT](LICENSE) © 2026 mstuart.
