# CommonsTogglzAutoConfiguration

`guru.nicks.commons.feature.config.CommonsTogglzAutoConfiguration` — module `commons-feature-toggle-starter`.

Auto-configuration active when `togglz.enabled` is `true` (the default — the condition uses `matchIfMissing = true`). It wires the `FeatureTester` bean, registers the app's feature enum as the only Togglz `FeatureProvider`, and adds the Togglz console to the actuator endpoint list.

## Overview

- `featureTester(FeatureManager)` — creates the `FeatureTester` bean (`FeatureTesterImpl` delegating to Togglz's `FeatureManager`) unless the application already defines one.
- Nested `Beans` configuration — `featureProvider()`: builds an `EnumBasedFeatureProvider` from the enum configured via the `togglz.feature-enums` property. Without this bean, Togglz *adds* features found in enums to those specified in properties (via `CompositeFeatureProvider`), producing two features with the same name — this starter replaces that with a single enum-based provider.
- `TogglzConsoleEndpoint` — an actuator `@Endpoint(id = "togglz-console")` with a dummy `@ReadOperation`, whose only purpose is to make the Togglz console show up in `/actuator` as a clickable link.
- Requires the `FeatureManager` bean provided by `org.togglz:togglz-spring-boot-starter`.

## Quick Start

```yaml
togglz:
  enabled: true
  feature-enums: com.example.app.config.AppFeatures
```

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

With this in place the `FeatureTester` bean is injectable, the enum is the single source of features, and `/actuator/togglz-console` is listed under `/actuator`.

## Examples

### Registered beans

| Bean | Type | Condition |
|---|---|---|
| `featureTester(FeatureManager)` | `FeatureTester` (actually `FeatureTesterImpl`) | no other `FeatureTester` bean exists |
| `featureProvider()` (nested `Beans`) | `org.togglz.core.spi.FeatureProvider` (actually `EnumBasedFeatureProvider`) | `togglz.enabled` is `true` or missing |
| `togglzConsoleEndpoint` | `TogglzConsoleEndpoint` (actuator `@Endpoint`) | always (this configuration) |

### Custom FeatureTester bean

`@ConditionalOnMissingBean(FeatureTester.class)` means an application-defined bean wins:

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

### Property must reference an enum

`featureProvider()` validates the configured class and throws `IllegalStateException("Configured class ... is not an enum")` if `togglz.feature-enums` does not point to an enum implementing `org.togglz.core.Feature`.

## Notes

- The nested `Beans` configuration exists to avoid a cyclic bean dependency: the outer class needs the `FeatureManager` that Togglz's configuration (triggered by the same property condition) creates.
- `togglz.feature-enums` accepts a single enum class here (bound via `@Value` into `Class<? extends Feature>`), not a comma-separated list.
- When `togglz.enabled=false`, this configuration backs off entirely — `CommonsTogglzStubAutoConfiguration` takes over.

## See Also

- [FeatureTester](../FeatureTester.md) — the bean created here (primary usage page)
- [FeatureTesterImpl](../impl/FeatureTesterImpl.md) — its default implementation
- [CommonsTogglzStubAutoConfiguration](CommonsTogglzStubAutoConfiguration.md) — what happens when Togglz is disabled
- [EnhancedFeature](../EnhancedFeature.md) — how to declare the feature enum
- [Module README](../../../../../../README.md)
