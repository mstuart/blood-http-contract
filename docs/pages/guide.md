# Contract guide

[Install the test dependency](start.md) and parse the contract once for each group of related checks. Use the same contract instance to collect coverage across the group.

## Match a response

`Contract.parse(spec)?` reads JSON text. Use an `openapi` version with a numeric patch and a nonempty `paths` object. Each operation needs at least one response, and every response needs a string `description`. The parser rejects duplicate JSON keys and never fetches referenced files. Use a separate OpenAPI validator for the complete document, including metadata and parameter declarations.

Call `check(method, target, status, media_type, body)?` with an uppercase method, an origin-form target such as `/books/7?lang=en`, a `u16` status, a media type, and a byte slice.

1. Literal paths take precedence over templates, even when the literal path lacks the requested method. A placeholder such as `{id}` occupies one nonempty segment. The matcher ignores the query for routing and preserves escapes such as `%2F`. For example, `/books/latest` takes precedence over `/books/{id}`. A request for `/books/latest` can never use the template's `DELETE` operation if the literal path declares only `GET`. Ambiguous matches fail.
2. An exact status wins over a status class such as `2XX`, which wins over `default`. A failed body check never falls back to a less specific declaration.
3. Pass an empty body for `HEAD` and for statuses `1xx`, `204`, `205`, and `304`. These responses skip media and schema checks even when a status class or `default` declares content. A nonempty body fails with `.UnexpectedBody`.
4. For other responses, pass the media type without parameters, such as `application/json`. The comparison ignores ASCII case. An absent or empty `content` map requires an empty body and ignores the media type.
5. When checking `application/json` or a subtype ending in `+json`, the checker requires valid JSON even without a schema. Other concrete media types support a media check only. A schema on those types fails during parsing.

## Distinguish media types within one response

For `Content-Type: application/json; charset=utf-8`, pass `application/json`. A CSV response can match the same declared status without a JSON parse. If you need to validate the CSV contents, test those bytes separately.

```blood
namespace examples

test "distinguish media types within one response" {
    let api = httpcontract.Contract.parse(r#"{
        "openapi":"3.0.3",
        "info":{"title":"Prices","version":"1"},
        "paths":{"/prices":{"get":{"responses":{
            "200":{"description":"Export","content":{
                "text/csv":{},
                "application/json":{"schema":{"type":"array","items":{"type":"number"}}}
            }}
        }}}}
    }"#)?
    api.check("GET", "/prices?format=csv", 200, "text/csv", "2,5")?
    api.check("GET", "/prices", 200, "application/json", "[2,5]")?
    assert api.coverage().covered_responses == 1
    assert (try api.check("GET", "/prices", 200, "text/plain", "2,5")) is .Err(.MediaType)
}
```

Both successful checks count toward one response declaration. The later `.MediaType` failure leaves that coverage intact.

## Check JSON values

Each inline schema needs a single `type`. Supported types include `object`, `array`, `string`, `number`, `integer`, and `boolean`. Version 3.0 supports boolean `nullable`. Version 3.1 supports `type: "null"`.

- Objects support `properties`, `required`, and boolean `additionalProperties`. Extra keys are allowed by default. A required key can hold `null` unless its schema excludes that value.
- Arrays require an `items` schema. Every element must match.
- Strings support `minLength` and `maxLength` in decoded Unicode code points. A single emoji can take four UTF-8 bytes and still have length one.
- Arrays support `minItems` and `maxItems`. Objects support `minProperties` and `maxProperties`, including undeclared keys.
- Integer checks use decimal digits and exponents directly. Both `1.0` and `10e-1` are integers.

Size bounds are inclusive unsigned decimal integers that fit in `u64`. Fractional and exponent spellings, bounds on the wrong type and inverted intervals fail with `.UnsupportedSchema`. A response outside an interval fails with `.SizeMismatch` at the depth of that value. Nullable nulls bypass size checks.

