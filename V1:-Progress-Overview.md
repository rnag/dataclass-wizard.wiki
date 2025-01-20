Here’s a summary of what has been completed and what’s still in progress:

- [x] Optimized deserialization (load) process
  - [x] Support for most Python types
  - [x] Full support for most `Meta` settings
  - [x] Introduction of new `v1_*` `Meta` settings
  - [x] Custom key casing transformations during deserialization (based on keys in the input JSON object)
  - [x] Recursive type (and cyclic dataclass) support
  - [x] Patterned Date and Time
  - [x] Alternate names and object paths in JSON (`Alias` and `AliasPath`)
  - [x] Add tests for coverage
  - [ ] Support `kw_only` init fields (`dataclasses` and Python 3.10+)
- [ ] Optimized serialization (dump) process
  - [ ] Support for most Python types
  - [ ] Full support for most `Meta` settings
  - [ ] Custom key casing transformations during serialization (based on keys in the dataclass)
  - [ ] Add tests for coverage
