# FeatureStateDto

`guru.nicks.commons.feature.domain.FeatureStateDto` — module `commons-feature-toggle-starter`.

JSON-serializable DTO mirroring Togglz's `org.togglz.core.repository.FeatureState` (which lacks a no-args constructor and therefore cannot be deserialized by Jackson directly). Use it whenever a feature state must cross a JSON boundary — e.g. cache values or REST payloads — and convert back with `toFeatureState(Feature)`.

## Overview

- Record fields: `String featureName`, `boolean enabled`, `String strategyId`, `Map<String, String> parameters`; implements `Serializable`.
- `@Builder(toBuilder = true)` — construct via `FeatureStateDto.builder()...build()`, or derive modified copies with `toBuilder()`.
- `from(FeatureState)` — collects all strategy parameters into a map and snapshots the state.
- `toFeatureState(Feature)` — converts back into a Togglz `FeatureState` (the feature enum instance must be supplied, since the DTO stores only its name).

## Quick Start

```java
import guru.nicks.commons.feature.domain.FeatureStateDto;
import org.togglz.core.repository.FeatureState;

FeatureStateDto dto = FeatureStateDto.from(featureState);

FeatureState restored = dto.toFeatureState(AppFeatures.REPORTS);
```

## Examples

### JSON round-trip

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import guru.nicks.commons.feature.domain.FeatureStateDto;
import org.togglz.core.repository.FeatureState;

ObjectMapper objectMapper = new ObjectMapper();

FeatureState state = featureManager.getFeatureState(AppFeatures.REPORTS);

String json = objectMapper.writeValueAsString(FeatureStateDto.from(state));
// {"featureName":"REPORTS","enabled":true,"strategyId":null,"parameters":{}}

FeatureStateDto dto = objectMapper.readValue(json, FeatureStateDto.class);
FeatureState restored = dto.toFeatureState(AppFeatures.REPORTS);
```

### Building and modifying

```java
import guru.nicks.commons.feature.domain.FeatureStateDto;

FeatureStateDto dto = FeatureStateDto.builder()
        .featureName("REPORTS")
        .enabled(true)
        .strategyId("percentage")
        .parameters(Map.of("percentage", "25"))
        .build();

FeatureStateDto half = dto.toBuilder()
        .parameters(Map.of("percentage", "50"))
        .build();
```

### Record accessors

```java
dto.featureName(); // "REPORTS"
dto.enabled();     // true
dto.strategyId();  // "percentage"
dto.parameters();  // {percentage=25}
```

## Notes

- `toFeatureState(Feature)` associates the state with the *passed* feature enum instance — the DTO stores only `featureName` as a string.
- A `null` parameters map is tolerated: it simply contributes no parameters; `strategyId` is copied as-is (may be `null`).
- `from(FeatureState)` parameter values are read via `featureState.getParameter(name)` for each of `getParameterNames()`.
- The record is `Serializable`, so it also survives Java serialization in addition to JSON.

## See Also

- [NullableFeatureStateWrapper](NullableFeatureStateWrapper.md) — null-tolerant wrapper around this DTO
- [CachingFeatureStateRepository](../repository/CachingFeatureStateRepository.md) — the repository caching these wrappers
- [Module README](../../../../../../README.md)
