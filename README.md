# blood-http-contract

Check HTTP responses against an OpenAPI document in Blood tests. Parse the contract once, pass each response to `check`, and call `uncovered()` to see which response declarations still need a test.

The `httpcontract` package accepts a subset of OpenAPI 3.0.x and 3.1.x JSON. It checks the response for a method and path. Your test supplies the response bytes and handles HTTP, request validation, and authentication. The package has no dependencies and requests no capabilities.

[Get started](docs/pages/start.md) · [Contract guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](examples/)

## Verify the package

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native compiler supported by Blood. Run these commands from the library root.

```sh
blood check --frozen --offline
blood lint
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the examples in a separate application using local fixtures.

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

Save this [test](examples/books_tests.blood) as `books_tests.blood` in your package's source directory. Replace `examples` with your package name.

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

## Match a response

`Contract.parse(spec)?` reads JSON text. It requires an `openapi` version with a numeric patch, a nonempty `paths` object, and at least one response with a string `description` for every operation. It rejects duplicate JSON keys. Use a separate OpenAPI validator to check the complete document, including metadata and parameter declarations.

Call `check(method, target, status, media_type, body)?` with an uppercase method, an origin-form target such as `/books/7?lang=en`, a `u16` status, a media type, and a byte slice.

1. Literal paths take precedence over templates, even when the literal path lacks the requested method. A placeholder such as `{id}` occupies one nonempty segment. The matcher ignores the query for routing and preserves escapes such as `%2F`. Ambiguous matches fail.
2. An exact status wins over a [status class](examples/coverage_tests.blood) such as `2XX`, which wins over `default`. A failed body check never falls back to a less specific declaration.
3. Pass an empty body for `HEAD` and for statuses `1xx`, `204`, `205`, and `304`. These responses skip media and schema checks even when a status class or `default` declares content. A nonempty body fails with `.UnexpectedBody`.
4. For other responses, pass the [media type](examples/media_tests.blood) without parameters, such as `application/json`. The comparison ignores ASCII case. An absent or empty `content` map requires an empty body and ignores the media type.
5. When checking `application/json` or a subtype ending in `+json`, the checker requires valid JSON even without a schema. Other concrete media types support a media check only. A schema on those types fails during parsing.

## Check JSON values

Each [inline schema](examples/schema_tests.blood) needs a single `type`. Supported types include `object`, `array`, `string`, `number`, `integer`, and `boolean`. Version 3.0 supports boolean `nullable`. Version 3.1 supports `type: "null"`.

- Objects support `properties`, `required`, and boolean `additionalProperties`. Extra keys are allowed by default. A required key can hold `null` unless its schema excludes that value.
- Arrays require an `items` schema. Every element must match.
- Integer checks use decimal digits and exponents directly. Both `1.0` and `10e-1` are integers.

[Unsupported assertions](examples/unsupported_tests.blood) fail during parsing, even on operations your tests never call. These include response headers and links, wildcard media types, references in paths or response schemas, type unions, formats, ranges, enums, and composition keywords. The checker ignores descriptions, examples, vendor extensions, and request-side declarations. It doesn't resolve components, fetch external documents, or parse YAML.

## Measure coverage

`coverage()` returns `operations`, `covered_operations`, `responses`, and `covered_responses`. A successful check covers one operation and one declared status key. Repeating a check or switching media types for the same declaration leaves the counts unchanged. A failed check leaves coverage intact.

`uncovered()` returns the remaining cases in document order. Each case includes the uppercase `method`, original `path` template, and declared `status` string. Call `reset()` to clear coverage between test runs.

## Input limits

| Input | Maximum |
| --- | ---: |
| Document and response body, each | 1,048,576 bytes |
| Declared path or request target, including query | 4,096 bytes |
| Method and media type arguments | 16 and 255 bytes, respectively |
| Operations and response declarations per contract | 256 and 1,024, respectively |
| JSON nesting depth | 64 |
| Keys per JSON object or names per required list | 512 |

Excessive JSON depth produces `.InvalidDocument` or `.InvalidJson`. A media declaration over 255 bytes fails with `.UnsupportedResponse`. The other size checks fail with `.Limit`. Schema mismatch depths start at zero for the body root.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP. From the repository root, run these commands and open [the local site](http://127.0.0.1:4188).

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

## License

[MIT](LICENSE) © 2026 mstuart.
