# BehaviorIfDisabled

`guru.nicks.commons.feature.annotation.BehaviorIfDisabled` — module `commons-feature-toggle-starter`.

Custom Togglz feature attribute (`@FeatureAttribute("If disabled")`) that documents what the application does when the feature is disabled. Place it on feature enum constants; read it back via `EnhancedFeature.findBehaviorIfDisabled()`.

## Overview

- `String value()` — free-text description of the disabled behavior (e.g. which endpoint stubs what).
- `STUBBED_WITH_HTTP_404` — built-in constant: `"stubbed with HTTP 404"`.
- The annotation is visible in the Togglz console as the feature attribute "If disabled".
- Target: enum constant fields (`@Target(ElementType.FIELD)`), runtime retention.

## Quick Start

```java
import guru.nicks.commons.feature.EnhancedFeature;
import guru.nicks.commons.feature.annotation.BehaviorIfDisabled;
import org.togglz.core.annotation.Label;

public enum AppFeatures implements EnhancedFeature {

    @Label("Legacy CSV export")
    @BehaviorIfDisabled(BehaviorIfDisabled.STUBBED_WITH_HTTP_404)
    LEGACY_CSV_EXPORT
}
```

## Examples

### Reading the attribute back

```java
import guru.nicks.commons.feature.annotation.BehaviorIfDisabled;

var description = AppFeatures.LEGACY_CSV_EXPORT.findBehaviorIfDisabled();
// Optional[stubbed with HTTP 404]
```

### Free-text description

```java
import guru.nicks.commons.feature.annotation.BehaviorIfDisabled;
import org.togglz.core.annotation.Label;

public enum AppFeatures implements EnhancedFeature {

    @Label("Passwordless login")
    @BehaviorIfDisabled("login form falls back to password auth")
    PASSWORDLESS_LOGIN
}
```

## Notes

- This annotation is purely declarative — it does not change any runtime behavior; it documents the behavior for operators (and shows up in the Togglz console).
- `EnhancedFeature.findBehaviorIfDisabled()` returns `Optional.empty()` when the annotation is missing or its value is blank; multiple annotations with *different* values cause an `IllegalStateException`.

## See Also

- [EnhancedFeature](../EnhancedFeature.md) — the reader API (`findBehaviorIfDisabled()`)
- [HowToToggle](HowToToggle.md) — companion attribute describing how to enable the feature
- [Module README](../../../../../../README.md)
