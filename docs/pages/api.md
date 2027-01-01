# API reference

Use the `httpcontract` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

The document and response body each have a 1 MiB limit. The contract permits up to 256 operations and 1,024 response declarations. JSON nesting is limited to 64 levels. See the [complete input limits](guide.md#input-limits) and [supported schema types](guide.md#check-json-values).

## Functions and methods

### Contract.covered

Return successfully exercised declarations once each in document order. The result is empty after `reset()`.

```text
pub fn Contract.covered(c: Contract) -> Vec<Case>
```

### Contract.resolve

Find the response declaration for a request and status. This returns the path template and declared status key without reading a body or updating coverage.

```text
pub fn Contract.resolve(c: Contract, method: str, target: str, status: u16) -> Case fails { Error }
```

### Contract.validate

Check a response and return the matched declaration without changing coverage. Use `check` to record a successful case.

```text
pub fn Contract.validate(c: Contract, method: str, target: str, status: u16, media_type: str, body: [u8]) -> Case fails { Error }
```

### Contract.check

Check one buffered response. Supply the uppercase method, origin-form request target, numeric status and media type without header parameters. A literal path wins over a template. The checker then selects a method, followed by an exact status, class, or `default`. `HEAD`, 1xx, 204, 205, and 304 require an empty body regardless of the declared content. Only a successful check updates coverage.

```text
pub fn Contract.check(
    mut c: Contract, method: str, target: str, status: u16,
    media_type: str, body: [u8],
) fails { Error }
```

### Contract.coverage

Return a snapshot of total and covered operations and responses. A response counts once per method, path, and declared status key, regardless of media type.

```text
pub fn Contract.coverage(c: Contract) -> Coverage
```

### Contract.parse

Parse an OpenAPI 3.0.x or 3.1.x JSON string with numeric patch version. Each path needs an operation. Each operation needs a nonempty response map, and each response needs a string description. Reject unsupported response assertions up front, even for operations that the test never calls.

```text
pub fn Contract.parse(spec: str) -> Contract fails { Error }
```

### Contract.reset

Clear coverage while keeping all parsed declarations.

```text
pub fn Contract.reset(mut c: Contract)
```

### Contract.uncovered

Return an owned list of untested responses in document order. The list stays unchanged if you check more responses or reset the contract.

```text
pub fn Contract.uncovered(c: Contract) -> Vec<Case>
```

## Types and errors

### Case

An uppercase HTTP method, the path template from the document, and the declared status key such as `200`, `2XX`, or `default`.

```text
pub struct Case {
    pub method: str
    pub path: str
    pub status: str
}
```

### Contract

A parsed response contract and the cases covered by successful checks.

```text
pub struct Contract  // opaque
```

### Coverage

An operation counts as covered after one of its responses passes. To require coverage of every declared status, check that `uncovered()` is empty.

```text
pub struct Coverage {
    pub operations: u64
    pub covered_operations: u64
    pub responses: u64
    pub covered_responses: u64
}
```

### Error

Errors contain classifications and positions, never payloads or URLs.

```text
pub enum Error {
    Limit
    InvalidDocument
    UnsupportedVersion
    UnsupportedPath
    UnsupportedResponse
    UnsupportedSchema
    DuplicateKey
    InvalidTarget
    UnknownPath
    AmbiguousPath
    MethodNotAllowed
    InvalidStatus
    UndeclaredStatus
    MediaType
    UnexpectedBody
    InvalidJson { at: u64 }
    WrongType { depth: u64 }
    SizeMismatch { depth: u64 }
    MissingRequired { depth: u64 }
    ExtraProperty { depth: u64 }
}
```

### Diagnose a failed check

- `.InvalidTarget` indicates a malformed target, such as an absolute URL, a fragment, or an incomplete percent escape. `.UnknownPath` means no path matched. `.MethodNotAllowed` means a path matched but the uppercase method did not.
- `.AmbiguousPath` fails parsing for indistinguishable templates such as `/items/{id}` and `/items/{name}`. Other overlapping templates fail at check time if both match and neither is literal.
- `.InvalidStatus` means the status is outside 100 through 599. `.UndeclaredStatus` means no exact, class, or fallback declaration applies.
- `.MediaType` means no declared type matched. `.UnexpectedBody` indicates bytes where an empty body was required.
- `.InvalidJson.at` is a zero-based byte offset in the body. `.WrongType` or `.SizeMismatch` reports the offending value's depth. `.MissingRequired` and `.ExtraProperty` report the containing object's depth. The root is depth zero.
- `.DuplicateKey` can indicate duplicate decoded JSON keys, repeated names in `required`, or media types that differ only in ASCII case.
