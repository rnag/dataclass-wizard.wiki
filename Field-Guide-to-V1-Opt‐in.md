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

[`v0.33.0`]: https://pypi.org/project/dataclass-wizard/0.33.0/