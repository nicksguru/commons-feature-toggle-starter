# CommonsTogglzStubAutoConfiguration

`guru.nicks.commons.feature.config.CommonsTogglzStubAutoConfiguration` — module `commons-feature-toggle-starter`.

Fallback configuration registered when Togglz is switched off (`togglz.enabled=false` exactly). It provides a stub feature-check bean so that consumers — for example internal alerting that checks a feature to decide whether to send an alert or just log — keep working: all features are reported as disabled.

## Overview

- Single bean: `Predicate<Feature> featureTester()` that returns `false` for every feature.
- Condition: `@ConditionalOnProperty(prefix = "togglz", name = "enabled", havingValue = "false")` — only when the property is explicitly set to `false` (a missing property activates `CommonsTogglzAutoConfiguration` instead, thanks to its `matchIfMissing = true`).
- The bean is a plain `Predicate<Feature>`, the same functional type `FeatureTester` extends, so `Predicate<Feature>` injection points keep working without Togglz on the classpath being active.

## Quick Start

```yaml
togglz:
  enabled: false
```

```java
import lombok.RequiredArgsConstructor;
import org.togglz.core.Feature;

import java.util.function.Predicate;

@RequiredArgsConstructor
public class AlertingService {

    private final Predicate<Feature> featureTester; // stub: always false

    public void alert(String message) {
        if (featureTester.test(AppFeatures.ALERTING)) {
            // never reached while Togglz is disabled
        }
    }
}
```

## Examples

### Which beans exist in each mode

| `togglz.enabled` | Bean provided |
|---|---|
| `true` / missing | `FeatureTester` bean (see [CommonsTogglzAutoConfiguration](CommonsTogglzAutoConfiguration.md)) |
| `false` | stub `Predicate<Feature>` bean: `feature -> false` |

## Notes

- All features reported disabled is the safe default: code behind feature checks silently degrades instead of failing on a missing `FeatureManager`.
- No `FeatureManager` is required in this mode — Togglz's own starter beans back off along with this module's main configuration.

## See Also

- [CommonsTogglzAutoConfiguration](CommonsTogglzAutoConfiguration.md) — the real configuration when Togglz is on
- [FeatureTester](../FeatureTester.md) — the interface matching the stub's functional shape
- [Module README](../../../../../../README.md)
