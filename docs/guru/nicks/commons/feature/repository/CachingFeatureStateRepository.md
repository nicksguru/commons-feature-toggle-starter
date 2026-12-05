# CachingFeatureStateRepository

`guru.nicks.commons.feature.repository.CachingFeatureStateRepository` — module `commons-feature-toggle-starter`.

`org.togglz.core.repository.StateRepository` decorator that caches feature states in front of any delegate repository. Cache access is fully pluggable (getter + updater functions), so the same class backs Caffeine, Redis (see `RedisCachingFeatureStateRepository`), `ConcurrentHashMap`, or anything else.

## Overview

- Constructor: `CachingFeatureStateRepository(StateRepository delegate, Function<Feature, NullableFeatureStateWrapper> cacheGetter, BiConsumer<Feature, NullableFeatureStateWrapper> cacheUpdater)`.
- `getFeatureState(Feature)` — cache hit returns the cached state; a miss delegates to the underlying repository and caches the result, including `null` states (wrapped as `NullableFeatureStateWrapper.EMPTY`).
- Caching `null` matters: it is the repository's way of saying "no explicit state", which makes `FeatureManager` fall back to `@EnabledByDefault` — without the wrapper, cache engines that reject nulls could not record that outcome.
- `setFeatureState(FeatureState)` — persists via the delegate first, then updates the cache.
- All constructor arguments are null-checked (`ValiDsl.checkNotNull`).

## Quick Start

```java
import guru.nicks.commons.feature.domain.NullableFeatureStateWrapper;
import guru.nicks.commons.feature.repository.CachingFeatureStateRepository;
import org.togglz.core.Feature;
import org.togglz.core.repository.mem.InMemoryStateRepository;

import java.util.concurrent.ConcurrentHashMap;

var cache = new ConcurrentHashMap<Feature, NullableFeatureStateWrapper>();

var repository = new CachingFeatureStateRepository(
        new InMemoryStateRepository(), // replace with your real storage (JDBC, etc.)
        cache::get,                    // must return null on cache miss
        cache::put);
```

## Examples

### Read path with cached nulls

```java
import guru.nicks.commons.feature.domain.NullableFeatureStateWrapper;
import org.togglz.core.repository.FeatureState;

FeatureState state = repository.getFeatureState(AppFeatures.REPORTS);
// 1st call: cache miss -> delegate lookup (may return null) -> result cached as wrapper
// 2nd call: served from cache, including the cached "no state" (EMPTY wrapper)
```

### Write path

```java
import guru.nicks.commons.feature.repository.CachingFeatureStateRepository;
import org.togglz.core.repository.FeatureState;

repository.setFeatureState(new FeatureState(AppFeatures.REPORTS, true));
// delegate is updated first, then the cache — an in-flight state never goes stale behind the write
```

### Chain position

Typical chain (via Togglz's `CompositeStateRepository`): guard first, cache next, storage last but one, listener last:

```java
import guru.nicks.commons.feature.repository.CachingFeatureStateRepository;
import guru.nicks.commons.feature.repository.ListenerFeatureStateRepository;
import guru.nicks.commons.feature.repository.ReadonlyGuardFeatureStateRepository;
import org.togglz.core.repository.composite.CompositeStateRepository;
import org.togglz.core.repository.mem.InMemoryStateRepository;

var chain = new CompositeStateRepository(
        new ReadonlyGuardFeatureStateRepository(),
        repository, // the CachingFeatureStateRepository from Quick Start
        new ListenerFeatureStateRepository());
```

## Notes

- **Cache getter contract:** return `null` for a cache miss; return the `EMPTY` wrapper to say "the state itself is null". `getFeatureState(Feature)` maps the wrapper back through `toFeatureState(Feature)`.
- **Write failure warning:** if the cache update in `setFeatureState(...)` throws, the exception is logged (ERROR) and rethrown — the delegate already holds the new state while the cache keeps serving the old one until TTL/eviction.
- The delegate may legitimately return `null`; that outcome is cached, so `@EnabledByDefault` features do not hit the delegate on every check.

## See Also

- [NullableFeatureStateWrapper](../domain/NullableFeatureStateWrapper.md) — what is actually cached
- [FeatureStateDto](../domain/FeatureStateDto.md) — the JSON-friendly state representation
- [RedisCachingFeatureStateRepository](RedisCachingFeatureStateRepository.md) — ready-made Redis-backed subclass
- [ReadonlyGuardFeatureStateRepository](ReadonlyGuardFeatureStateRepository.md), [ListenerFeatureStateRepository](ListenerFeatureStateRepository.md) — chain companions
- [Module README](../../../../../../README.md)
