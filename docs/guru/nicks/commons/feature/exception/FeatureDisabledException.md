# FeatureDisabledException

`guru.nicks.commons.feature.exception.FeatureDisabledException` — module `commons-feature-toggle-starter`.

Runtime exception thrown instead of executing code guarded by a disabled feature. Extends `guru.nicks.commons.exception.http.NotImplementedException` (HTTP 501 semantics), so REST endpoints translating business exceptions produce a 501 response.

## Overview

- Constructor: `FeatureDisabledException(Feature feature)` — message is `"Feature disabled: " + feature`.
- Thrown by `FeatureTester.checkState(Feature)` when the feature is inactive.
- Thrown by `FeatureBeanPostProcessor`-wrapped beans: for non-`void` methods and (in interceptor mode) controller endpoints while the feature is disabled.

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
        // ...
        return null;
    }
}
```

## Examples

### Catching it

```java
import guru.nicks.commons.feature.exception.FeatureDisabledException;

try {
    reportService.buildReport();
} catch (FeatureDisabledException e) {
    // e.getMessage() -> "Feature disabled: REPORTS"
}
```

### Custom exception via checkState

When a different exception type fits better, pass a supplier to `FeatureTester.checkState(Feature, Supplier)` — then `FeatureDisabledException` is not thrown at all:

```java
featureTester.checkState(AppFeatures.REPORTS,
        () -> new IllegalStateException("Reporting is switched off"));
```

## Notes

- Because the superclass maps to HTTP 501 (`HttpStatus.NOT_IMPLEMENTED`), uncaught instances surface as 501 responses in REST layers that translate HTTP-status-rooted exceptions.
- The message embeds `feature.name()` via `toString()` of the enum constant.

## See Also

- [FeatureTester](../FeatureTester.md) — `checkState()` throws this exception
- [FeatureBeanPostProcessor](../FeatureBeanPostProcessor.md) — throws it for guarded non-void methods
- [Module README](../../../../../../README.md)
