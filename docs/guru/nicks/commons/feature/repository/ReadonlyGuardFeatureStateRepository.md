# ReadonlyGuardFeatureStateRepository

`guru.nicks.commons.feature.repository.ReadonlyGuardFeatureStateRepository` — module `commons-feature-toggle-starter`.

`org.togglz.core.repository.StateRepository` that protects features not meant to be edited online: any attempt to persist a state for a feature whose `EnhancedFeature.toggleableOnline()` is `false` fails with `IllegalStateException`. Must be the **first** repository in the chain.

## Overview

- `getFeatureState(Feature)` — always returns `null`, so Togglz falls through to the next repository in the chain; this repository is write-side only.
- `setFeatureState(FeatureState)` — when the feature implements `EnhancedFeature` and reports `toggleableOnline() == false` (i.e. `@HowToToggle(toggleableOnline = false)` or a missing annotation... see Notes), throws `IllegalStateException("Feature is not toggleable online: '<name>'")`; otherwise it is a no-op, letting the chain continue.
- Pairs with the `HowToToggle` annotation: features requiring a module rebuild cannot be flipped from the Togglz console or DB-backed edits.

## Quick Start

```java
import guru.nicks.commons.feature.repository.ListenerFeatureStateRepository;
import guru.nicks.commons.feature.repository.ReadonlyGuardFeatureStateRepository;
import org.togglz.core.repository.composite.CompositeStateRepository;
import org.togglz.core.repository.mem.InMemoryStateRepository;

var chain = new CompositeStateRepository(
        new ReadonlyGuardFeatureStateRepository(), // first: guard writes
        new InMemoryStateRepository(),             // real storage
        new ListenerFeatureStateRepository());     // last: audit log
```

## Examples

### Feature declaration that triggers the guard

```java
import guru.nicks.commons.feature.EnhancedFeature;
import guru.nicks.commons.feature.annotation.HowToToggle;
import org.togglz.core.annotation.Label;

public enum AppFeatures implements EnhancedFeature {

    @Label("Legacy CSV export")
    @HowToToggle(value = HowToToggle.MODULE_REBUILD_REQUIRED, toggleableOnline = false)
    LEGACY_CSV_EXPORT // setFeatureState() for it -> IllegalStateException
}
```

### Write-side behavior

```java
import guru.nicks.commons.feature.repository.ReadonlyGuardFeatureStateRepository;
import org.togglz.core.repository.FeatureState;

var guard = new ReadonlyGuardFeatureStateRepository();

guard.getFeatureState(AppFeatures.LEGACY_CSV_EXPORT); // null (pass-through)
guard.setFeatureState(new FeatureState(AppFeatures.LEGACY_CSV_EXPORT, true));
// IllegalStateException: Feature is not toggleable online: 'LEGACY_CSV_EXPORT'
```

## Notes

- The check applies only when the feature implements `EnhancedFeature`; a plain `org.togglz.core.Feature` passes through unguarded.
- A *missing* `HowToToggle` annotation means `toggleableOnline()` defaults to `true` — unannotated features are editable online.

## See Also

- [HowToToggle](../annotation/HowToToggle.md) — the annotation defining `toggleableOnline()`
- [EnhancedFeature](../EnhancedFeature.md) — the `toggleableOnline()` reader used here
- [ListenerFeatureStateRepository](ListenerFeatureStateRepository.md), [CachingFeatureStateRepository](CachingFeatureStateRepository.md) — chain companions
- [Module README](../../../../../../README.md)
