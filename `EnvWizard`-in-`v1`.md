Introducing `EnvWizard` in `v1` (opt-in)! As of `v0.38`, `EnvWizard` v1 introduces a new, explicit environment-loading engine with predictable behavior and expanded feature support. v1 is **opt-in only**
and does not affect existing users unless enabled.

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