Unsupported assertions fail during parsing, even on operations your tests never call. These include response headers and links, wildcard media types, references in paths or response schemas, type unions, formats, numeric ranges, enums, and composition keywords. The checker ignores descriptions, examples, vendor extensions, and request-side declarations. It also rejects callbacks, webhooks, custom JSON Schema dialects, and response references. Components that aren't referenced do not add checks.

## Reject a mismatched array item without marking the response covered

A JSON string and number can look similar in a fixture. The quoted second element fails the integer check at depth 1. Only the corrected response earns coverage.

```blood
namespace examples

test "reject a mismatched array item without marking the response covered" {
    let api = httpcontract.Contract.parse(r#"{
        "openapi":"3.1.0",
        "info":{"title":"Stock","version":"1"},
        "paths":{"/counts":{"get":{"responses":{
            "200":{"description":"Counts","content":{"application/json":{"schema":{
                "type":"array","items":{"type":"integer"}
            }}}}
        }}}}
    }"#)?
    let result = try api.check("GET", "/counts", 200, "application/json", r#"[1,"2"]"#)
    assert result is .Err(.WrongType { depth: 1 })
    assert api.coverage().covered_responses == 0
    api.check("GET", "/counts", 200, "application/json", "[1,2]")?
}
```

## Reject an assertion the checker cannot enforce

Here `minimum` would prohibit negative numbers. The checker stops before any response is tested because it can't enforce that rule. Use a validator that supports the constraint if the range matters to your API.

```blood
namespace examples

test "reject an assertion the checker cannot enforce" {
    let spec = r#"{
        "openapi":"3.1.0",
        "info":{"title":"Count","version":"1"},
        "paths":{"/count":{"get":{"responses":{
            "200":{"description":"Total","content":{"application/json":{"schema":{
                "type":"integer","minimum":0
            }}}}
        }}}}
    }"#
    assert (try httpcontract.Contract.parse(spec)) is .Err(.UnsupportedSchema)
}
```

## Measure coverage

`coverage()` returns `operations`, `covered_operations`, `responses`, and `covered_responses`. A successful check covers one operation and one declared status key. Repeating a check or switching media types for the same declaration leaves the counts unchanged. A failed check leaves coverage intact.

`uncovered()` returns the remaining cases in document order. Each case includes the uppercase `method`, original `path` template, and declared `status` string. Call `reset()` to clear coverage between test runs.

## Track status classes and fallback responses separately

The exact `204` declaration wins over `2XX`. Both `202` calls match the class, leaving `default` uncovered. Add a check for a status outside the declared class to cover the fallback.

```blood
namespace examples

test "track status classes and fallback responses separately" {
    let api = httpcontract.Contract.parse(r#"{
        "openapi":"3.0.3",
        "info":{"title":"Cache","version":"1"},
        "paths":{"/purge":{"post":{"responses":{
            "default":{"description":"Other"},
            "2XX":{"description":"Accepted"},
            "204":{"description":"Done"}
        }}}}
    }"#)?
    api.check("POST", "/purge", 204, "", "")?
    api.check("POST", "/purge", 202, "", "")?
    api.check("POST", "/purge", 202, "", "")?
    assert api.coverage().covered_operations == 1
    assert api.coverage().covered_responses == 2
    assert api.uncovered()[0].status == "default"
    api.reset()
    assert api.coverage().covered_responses == 0
}
```

## Input limits

| Input                                             |                        Maximum |
| ------------------------------------------------- | -----------------------------: |
| Document and response body, each                  |                1,048,576 bytes |
| Declared path or request target, including query  |                    4,096 bytes |
| Method and media type arguments                   | 16 and 255 bytes, respectively |
| Operations and response declarations per contract |    256 and 1,024, respectively |
| JSON nesting depth                                |                             64 |
| Keys per JSON object or names per required list   |                            512 |

Excessive JSON depth produces `.InvalidDocument` or `.InvalidJson`. A media declaration over 255 bytes fails with `.UnsupportedResponse`. The other size checks fail with `.Limit`. Schema mismatch depths start at zero for the body root.

See the [error reference](api.md#error) for failures during path selection, status matching, and body checks.
