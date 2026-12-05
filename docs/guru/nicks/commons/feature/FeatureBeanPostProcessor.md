# FeatureBeanPostProcessor

`guru.nicks.commons.feature.FeatureBeanPostProcessor` — module `commons-feature-toggle-starter`.

Abstract `BeanPostProcessor` that wraps Spring beans in a ByteBuddy-generated subclass, making every intercepted method conditional on a feature state. Extend it with your own rule for matching beans to features (most commonly a custom annotation) and register the subclass as a bean.

## Overview

- `findRequiredFeature(Class<?>)` (abstract) — return the feature the given class depends on, or `Optional.empty()` to leave the bean untouched.
- When a feature is required, `postProcessAfterInitialization(...)` replaces the bean with a wrapper; the original class may be an AOP proxy and needs no default constructor (`ObjenesisStd` instantiation).
- While the feature is disabled **at the moment of the call**: `void` methods are skipped (logged at WARN), non-`void` methods throw `FeatureDisabledException` (returning `null` could impede business logic).
- `equals()`, `hashCode()` and `toString()` (canonical signatures) are always delegated to the wrapped bean, regardless of the feature state.
- The feature state is checked on **every** invocation — never cached, so console/DB toggles take effect immediately.
- Controllers (`@Controller` / `@RestController`, incl. derived annotations) are deliberately **not** wrapped — an `IllegalArgumentException` is thrown instead (see Notes).
- Nested `MethodCallInterceptor` (`@Value` / `@Builder`) holds the per-bean state and is what ByteBuddy delegates to.

## Quick Start

```java
import guru.nicks.commons.feature.FeatureBeanPostProcessor;
import guru.nicks.commons.feature.FeatureTester;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class FeatureToggleConfig {

    @Bean
    public FeatureAwarePostProcessor featureAwarePostProcessor(FeatureTester featureTester) {
        // FeatureTester extends Predicate<Feature>
        return new FeatureAwarePostProcessor(featureTester);
    }
}
```

```java
import guru.nicks.commons.feature.FeatureBeanPostProcessor;
import org.springframework.core.annotation.AnnotatedElementUtils;
import org.togglz.core.Feature;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.util.Optional;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface RequiresFeature {

    Feature value();
}

public class FeatureAwarePostProcessor extends FeatureBeanPostProcessor {

    public FeatureAwarePostProcessor(FeatureTester featureTester) {
        super(featureTester);
    }

    @Override
    public Optional<Feature> findRequiredFeature(Class<?> clazz) {
        return Optional.ofNullable(AnnotatedElementUtils.findMergedAnnotation(clazz, RequiresFeature.class))
                .map(RequiresFeature::value);
    }
}
```

Annotate a bean with `@RequiresFeature(AppFeatures.REPORTS)`: from then on, calling its public methods while the feature is disabled either skips the call (void) or throws `FeatureDisabledException` (non-void).

## Examples

### Behavior when the feature is disabled

| Method kind | Behavior while disabled |
|---|---|
| Non-controller, returns `void` | Not called at all; logged at WARN (semantically like an early `return` in the first statement) |
| Non-controller, returns non-`void` | `FeatureDisabledException` thrown (returning `null` may impede business logic) |

```java
import guru.nicks.commons.feature.annotation.RequiresFeature;
import guru.nicks.commons.feature.exception.FeatureDisabledException;

@RequiresFeature(AppFeatures.REPORTS)
public class ReportService {

    public void refreshCache() { /* skipped while disabled */ }

    public Report buildReport() { /* FeatureDisabledException while disabled */ ... return null; }
}
```

More complex cases (custom fallbacks, default values) require a manual `FeatureTester.checkState(Feature)` in the source code.

### equals(), hashCode() and toString()

These are delegated to the wrapped bean even while the feature is disabled. Equality is **asymmetric**: `wrapper.equals(target)` is `true`, but `target.equals(wrapper)` is `false` because the wrapper does not mirror the target's field state. Never mix raw and wrapped instances in the same collection.

```java
var wrappedBean = new HashSet<MenuItem>();
var rawBean = new MenuItem();

wrappedBean.contains(rawBean); // true only if stored first, per HashSet.contains() semantics
```

### MethodCallInterceptor (direct use)

The nested `MethodCallInterceptor` is public and builder-constructed; the Cucumber scenarios drive it directly. Each field maps to a builder method of the same name.

```java
import guru.nicks.commons.feature.FeatureBeanPostProcessor;
import guru.nicks.commons.feature.FeatureTester;

FeatureBeanPostProcessor.MethodCallInterceptor interceptor =
        FeatureBeanPostProcessor.MethodCallInterceptor.builder()
                .proxyTarget(targetBean)
                .proxyTargetIsController(false)
                .feature(AppFeatures.REPORTS)
                .featureTester(featureTester) // Predicate<Feature>
                .build();
```

### Introspection helpers

`isController(Class)` detects `@Controller`-meta-annotated classes; `findNonVoidPublicMethods(Class)` groups the public non-`void` methods of the whole class hierarchy by declaring class name (used to build the startup log message; handy for auditing what would throw).

```java
Map<String, List<Method>> risky = processor.findNonVoidPublicMethods(ReportService.class);
```

## Notes

- **Controllers cannot be wrapped** (as of Spring Boot 3.5.8): void endpoints (e.g. `@DeleteMapping`) stop being called no matter if the feature is enabled — root cause unknown. The post processor therefore throws `IllegalArgumentException` when applied to a controller.
- **Final classes cannot be wrapped**: the wrapper subclasses the target class (resolved through `AopUtils.getTargetClass(...)`, so JDK proxies are fine); a `final` target class fails with `IllegalArgumentException`. Consider making the class non-final or using interface-based proxies.
- Each wrap generates a **new** wrapper class (unique name suffix), and the wrapper is defined in the post processor's class loader — the target class must stay visible to it (public, not package-private).
- Final overrides of `equals()` / `hashCode()` / `toString()` in the target keep their inherited behavior (ByteBuddy cannot override final methods). `compareTo()`, `clone()` and `finalize()` are not intercepted.
- Exceptions thrown by the target are unwrapped from `InvocationTargetException`, so callers catch business exceptions (e.g. `BusinessException`) as usual.
- Intercepted methods: all public methods not declared by `Object`, plus canonical `equals()` / `hashCode()` / `toString()` — user overloads such as `equals(String)` are untouched.

## See Also

- [FeatureTester](FeatureTester.md) — manual feature checks in source code
- [FeatureDisabledException](exception/FeatureDisabledException.md) — thrown instead of calling guarded methods
- [CommonsTogglzAutoConfiguration](config/CommonsTogglzAutoConfiguration.md) — provides the `FeatureTester` bean this processor consumes
- [Module README](../../../../../README.md)
- Cucumber tests: [MethodCallInterceptor.feature](../../../../../src/test/resources/cucumber/MethodCallInterceptor.feature)
