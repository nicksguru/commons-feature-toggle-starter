# FeatureTester

`guru.nicks.commons.feature.FeatureTester` — module `commons-feature-toggle-starter`.

A `java.util.function.Predicate<Feature>` that reports whether a feature is currently active. Inject the auto-configured bean into services that need a runtime feature check, either as a plain predicate (`test()`) or via the `checkState()` guard methods.

## Overview

- `test(Feature)` — the `Predicate` method: `true` if the feature is active *at the moment of the call*.
- `checkState(Feature)` — throws `FeatureDisabledException` when the feature is inactive; the most frequent use case.
- `checkState(Feature, Supplier<? extends RuntimeException>)` — same, but lets the caller supply a custom exception.
- Implemented by `FeatureTesterImpl` (delegates to Togglz's `FeatureManager`), auto-registered by `CommonsTogglzAutoConfiguration` unless you provide your own `FeatureTester` bean.
- When Togglz is switched off, a stub `Predicate<Feature>` bean (always `false`) is registered instead by `CommonsTogglzStubAutoConfiguration`.

## Quick Start

```java
import guru.nicks.commons.feature.FeatureTester;
import guru.nicks.commons.feature.exception.FeatureDisabledException;
import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class ReportService {

    private final FeatureTester featureTester;

    public Report buildReport() {
        featureTester.checkState(AppFeatures.REPORTS); // throws FeatureDisabledException if disabled
        // ... build and return the report
        return null;
    }

    public boolean isReportingAvailable() {
        return featureTester.test(AppFeatures.REPORTS);
    }
}
```

## Examples

### End-to-end feature-toggle flow

**1. Define the feature enum** — see [EnhancedFeature](EnhancedFeature.md):

```java
public enum AppFeatures implements EnhancedFeature {

    @Label("Reports")
    @EnabledByDefault
    REPORTS
}
```

**2. Point the starter to the enum** in `application.yml` — `CommonsTogglzAutoConfiguration` then registers an `EnumBasedFeatureProvider`, and Togglz's own starter provides the `FeatureManager`:

```yaml
togglz:
  enabled: true
  feature-enums: com.example.app.config.AppFeatures
```

**3. Check the feature state in code** — inject `FeatureTester` and use `checkState()` / `test()` as shown in Quick Start.

**4. (Optional) make whole beans conditional** — subclass `FeatureBeanPostProcessor` so that all public methods of an annotated bean are skipped (void) or fail with `FeatureDisabledException` (non-void) while the feature is disabled.

**5. Toggle at runtime** — the Togglz console is exposed as an actuator endpoint (`togglz-console`); edits pass through the configured `StateRepository` chain (guard → cache → storage → listener).

### Guard clause with a custom exception

```java
import guru.nicks.commons.feature.FeatureTester;
import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class ReportService {

    private final FeatureTester featureTester;

    public Report buildReport() {
        featureTester.checkState(AppFeatures.REPORTS,
                () -> new IllegalStateException("Reporting is switched off"));
        // ...
        return null;
    }
}
```

### Plain predicate usage

Because `FeatureTester` extends `Predicate<Feature>`, it composes with streams and can be injected anywhere a `Predicate<Feature>` is expected (the same type the stub auto-configuration provides):

```java
import guru.nicks.commons.feature.FeatureTester;
import lombok.RequiredArgsConstructor;

import java.util.List;
import java.util.stream.Collectors;

@RequiredArgsConstructor
public class MenuService {

    private final FeatureTester featureTester;

    public List<MenuItem> visibleItems(List<MenuItem> all) {
        return all.stream()
                .filter(item -> featureTester.test(item.getFeature()))
                .collect(Collectors.toList());
    }
}
```

## Notes

- **Never cache `test()` results**: feature states can be toggled at runtime manually and may depend on conditions such as the current date or the user's IP address (stated in the interface Javadoc).
- `checkState(Feature)` throws `FeatureDisabledException`, which inherits from `guru.nicks.commons.exception.http.NotImplementedException` (HTTP 501 semantics).
- The interface itself is functional: implementors only need `test()`; both `checkState()` overloads are `default` methods.
- `checkState(Feature, Supplier)` accepts any `RuntimeException` supplier — the supplier is only invoked when the feature is inactive.

## See Also

- [EnhancedFeature](EnhancedFeature.md) — define feature enums with metadata annotations
- [FeatureTesterImpl](impl/FeatureTesterImpl.md) — the default implementation (Togglz `FeatureManager`)
- [FeatureDisabledException](exception/FeatureDisabledException.md) — what `checkState()` throws
- [FeatureBeanPostProcessor](FeatureBeanPostProcessor.md) — make entire beans conditional on a feature
- [CommonsTogglzAutoConfiguration](config/CommonsTogglzAutoConfiguration.md), [CommonsTogglzStubAutoConfiguration](config/CommonsTogglzStubAutoConfiguration.md) — how the bean is registered
- [Module README](../../../../../README.md)
