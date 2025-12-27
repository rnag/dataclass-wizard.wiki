Introducing `EnvWizard` in `v1` (opt-in)! As of `v0.38`, `EnvWizard` v1 introduces a new, explicit environment-loading engine with predictable behavior and expanded feature support. v1 is **opt-in only**
and does not affect existing users unless enabled.

## Quickstart

```
pip install dataclass-wizard>=0.38,<1
```

If you need `.env` support, install `python-dotenv` via the `dotenv` extra:

```
pip install dataclass-wizard[dotenv]
```

Begin by importing and using `v1.EnvWizard`:

```python3
from dataclass_wizard.v1 import EnvWizard

class Apprentice(EnvWizard): ...
```

Nothing exciting happens yet -- but now, add a field to the newly-minted `@dataclass`:

```python3
from dataclass_wizard.v1 import EnvWizard

class Apprentice(EnvWizard):
    knows_wingardium_leviosa: bool
```

Instantiate an `Apprentice`:

```python3
a = Apprentice()
```

Since the one field `knows_wingardium_leviosa` is required, an error will be thrown without any corresponding key defined in the environment.

**Expected Error**

```
dataclass_wizard.errors.MissingVars: 
`Apprentice` has 1 required field missing in the environment:
    - knows_wingardium_leviosa -> KNOWS_WINGARDIUM_LEVIOSA

**Resolution options**

1. Set a default value for the field:

    class Apprentice:
        knows_wingardium_leviosa: bool = False

2. Provide the value during initialization:

    instance = Apprentice(knows_wingardium_leviosa=False)
```

When defining values, there are 3 common approaches to use:

1. Define it in the environment before calling the constructor:

```
os.environ['KNOWS_WINGARDIUM_LEVIOSA'] = '0'
```

OR

```
export KNOWS_WINGARDIUM_LEVIOSA=0
```

Then:

```
import os
from dataclass_wizard.v1 import EnvWizard


class Apprentice(EnvWizard):
    knows_wingardium_leviosa: bool


# skip if exporting it in the environment before calling the script
os.environ['KNOWS_WINGARDIUM_LEVIOSA'] = '0'

a = Apprentice()
print(a)
assert a.knows_wingardium_leviosa is False
```

Expected output:

```
Apprentice(knows_wingardium_leviosa=False)
```

Alternatively, pass it in the `__env__` parameter to `__init__()`:

```python3
a = Apprentice(__env__={'mapping': {'KNOWS_WINGARDIUM_LEVIOSA': False}})
```

if your IDE complains -- likely due to required value for `knows_wingardium_leviosa` not being passed in to `__init__()` -- then leverage `env_config` for an improved type hinting experience:

```python3
from dataclass_wizard.v1 import env_config
a = Apprentice(__env__=env_config(mapping={'KNOWS_WINGARDIUM_LEVIOSA': False}))
```

The third (and last) approach, is to pass it as keyword arguments or `**kwargs` directly in to the `__init__()` method:

```python3
a = Apprentice(knows_wingardium_leviosa='false')
```

Great, now let's move on dotenv support and `.env` files.

Run this command (Bash, not sure Windows equivalent):

```
echo 'knows_wingardium_leviosa=True' >> .env
```

Enable `env_file` in the `Meta` config:

```python3
class Apprentice(EnvWizard):
    class _(EnvWizard.Meta):
        env_file = True  # or '.env' or ('.env', )
    knows_wingardium_leviosa: bool
```

Alternativey, using `EnvMeta`:

```python3
from dataclass_wizard import EnvMeta
EnvMeta(env_file=True).bind_to(Apprentice)
```

Now instantiate `Apprentice` again:

```python3
a = Apprentice()
print(a)
```

Result:

```
Apprentice(knows_wingardium_leviosa=True)
```

## New `v1` Features

- Environment precedence is now configurable and explicit
- Support for nested `EnvWizard` dataclasses
- New aliasing model:
  - `v1_field_to_env_load` (load-only)
  - `v1_field_to_alias_dump` (dump-only)
- Added `Env(...)` and `Alias(env=...)` helpers for field-level env configuration
- Added `v1_pre_decoder` to decode JSON or delimited strings into `dict` / `list`
- Cached secrets and dotenv paths for improved performance
- Extended support for `kw_only=True` dataclasses or fields 
- v1 supports `__post_init__()` in generated `EnvWizard.__init__`
