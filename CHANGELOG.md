# Changelog

Notable changes to `deki-gpio`. Engine and editor changes are in the
[engine changelog](https://github.com/dekiengine/deki-engine/blob/master/CHANGELOG.md).

A package's `minEngine` names the engine version it needs. Before 1.0 a
breaking change bumps the minor across the editor, the engine and every
package together, so a package with no changes of its own is still released
alongside one that has them.

## Unreleased

### Changed
- Code moved off C idioms, with no change in behaviour: `[[maybe_unused]]` in
  place of `(void)x`, `()` in place of `(void)` in parameter lists.

## 0.40.0

### Changed
- `minEngine` 0.40.0: built against engine 0.40.0. A build of this package
  from before does not load and is rebuilt.

## 0.22.0

### Changed
- `minEngine` 0.22.0: built against engine 0.22.0. A build of this package
  from before does not load and is rebuilt.

## 0.20.0

### Added
- `IDekiGPIO::WaitForEdge`: blocks until a counted pin's next edge, or a
  timeout, and returns within an interrupt's latency of it. For a signal that
  must be acted on at once, such as a panel's tearing-effect line. The
  default (a platform that cannot wait) returns false.
- `IDekiGPIO::TimeSinceEdge`: microseconds since a counted pin's last edge,
  so a display can tell where its panel is in a refresh. The default returns
  false.

## 0.19.0

### Changed
- `minEngine` 0.19.0: built against engine 0.19.0, whose component metadata records the package each class is in. A build of this package from before does not load and is rebuilt.

### Added
- Japanese, Simplified Chinese and Korean: `editor/lang/ja.json`, `zh.json`
  and `ko.json` translate the names, tooltips and enum values this
  package's components show in the Inspector.

## 0.18.0

### Changed
- `minEngine` 0.18.0. Reflection ABI 21: the package must be rebuilt.
- **Names follow the code style** (deki-engine/docs/codestyle): types, functions and enum values are PascalCase, constants kPascalCase, members m_PascalCase, locals and parameters camelCase. The code is formatted with clang-format 22.
- The functions the editor finds by name are PascalCase: DekiGPIORegisterComponents, DekiGPIOGetAutoComponentCount, DekiGPIOEnsureRegistered and the rest. Built against engine ABI 21; a build of this package from before does not load and is rebuilt.

### Removed
- The former names from before 0.16.0 (bare class names, and deki-gpio's
  `DekiEsp32::ESP32PinSetup`). A scene that old is upgraded with 0.17 first.

## 0.17.1

### Changed
- `minEngine` 0.17.0. Reflection ABI 20: the package must be rebuilt.

## 0.17.0

### Added
- `IDekiGPIO`: set a pin as output or input, write, read, and count edges by
  interrupt (`CountEdges` / `TakeEdges`), with `DekiGPIO::GetCurrent()` for the
  platform's implementation.
- `GpioPinSetup`: a boot step that drives one pin high or low, with an
  optional wait afterwards. It was `DekiEsp32::ESP32PinSetup` for a few days;
  scenes naming that load as this.
