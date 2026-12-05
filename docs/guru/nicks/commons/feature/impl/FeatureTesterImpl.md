# FeatureTesterImpl

`guru.nicks.commons.feature.impl.FeatureTesterImpl` — module `commons-feature-toggle-starter`.

Default `FeatureTester` implementation that delegates to Togglz's `org.togglz.core.manager.FeatureManager`. It is auto-registered by `CommonsTogglzAutoConfiguration`, so most applications never instantiate it directly.

## Overview

- `test(Feature)` returns `featureManager.isActive(feature)` — the state is evaluated on every call, never cached.
- Constructor takes a single `FeatureManager` (Lombok `@RequiredArgsConstructor`, with a runtime nullness check).
- Created only when no other `FeatureTester` bean exists (`@ConditionalOnMissingBean(FeatureTester.class)`).

## Quick Start

Nothing to do when using the starter as-is: inject the `FeatureTester` interface wherever a feature check is needed.

```java
import guru.nicks.commons.feature.FeatureTester;
import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class ReportService {

    private final FeatureTester featureTester; // actually a FeatureTesterImpl

    public boolean isReportingAvailable() {
        return featureTester.test(AppFeatures.REPORTS);
    }
}
```

## Examples

### Custom wiring / replacement

Define your own `FeatureTester` bean to override the auto-configured one — for example, to add logging or short-circuit logic around the Togglz `FeatureManager`:

```java
import guru.nicks.commons.feature.FeatureTester;
import guru.nicks.commons.feature.impl.FeatureTesterImpl;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.togglz.core.manager.FeatureManager;

@Configuration
public class FeatureToggleConfig {

    @Bean
    public FeatureTester featureTester(FeatureManager featureManager) {
        return new FeatureTesterImpl(featureManager);
    }
}
```

## Notes

- `FeatureManager` itself comes from `org.togglz:togglz-spring-boot-starter`, which this module depends on.
- With Togglz disabled (`togglz.enabled=false`) this bean is not created — `CommonsTogglzStubAutoConfiguration` registers a stub `Predicate<Feature>` instead.

## See Also

- [FeatureTester](../FeatureTester.md) — the interface this class implements (primary page)
- [CommonsTogglzAutoConfiguration](../config/CommonsTogglzAutoConfiguration.md) — auto-registration
- [CommonsTogglzStubAutoConfiguration](../config/CommonsTogglzStubAutoConfiguration.md) — the stub used when Togglz is off
- [Module README](../../../../../../README.md)
