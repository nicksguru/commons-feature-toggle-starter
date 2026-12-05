# HowToToggle

`guru.nicks.commons.feature.annotation.HowToToggle` — module `commons-feature-toggle-starter`.

Custom Togglz feature attribute (`@FeatureAttribute("How to toggle")`) describing how a feature can be enabled or disabled. It carries both documentation (`value()`) and an enforced runtime flag (`toggleableOnline()`): features that require a rebuild are protected from online edits.

## Overview

- `String value()` — description of how to toggle the feature (e.g. which property/annotation to change and what to rebuild).
- `MODULE_REBUILD_REQUIRED` — built-in constant: `"edit @EnabledByDefault, rebuild module and applications"`.
- `boolean toggleableOnline() default false` — when `true`, the state can be edited in the Togglz console (or directly in the DB) and takes effect immediately; otherwise editing requires updating `@EnabledByDefault` and rebuilding the affected apps (bean creation is most likely affected).
- The default is `false` because the annotation is commonly used to describe non-togglable features.
- `EnhancedFeature.toggleableOnline()` reads this flag, falling back to `true` when the annotation is missing.

## Quick Start

```java
import guru.nicks.commons.feature.EnhancedFeature;
import guru.nicks.commons.feature.annotation.HowToToggle;
import org.togglz.core.annotation.Label;

public enum AppFeatures implements EnhancedFeature {

    @Label("Legacy CSV export")
    @HowToToggle(value = HowToToggle.MODULE_REBUILD_REQUIRED, toggleableOnline = false)
    LEGACY_CSV_EXPORT,

    @Label("Dark mode")
    @HowToToggle("flip the state in the Togglz console")
    DARK_MODE // toggleableOnline defaults to false here!
}
```

## Examples

### Toggleable online

Mark features whose state can be safely flipped at runtime (no bean wiring depends on them):

```java
import guru.nicks.commons.feature.annotation.HowToToggle;
import org.togglz.core.annotation.Label;

public enum AppFeatures implements EnhancedFeature {

    @Label("Dark mode")
    @HowToToggle(value = "flip in Togglz console", toggleableOnline = true)
    DARK_MODE
}
```

### Reading the flag

```java
import guru.nicks.commons.feature.annotation.HowToToggle;

AppFeatures.DARK_MODE.toggleableOnline();       // true
AppFeatures.DARK_MODE.findHowToToggle();        // Optional[flip in Togglz console]

AppFeatures.LEGACY_CSV_EXPORT.toggleableOnline(); // false (declared explicitly)
```

### Enforcement at runtime

`ReadonlyGuardFeatureStateRepository` throws `IllegalStateException` when someone attempts to persist a new state for a feature whose `EnhancedFeature.toggleableOnline()` is `false` (e.g. via the Togglz console).

## Notes

- `toggleableOnline` defaults to `false` — do not rely on the missing annotation to mean "not toggleable": `EnhancedFeature.toggleableOnline()` treats a *missing* annotation as `true` (stable, rebuild-free features usually carry no annotation at all).
- Editing a non-online-toggleable feature requires updating `@EnabledByDefault` and rebuilding the affected applications, because Spring bean creation is most likely affected (from the annotation Javadoc).
- `findHowToToggle()` returns `Optional.empty()` when `value()` is blank; multiple annotations with *different* values cause an `IllegalStateException`.

## See Also

- [EnhancedFeature](../EnhancedFeature.md) — the reader API (`toggleableOnline()`, `findHowToToggle()`)
- [ReadonlyGuardFeatureStateRepository](../repository/ReadonlyGuardFeatureStateRepository.md) — enforces `toggleableOnline()` on state edits
- [BehaviorIfDisabled](BehaviorIfDisabled.md) — companion attribute for disabled-state behavior
- [Module README](../../../../../../README.md)
