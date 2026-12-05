# NullableFeatureStateWrapper

`guru.nicks.commons.feature.domain.NullableFeatureStateWrapper` — module `commons-feature-toggle-starter`.

Wrapper around a feature state that can itself hold `null` — as a single record carrying a `FeatureStateDto` which may be `null`. Cache engines (Redis, Caffeine) reject `null` values, and a `null` state is a meaningful result (the underlying repository simply has no entry, so Togglz falls back to `@EnabledByDefault`), hence this wrapper.

## Overview

- Record with a single field `FeatureStateDto featureStateDto` (nullable); implements `Serializable`.
- `EMPTY` — shared constant representing "no state".
- `of(FeatureState)` — factory: `null` state becomes `EMPTY`, anything else is wrapped as `FeatureStateDto.from(...)`.
- `toFeatureState(Feature)` — inverse conversion; returns `null` for `EMPTY`.
- Uses `FeatureStateDto` internally because `org.togglz.core.repository.FeatureState` cannot be directly deserialized by Jackson.

## Quick Start

```java
import guru.nicks.commons.feature.domain.NullableFeatureStateWrapper;
import org.togglz.core.repository.FeatureState;

NullableFeatureStateWrapper wrapper = NullableFeatureStateWrapper.of(featureState); // may wrap null
FeatureState restored = wrapper.toFeatureState(AppFeatures.REPORTS);                // null if EMPTY
```

## Examples

### Caching states that may be null

```java
import guru.nicks.commons.feature.domain.NullableFeatureStateWrapper;
import org.togglz.core.Feature;
import org.togglz.core.repository.FeatureState;
import org.togglz.core.repository.mem.InMemoryStateRepository;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

var cache = new ConcurrentHashMap<Feature, NullableFeatureStateWrapper>();

NullableFeatureStateWrapper missing = NullableFeatureStateWrapper.of(null); // EMPTY
cache.put(AppFeatures.REPORTS, missing); // caches "no state exists" explicitly
```

### Wrapper identity checks

```java
import guru.nicks.commons.feature.domain.NullableFeatureStateWrapper;

NullableFeatureStateWrapper.of(null);   // == NullableFeatureStateWrapper.EMPTY
wrapper.featureStateDto();              // the inner FeatureStateDto, or null
```

## Notes

- `EMPTY` is a singleton: `of(null)` returns it, so identity comparison (`wrapper == NullableFeatureStateWrapper.EMPTY`) is a valid emptiness check; alternatively inspect `featureStateDto()`.
- A cached `EMPTY` is not a cache miss — `CachingFeatureStateRepository` distinguishes "key not in cache" (`null` from the getter) from "state is null" (`EMPTY` wrapper).

## See Also

- [FeatureStateDto](FeatureStateDto.md) — the wrapped DTO
- [CachingFeatureStateRepository](../repository/CachingFeatureStateRepository.md) — primary consumer
- [RedisCachingFeatureStateRepository](../repository/RedisCachingFeatureStateRepository.md) — Redis-backed caching using this wrapper
- [Module README](../../../../../../README.md)
