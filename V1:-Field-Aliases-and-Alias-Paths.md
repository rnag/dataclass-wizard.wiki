This feature, introduced in `v0.35.0`, allows setting alternate names for dataclass field(s) for de/serialization, as well as supported "nested paths" for de-serialization.

For example, an alternate name like `v-info` can be de-serialized to a dataclass field named `version_info`, or a nested path like `a.b.c[0]` can be de-serialized to a dataclass field.

For more info, check out the dedicated section:

* [Alias in V1 (`v0.35.0+`)](https://dataclass-wizard.readthedocs.io/en/latest/common_use_cases/v1_alias.html)