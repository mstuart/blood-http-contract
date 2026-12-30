# API reference

Use the `httpcontract` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

Limit the JSON document and body to 1 MiB each. Use up to 256 operations. A path or target can contain 4,096 bytes. Pass a media type without parameters, up to 255 bytes. Request validation and general JSON Schema evaluation are outside this package.

## Functions and methods

### Contract.check

Check one buffered response. Supply the uppercase method, origin-form request target, numeric status and media type without header parameters. HEAD, 1xx, 204, 205 and 304 require an empty body regardless of schema. Only a successful check updates coverage.

```text
pub fn Contract.check( mut c: Contract, method: str, target: str, status: u16, media_type: str, body: [u8], ) fails { Error }
```

### Contract.coverage

Snapshot the number of operations and response declarations exercised.

```text
pub fn Contract.coverage(c: Contract) -> Coverage
```

### Contract.parse

Parse a JSON OpenAPI document. Reject unsupported response assertions up front, even for operations that the test never calls.

```text
pub fn Contract.parse(spec: str) -> Contract fails { Error }
```

### Contract.reset

Clear coverage while keeping all parsed declarations.

```text
pub fn Contract.reset(mut c: Contract)
```

### Contract.uncovered

Return each untested response in document order.

```text
pub fn Contract.uncovered(c: Contract) -> Vec<Case>
```

## Types and errors

### Case

A response declaration in the original document.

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

A response counts once, even if several requests exercised it.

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
    MissingRequired { depth: u64 }
    ExtraProperty { depth: u64 }
}
```
