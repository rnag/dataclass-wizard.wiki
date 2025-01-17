*This discussion/wiki aims to create awareness about early opt-in for `v1`, which brings many new features -- such as complete `Union` or `|` type support -- and performance improvements in the de/serialization process.*

---

- [What's New In `V1`?](https://github.com/rnag/dataclass-wizard/wiki/V1:-What's-New%3F)
- [Load (De-serialization)](#load-de-serialization)
  - [Enhanced `Union` or `|` Type Parsing](#enhanced-union-or--type-parsing)
  - [Key Case Transformation in `v1`](#key-case-transformation-in-v1)
  - [Recursive Types and Dataclasses with Cyclic References](#recursive-types-and-dataclasses-with-cyclic-references)
- [Progress Overview](https://github.com/rnag/dataclass-wizard/wiki/V1:-Progress-Overview)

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

> [!NOTE]
> The `type` statement in Python 3.12+ simplifies type alias definitions by avoiding string annotations for recursive references.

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

> [!NOTE]
> Nested `dataclasses` are particularly useful for representing hierarchical structures, such as trees or graphs, in a readable and maintainable way.

[`v0.33.0`]: https://pypi.org/project/dataclass-wizard/0.33.0/