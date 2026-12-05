# FeatureStability

`guru.nicks.commons.feature.domain.FeatureStability` — module `commons-feature-toggle-starter`.

Lifecycle enum for features: `ALPHA`, `BETA`, `RC`, `STABLE`. It is the value type of the `Stability` feature attribute; missing annotation means `STABLE`.

## Overview

- Four constants in ascending maturity: `ALPHA`, `BETA`, `RC`, `STABLE`.
- JSON-friendly: `@JsonValue` on `toString()` (backed by Lombok `@Getter` field `stringValue`) serializes each constant as its lowercase name (`"alpha"`, `"beta"`, `"rc"`, `"stable"`).
- `ofStringValue(String)` — `@JsonCreator` static factory converting a string back to the enum.
- Lombok `@Getter` provides `getStringValue()` for programmatic access to the lowercase form.

## Quick Start

```java
import guru.nicks.commons.feature.annotation.Stability;
import guru.nicks.commons.feature.domain.FeatureStability;
import org.togglz.core.annotation.Label;

public enum AppFeatures implements EnhancedFeature {

    @Label("Dark mode")
    @Stability(FeatureStability.BETA)
    DARK_MODE
}
```

## Examples

### String conversion

```java
import guru.nicks.commons.feature.domain.FeatureStability;

FeatureStability.RC.getStringValue();          // "rc"
FeatureStability.RC.toString();                // "rc" (same as getStringValue())
FeatureStability.ofStringValue("STABLE");      // FeatureStability.STABLE
```

### JSON serialization

```java
import com.fasterxml.jackson.databind.ObjectMapper;

String json = new ObjectMapper().writeValueAsString(FeatureStability.BETA);
// "beta"
```

## Notes

- Serialization emits the lowercase name, but `ofStringValue(String)` delegates to `valueOf(...)`, which matches constant names exactly and case-sensitively (`"STABLE"`, not `"stable"`).
- The enum is referenced by [Stability](../annotation/Stability.md) and read via `EnhancedFeature.getStability()`.

## See Also

- [Stability](../annotation/Stability.md) — the annotation using this enum
- [EnhancedFeature](../EnhancedFeature.md) — `getStability()` reader
- [Module README](../../../../../../README.md)
