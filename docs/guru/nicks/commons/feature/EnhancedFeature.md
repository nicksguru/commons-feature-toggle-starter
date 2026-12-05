# EnhancedFeature

`guru.nicks.commons.feature.EnhancedFeature` — module `commons-feature-toggle-starter`.

Interface that feature enums should implement (it extends Togglz's `org.togglz.core.Feature`). It adds convenient readers for metadata annotations placed on enum constants, and blocks the misuse of `Feature.isActive()` in favor of the `FeatureTester` bean.

## Overview

- `isActive()` always throws `IllegalStateException`: feature states must never be cached or probed ad hoc — check them through the `FeatureTester` bean so runtime toggles take effect immediately.
- `toggleableOnline()` reads `HowToToggle#toggleableOnline()`, falling back to `true` when the annotation is missing (missing annotation = toggleable online).
- `getLabel()` reads `@Label` (Togglz annotation) and throws `IllegalStateException` when it is missing or blank.
- `getGroupNames()` collects all non-blank `@FeatureGroup` values into a sorted, distinct `List<String>`.
- `getStability()` reads `@Stability`, falling back to `FeatureStability.STABLE` when the annotation is missing.
- `findBehaviorIfDisabled()`, `findHowToToggle()` and `findOwner()` return `Optional<String>` for `@BehaviorIfDisabled`, `@HowToToggle` and `@Owner` values.
- `findAnnotations(...)` / `findAnnotationValue(...)` are the generic engines behind the readers above; lookup happens on the enum constant's `Field`, either merged (following meta-annotations) or declared-only.

## Quick Start

```java
import guru.nicks.commons.feature.EnhancedFeature;
import org.togglz.core.annotation.EnabledByDefault;
import org.togglz.core.annotation.Label;

public enum AppFeatures implements EnhancedFeature {

    @Label("Reports")
    @EnabledByDefault
    REPORTS
}
```

## Examples

### Fully annotated feature enum

Annotations are placed on the enum constants themselves. Only `@Label` is mandatory; everything else has a fallback (see Notes).

```java
import guru.nicks.commons.feature.EnhancedFeature;
import guru.nicks.commons.feature.annotation.BehaviorIfDisabled;
import guru.nicks.commons.feature.annotation.HowToToggle;
import guru.nicks.commons.feature.annotation.Stability;
import guru.nicks.commons.feature.domain.FeatureStability;
import org.togglz.core.annotation.EnabledByDefault;
import org.togglz.core.annotation.FeatureGroup;
import org.togglz.core.annotation.Label;
import org.togglz.core.annotation.Owner;

public enum AppFeatures implements EnhancedFeature {

    @Label("Reports")
    @EnabledByDefault
    @FeatureGroup("General")
    @Stability(FeatureStability.STABLE)
    @Owner("reporting-team")
    REPORTS,

    @Label("Legacy CSV export")
    @HowToToggle(value = HowToToggle.MODULE_REBUILD_REQUIRED, toggleableOnline = false)
    @BehaviorIfDisabled(BehaviorIfDisabled.STUBBED_WITH_HTTP_404)
    @Stability(FeatureStability.ALPHA)
    LEGACY_CSV_EXPORT
}
```

### Reading feature metadata

```java
import guru.nicks.commons.feature.annotation.HowToToggle;

AppFeatures.LEGACY_CSV_EXPORT.getLabel();          // "Legacy CSV export"
AppFeatures.LEGACY_CSV_EXPORT.getGroupNames();     // []  (no @FeatureGroup declared)
AppFeatures.LEGACY_CSV_EXPORT.getStability();      // FeatureStability.ALPHA
AppFeatures.LEGACY_CSV_EXPORT.toggleableOnline();  // false
AppFeatures.LEGACY_CSV_EXPORT.findHowToToggle();   // Optional[edit @EnabledByDefault, rebuild module and applications]
AppFeatures.LEGACY_CSV_EXPORT.findOwner();         // Optional.empty

AppFeatures.REPORTS.getLabel();                    // "Reports"
AppFeatures.REPORTS.getGroupNames();               // [General]
AppFeatures.REPORTS.getStability();                // FeatureStability.STABLE  (fallback)
AppFeatures.REPORTS.toggleableOnline();            // true                     (fallback)
AppFeatures.REPORTS.findBehaviorIfDisabled();      // Optional.empty
```

### Generic annotation lookup

`findAnnotations(Class, boolean)` returns all annotations of the given type on the enum constant — merged ones (including those reached via meta-annotations) or only those explicitly declared. `findAnnotationValue(Class, Function)` extracts a single non-blank value via the given mapper.

```java
import guru.nicks.commons.feature.EnhancedFeature;
import org.togglz.core.annotation.FeatureGroup;

var groups = AppFeatures.REPORTS.findAnnotations(FeatureGroup.class, true);
var owner = AppFeatures.REPORTS.findAnnotationValue(Owner.class, Owner::value);
```

### Why isActive() throws

Calling `AppFeatures.REPORTS.isActive()` always throws `IllegalStateException` with a message pointing to `FeatureTester`. Feature states can change at runtime (Togglz console, DB edits) or depend on conditions such as the current date or user's IP address, so the result must never be cached — always ask the `FeatureTester` bean instead:

```java
featureTester.checkState(AppFeatures.REPORTS); // throws FeatureDisabledException if disabled
```

## Notes

- `getLabel()` throws `IllegalStateException` when no non-blank `@Label` is declared — every feature must have a human-readable label (used, e.g., in the Togglz console).
- `getLabel()` deliberately searches **non-merged** annotations because `@FeatureGroup` itself carries a `@Label`; a merged search would pick up the group's label. `getGroupNames()` uses the merged search so that repeated/meta-annotated groups are all found.
- `findAnnotationValue(...)` throws `IllegalStateException` when several annotations of the same type with *different* non-blank values are found — a feature cannot have two owners, for example.
- Fallbacks for missing annotations: `toggleableOnline()` → `true`, `getStability()` → `FeatureStability.STABLE`, the three `find*()` methods → `Optional.empty()`.
- Annotation lookup resolves the enum constant via `getClass().getField(name())`, so it only works on real enum members.
- `getGroupNames()` returns a `List` (not a `Set`) on purpose: it is sorted, deduplicated and index-accessible.

## See Also

- [FeatureTester](FeatureTester.md) — the bean that must be used instead of `isActive()`
- [HowToToggle](annotation/HowToToggle.md), [BehaviorIfDisabled](annotation/BehaviorIfDisabled.md), [Stability](annotation/Stability.md) — the custom feature attributes
- [FeatureStability](domain/FeatureStability.md) — the stability lifecycle enum
- [ReadonlyGuardFeatureStateRepository](repository/ReadonlyGuardFeatureStateRepository.md) — enforces `toggleableOnline()` at runtime
- [CommonsTogglzAutoConfiguration](config/CommonsTogglzAutoConfiguration.md) — registers the enum as Togglz `FeatureProvider`
- [Module README](../../../../../README.md)
