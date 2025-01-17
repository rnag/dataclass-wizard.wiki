*This discussion/wiki aims to create awareness about early opt-in for `v1`, which brings many new features -- such as complete `Union` or `|` type support -- and performance improvements in the de/serialization process.*

---

- [What's New In `V1`?](#whats-new-in-v1)
  - [Performance Improvements](#performance-improvements)
- [Load (De-serialization)](#load-de-serialization)
  - [Enhanced `Union` or `|` Type Parsing](#enhanced-union-or--type-parsing)
  - [Key Case Transformation in `v1`](#key-case-transformation-in-v1)
  - [Recursive Types and Dataclasses with Cyclic References](#recursive-types-and-dataclasses-with-cyclic-references)
- [Progress Overview](#progress-overview)

# What's New in `V1`?  

The upcoming major release, **V1**, is a complete, ground-up rewrite of the Dataclass Wizard's core logic. This release addresses critical inefficiencies and simplifies the library’s usage, all while making the documentation easier to follow and understand. The overarching goal of `V1` is to optimize how the library processes data, enhance performance, and provide a more intuitive and "magical" experience for users.  

## Current Issues in Dataclass Wizard  

There are several inefficiencies and flaws in how the current version of Dataclass Wizard works, particularly in deserialization:  

1. **Deserialization Process**  
   Currently, deserialization iterates over the keys of the JSON object (`o`) rather than the fields of the target dataclass. This approach is flawed because:  
   - **Key Count Mismatch**: The number of keys in a JSON object is often greater than or equal to the number of fields defined in the dataclass. Iterating over the dataclass fields would be inherently more efficient since the expected keys are predefined.  
   - **Missed Optimizations**: By knowing the dataclass fields upfront, several optimizations can be implemented during class instantiation.  

2. **Serialization**  
   While the serialization process in the current version works, there are areas for improvement. Updates for this will be revealed as development progresses.  

## Improvements in `V1`  

The `V1` rewrite introduces numerous optimizations and architectural changes to address these issues:  

1. **Iterating Over Dataclass Fields**  
   Instead of looping over JSON keys, `V1` now iterates directly over the fields defined in the dataclass. This change provides several advantages:  
   - **Reduced Operations**: Since the dataclass fields are predefined, unnecessary runtime checks and iterations are eliminated.  
   - **Eliminates Mapping Overhead**: No need for runtime dictionaries to map fields to parsers. All mappings are determined at class generation time, reducing memory and execution overhead.  

2. **Code Generation for Parsing**  
   The new version dynamically generates parsing functions for each field based on its type annotations. This eliminates the need for multiple `@dataclass`-decorated classes to extend generic parser classes. The result is cleaner, leaner, and faster code.  

3. **Positional Argument Support**  
   With `V1`, the Dataclass Wizard shifts gear to pass positional arguments (when possible) to a dataclass’s `__init__` method during instantiation. This approach significantly speeds up class creation and improves the overall performance of the `from_dict` function.  

4. **Memory and Execution Efficiency**  
   By leveraging precomputed field mappings and type-specific parsers, `V1` reduces runtime overhead and speeds up deserialization end to end. This makes the library faster, more lightweight, and scalable for larger datasets.  

## Long-Term Goals  

While `V1` currently focuses on improving deserialization, work is underway to bring similar optimizations to the serialization process. The goal is to maintain the same level of simplicity and intuitiveness for users while optimizing performance.  

## Why `V1` Is a Game-Changer  

The existing version of Dataclass Wizard has several inefficiencies that make usage less optimal and can lead to slower execution times. With `V1`, these issues are resolved, and the library is reimagined for better performance, usability, and clarity. The new release simplifies the de/serialization process while preserving the flexibility and ease of use that Dataclass Wizard is known for.  

In short, `V1` represents a significant leap forward in both performance and design, setting a strong foundation for future development.  

## Performance Improvements

The upcoming major release, `v1`, will deliver significantly improved performance in both serialization and deserialization.

Based on personal tests and benchmarks, the `v1` configuration makes Dataclass Wizard approximately **2x faster** than `pydantic`! It also positions Dataclass Wizard alongside other high-performance serialization libraries in Python.

The minor release [`v0.33.0`] offers `v1` opt-in (optimizing **de-serialization only** at this point).

> [!TIP]
> Not all features are fully supported just yet -- see [Progress Overview](#progress-overview) for completed work so far.

# Load (De-serialization)

To opt-in to experimental `v1` features, users can pass `v1 = True` in the `Meta` setting:

```python3
from dataclasses import dataclass
from dataclass_wizard import JSONPyWizard
from dataclass_wizard.v1 import Alias

@dataclass
class A(JSONPyWizard):
    class _(JSONPyWizard.Meta):
        v1 = True

    my_str: str
    version_info: float = Alias(load='v-info')

# Alternatively, for simple dataclasses that don't subclass `JSONPyWizard`:
# LoadMeta(v1=True).bind_to(A)

a = A.from_dict({'my_str': 'test', 'v-info': '1.0'})
assert a.version_info == 1.0
assert a.to_dict() == {'my_str': 'test', 'version_info': 1.0}
```

Alternatively, without inheritance (e.g. for simple dataclasses that don't subclass `JSONWizard`):

```py
LoadMeta(v1=True).bind_to(MyClass)
```

For convenience and discoverability, all new `Meta` settings related to `v1` opt-in will be prefixed with `v1_`:

```py
v1_unsafe_parse_dataclass_in_union = False
```

## Enhanced `Union` or `|` Type Parsing

Another benefit is augmented `Union` parsing, which now works as expected (related: #67, #163).

Working (Planned) example:

```python3
from __future__ import annotations

from dataclasses import dataclass
from typing import Literal

from dataclass_wizard import JSONWizard


# set `debug=True` to see generated `from_dict` definition
@dataclass
class MyClass(JSONWizard, debug=False):

    class _(JSONWizard.Meta):
        # Enable opt-in to the "experimental" major release `v1` feature.
        # This feature offers optimized performance for de/serialization.
        # Defaults to False.
        v1 = True
        # Unsafe: Enables parsing of dataclasses in unions without requiring
        # the presence of a `tag_key`, i.e., a dictionary key identifying the
        # tag field in the input. Defaults to False.
        v1_unsafe_parse_dataclass_in_union = True

    literal_or_float: Literal['Auto'] | float
    # Unions with primitives and dataclasses
    entry: int | MoreDetails


@dataclass
class MoreDetails:
    arg: str


# OK!
c = MyClass.from_dict({"literal_or_float": 1.23, "entry": 123})
print(repr(c))  #> MyClass(literal_or_float=1.23, entry=123)

# OK!
#   Notes: `entry` specified as `str` -> deserialized as `int`
c = MyClass.from_dict({"literal_or_float": "1.23", "entry": "123"})
print(repr(c))  #> MyClass(literal_or_float=1.23, entry=123)

# OK!
c = MyClass.from_dict({"literal_or_float": "Auto", "entry": {"arg": "test"}})
print(repr(c))  #> MyClass(literal_or_float='Auto', entry=MoreDetails(arg='test'))
```

## Key Case Transformation in `v1`

### Overview  
This section provides details about key casing and its transformation in the upcoming `v1` major release. Additionally, it highlights the `v1` opt-in functionality available in [`v0.33.0`].

### Default Behavior  

When loading JSON, the **default** behavior is a 1:1 mapping between JSON keys and dataclass fields. For instance:  
- A field named `my_str` in a dataclass maps directly to a JSON key `my_str`.

### Key Casing Options  

[`KeyCase`](https://dataclass-wizard.readthedocs.io/en/latest/dataclass_wizard.v1.html#dataclass_wizard.v1.enums.KeyCase) introduces several key casing transformation options. Shorthand notations (single letters) are available for convenience.  

#### Valid Values  
- **`C` | `CAMEL`**: Converts strings to camel case.  
  Example: `my_field_name` → `myFieldName`  

- **`P` | `PASCAL`**: Converts strings to Pascal case (upper camel case).  
  Example: `my_field_name` → `MyFieldName`  

- **`K` | `KEBAB`**: Converts strings to kebab/lisp case.  
  Example: `myFieldName` → `my-field-name`  

- **`S` | `SNAKE`**: Converts strings to snake case.  
  Example: `myFieldName` → `my_field_name`  

- **`A` | `AUTO`**: Automatically maps JSON keys to dataclass fields by trying all valid transformations at runtime. Results are cached for subsequent lookups.  
  Example: `My-Field-Name` → `my_field_name`  

---

### Overriding the Default Behavior  

You can override the default behavior using one of the following methods:  

#### Option 1: Passing `key_case` When Subclassing  

```python3
@dataclass
class Test(JSONWizard, key_case='C'):
    my_str: str
    my_bool_test: bool
    my_float: float = 1.23

d = {'myStr': 'test', 'myBoolTest': True}

print(repr(Test.from_dict(d)))
# Output: Test(my_str='test', my_bool_test=True, my_float=1.23)
```

#### Option 2: Using `Meta` Settings  

```python3
@dataclass
class Test(JSONWizard):

    class _(JSONWizard.Meta):
        v1 = True
        v1_key_case = 'CAMEL'

    my_str: str
    my_bool_test: bool
    my_float: float = 1.23

d = {'myStr': 'test', 'myBoolTest': True, 'MyFloat': 42}

print(repr(Test.from_dict(d)))
# Output: Test(my_str='test', my_bool_test=True, my_float=1.23)
```

---

### `AUTO` Key Casing Transform  

The `AUTO` key casing mode (`A`) enables automatic detection of valid JSON key casing formats. It sequentially tries:  
1. Exact match with the dataclass field.  
2. `camelCase`.  
3. `PascalCase`.  
4. `kebab-case`.  
5. `Upper-Kebab`.  
6. `Upper_Snake`.  
7. `snake_case`.  

The transformation result is cached for optimized future lookups.  

#### Example  

```python3
@dataclass
class Test(JSONWizard, key_case='AUTO'):
    my_str: str
    my_bool_test: bool
    my_int: int
    my_float: float = 1.23

d = {'My-Str': 'test', 'myBoolTest': True, 'MyInt': 123, 'my_float': 42}

print(repr(Test.from_dict(d)))
# Output: Test(my_str='test', my_bool_test=True, my_int=123, my_float=42.0)
```

#### Shortcomings

There is one known limitation with the `AUTO` key casing transform and aliases in general. In `v1`, the library iterates over the dataclass fields instead of the input JSON object `o`. This design can lead to issues when *multiple* JSON keys map to a single dataclass field, as illustrated in the following example:

```python3
from dataclasses import dataclass
from dataclass_wizard import JSONWizard, fromdict
from dataclass_wizard.bases_meta import LoadMeta

@dataclass
class Container:
    id: int
    my_elements: list['MyElement']

@dataclass
class MyElement:
    order_index: int
    status_code: 'int | str'

d = {
    'id': '123',
    'myElements': [
        {'orderIndex': 111, 'statusCode': '200'},
        {'order_index': '222', 'status_code': 404}
    ]
}

LoadMeta(v1=True, v1_key_case='AUTO').bind_to(Container)

# Failure!
c = fromdict(Container, d)
```

Running the above code results in the following error:

```
dataclass_wizard.errors.MissingFields: `MyElement.__init__()` is missing required fields.
  - Provided: []
  - Missing: ['order_index', 'status_code']
  - Expected Keys: ['orderIndex', 'statusCode']
  - Input JSON: {"order_index": "222", "status_code": 404}
  - Key Transform: AUTO
Resolution: Ensure that all required fields are provided in the input. For more details, see:
  https://github.com/rnag/dataclass-wizard/discussions/167
```

This behavior is expected because, with the current `v1` implementation, there is no mechanism to map multiple JSON keys to a single dataclass field. As a result, the first key encountered becomes the "alias" for that field.

---

#### Next Steps

A test case replicating the example above will be created and marked as a `TODO` item for future resolution. This serves as a reminder to address the limitation in a future release.

### Recursive Types and Dataclasses with Cyclic References

Starting with version **0.34.0**, recursive types are supported out of the box (OOTB) with the `v1` opt-in, eliminating the need for `Meta` settings like `recursive_classes = True`.

This makes working with recursive dataclasses even easier and more streamlined. In addition, recursive types are now supported for the following Python type constructs:

- [NamedTuple](https://docs.python.org/3/library/typing.html#typing.NamedTuple)
- [TypedDict](https://docs.python.org/3/library/typing.html#typing.TypedDict)
- [Union](https://docs.python.org/3/library/typing.html#typing.Union)
- [Literal](https://docs.python.org/3/library/typing.html#typing.Literal)
- [Nested dataclasses](https://docs.python.org/3/library/dataclasses.html)
- [Type aliases](https://docs.python.org/3/library/typing.html#type-aliases) (introduced in Python 3.12+)

### Example Usage

Recursive types allow handling complex nested data structures, such as deeply nested JSON objects or lists. With `v0.34.0` of Dataclass Wizard, de/serializing these structures becomes seamless and more intuitive.

##### Recursive `Union`

First, define the Type Alias `JSON`.

For Python 3.9, use this `Union` approach:

```python3
from typing_extensions import TypeAlias
JSON: TypeAlias = 'str | int | float | bool | dict[str, JSON] | list[JSON] | None'
```

For Python 3.10 and above, use this simpler approach:

```python3
JSON = str | int | float | bool | dict[str, 'JSON'] | list['JSON'] | None
```

For Python 3.12+, you can use the `type` statement:

```python3
type JSON = str | int | float | bool | dict[str, JSON] | list[JSON] | None
```

Usage:

```python3
from dataclasses import dataclass
from dataclass_wizard import JSONWizard

@dataclass
class MyTestClass(JSONWizard):

    class _(JSONWizard.Meta):
        v1 = True

    name: str
    meta: str
    msg: JSON

x = MyTestClass.from_dict(
    {
        "name": "name",
        "meta": "meta",
        "msg": [{"x": {"x": [{"x": ["x", 1, 1.0, True, None]}]}}],
    }
)
assert x == MyTestClass(
    name="name",
    meta="meta",
    msg=[{"x": {"x": [{"x": ["x", 1, 1.0, True, None]}]}}],
)
```

> **Note**: The `type` statement in Python 3.12+ simplifies type alias definitions by avoiding string annotations for recursive references.

##### Recursive `Union` with Nested `dataclasses`

```python3
from dataclasses import dataclass, field
from dataclass_wizard import JSONWizard

@dataclass
class A(JSONWizard):

    class _(JSONWizard.Meta):
        v1 = True

    value: int
    nested: 'B'
    next: 'A | None' = None

@dataclass
class B:
    items: list[A] = field(default_factory=list)

x = A.from_dict(
    {
        "value": 1,
        "next": {"value": 2, "next": None, "nested": {}},
        "nested": {"items": [{"value": 3, "nested": {}}]},
    }
)
assert x == A(
    value=1,
    next=A(value=2, next=None, nested=B(items=[])),
    nested=B(items=[A(value=3, nested=B())]),
)
```

> **Note**: Nested `dataclasses` are particularly useful for representing hierarchical structures, such as trees or graphs, in a readable and maintainable way.

# Progress Overview

Here’s a summary of what has been completed and what’s still in progress:

- [x] Optimized deserialization (load) process
  - [x] Support for most Python types
  - [x] Full support for most `Meta` settings
  - [x] Introduction of new `v1_*` `Meta` settings
  - [x] Custom key casing transformations during deserialization (based on keys in the input JSON object)
  - [ ] Support `kw_only` init fields (`dataclasses` and Python 3.10+)
  - [x] Recursive type (and cyclic dataclass) support
  - [ ] Patterned Date and Time
  - [x] Add tests for coverage
- [ ] Optimized serialization (dump) process
  - [ ] Support for most Python types
  - [ ] Full support for most `Meta` settings
  - [ ] Custom key casing transformations during serialization (based on keys in the dataclass)
  - [ ] Add tests for coverage


[`v0.33.0`]: https://pypi.org/project/dataclass-wizard/0.33.0/