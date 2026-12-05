# Stability

`guru.nicks.commons.feature.annotation.Stability` — module `commons-feature-toggle-starter`.

Custom Togglz feature attribute (`@FeatureAttribute("Stability")`) carrying the lifecycle status (`FeatureStability`) of a feature. Omit it for stable features to reduce visual noise — missing means `FeatureStability.STABLE`.

## Overview

- `FeatureStability value()` — one of `ALPHA`, `BETA`, `RC`, `STABLE`.
- Read back via `EnhancedFeature.getStability()`, which falls back to `FeatureStability.STABLE` when the annotation is absent.
- Visible in the Togglz console as the feature attribute "Stability".

## Quick Start

```java
import guru.nicks.commons.feature.EnhancedFeature;
import guru.nicks.commons.feature.annotation.Stability;
import guru.nicks.commons.feature.domain.FeatureStability;
import org.togglz.core.annotation.Label;

public enum AppFeatures implements EnhancedFeature {

    @Label("Dark mode")
    @Stability(FeatureStability.BETA)
    DARK_MODE,

    @Label("Reports") // no @Stability -> STABLE
    REPORTS
}
```

## Examples

### Reading the stability

```java
import guru.nicks.commons.feature.domain.FeatureStability;

AppFeatures.DARK_MODE.getStability(); // FeatureStability.BETA
AppFeatures.REPORTS.getStability();   // FeatureStability.STABLE (fallback)
```

## Notes

- `FeatureStability` serializes to lowercase in JSON (`"beta"`) via its `toString()` / `getStringValue()`; see the [FeatureStability](../domain/FeatureStability.md) page.
- The value participates in feature metadata only — it does not affect evaluation or default state.

## See Also

- [FeatureStability](../domain/FeatureStability.md) — the enum used as annotation value
- [EnhancedFeature](../EnhancedFeature.md) — the reader API (`getStability()`)
- [Module README](../../../../../../README.md)
