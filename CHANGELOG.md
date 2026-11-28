# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). Entries for new releases are generated with `cz bump`.

## [Unreleased]

### Security

- A control character inside a tool name, an argument name or an argument value could hide a rule keyword.
  Python treats several of them as whitespace (vertical tab, form feed, U+001C to U+001F, NEL), so inside a
  word they split the word in two: `del<VT>ete` did not match a `delete` keyword and the call was allowed.
  A name or value that contains one control character (category Cc, except tab, newline and carriage return)
  is now also rendered with it removed and with it as a space, and rules are matched against every
  rendering. This also applies to identifier values such as `skip<NUL>_audit`.
- **Behaviour change:** a tool name, argument name or value with more than one such control character is
  denied, because each one could be a separator or sit inside a word, and no fixed set of renderings covers
  every combination. For a nested argument, the characters in all its names are counted together. This also
  denies text with raw terminal colour codes and text with several form feeds. Pass your own
  `tool_call_formatter` if your tools legitimately receive such values.
- Checking whether an argument value is a single identifier no longer takes exponential time on crafted
  values.

Not covered:

- Tab, newline and carriage return, and whitespace characters that are not control characters, such as
  no-break space, U+2028 or ideographic space. They are always read as word separators, like an ordinary
  space, so `del<CR>ete` and `del<NBSP>ete` do not match a `delete` keyword.
- Any other invisible character. Only control characters are handled here. Zero-width space and similar
  characters are not removed by acgs-lite 3.x, and characters such as the Hangul filler (U+3164) are not
  removed by any supported acgs-lite version.
- Values and argument names that are not strings, mappings or sequences (for example `bytes`, sets or
  dataclass instances). They are rendered with `str()`, which may escape control characters.

## 0.2.0 (2026-11-20)

### Added

- Offline `examples/deny_and_audit.py`: one allowed and one denied AgentScope tool call, with an application
  decision trail.
- Regression coverage for nested JSON-native arguments and bytes/bytearray formatting against acgs-lite 4.0.0.

### Changed

- Runtime support now allows `acgs-lite>=3.0.1,<5`. The locked environment resolves acgs-lite 4.0.0; the CI
  `test-min` job keeps testing the 3.0.1 floor, and default compatibility behavior is unchanged.
- Document the compatibility matrix and acgs-lite 4.x production signing and JSON-only payload requirements.

## 0.1.0 (2026-10-28)

### Added

- `ACGSMiddleware`: an AgentScope 2.x agent middleware. Its `on_check_permission` hook checks each tool call's
  name and validated input against an ACGS constitution and returns `DENY` for blocking rules, `ASK` (AgentScope
  user confirmation, `bypass_immune=True`) for review-only matches, and AgentScope's own decision otherwise. Any
  error denies the call.
- `on_review="deny"` denies review calls without asking; review calls are also denied in `PermissionMode.DONT_ASK`.
- An execution check in `on_acting`: a tool runs only if the middleware allowed that exact call (call ID, tool
  name and raw input); anything else gets a `denied` tool result.
- `ACGSMiddleware.evaluate`; the `tool_call_formatter=` option.
