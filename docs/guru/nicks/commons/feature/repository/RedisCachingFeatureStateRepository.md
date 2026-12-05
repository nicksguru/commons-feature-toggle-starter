# RedisCachingFeatureStateRepository

`guru.nicks.commons.feature.repository.RedisCachingFeatureStateRepository` — module `commons-feature-toggle-starter`.

`CachingFeatureStateRepository` pre-wired for Redis: feature states are cached as `NullableFeatureStateWrapper` values through a `RedisTemplate<String, Object>`, with a TTL per entry. Create instances via the static factory `of(...)` — the constructor is private.

## Overview

- `of(StateRepository delegate, RedisTemplate<String, Object> redisTemplate, Function<Feature, String> cacheKeyBuilder, Duration cacheTtl)` — the only way to instantiate.
- Reads: `redisTemplate.opsForValue().get(key)`; a Redis failure is logged (ERROR) and treated as a cache miss, falling back to the delegate (never breaks feature evaluation).
- Writes: `redisTemplate.opsForValue().set(key, wrapper, cacheTtl)`.
- TTL validation: must be non-null and non-negative (`ValiDsl.check(...)`), otherwise an exception is thrown at creation time.

## Quick Start

```java
import guru.nicks.commons.feature.repository.RedisCachingFeatureStateRepository;
import org.springframework.data.redis.core.RedisTemplate;
import org.togglz.core.repository.mem.InMemoryStateRepository;

import java.time.Duration;

var repository = RedisCachingFeatureStateRepository.of(
        new InMemoryStateRepository(), // your real delegate (JDBC, etc.)
        redisTemplate,
        feature -> "togglz:state:" + feature.name(),
        Duration.ofMinutes(5));
```

## Examples

### Inside a repository chain

```java
import guru.nicks.commons.feature.repository.ListenerFeatureStateRepository;
import guru.nicks.commons.feature.repository.ReadonlyGuardFeatureStateRepository;
import guru.nicks.commons.feature.repository.RedisCachingFeatureStateRepository;
import org.springframework.data.redis.core.RedisTemplate;
import org.togglz.core.repository.composite.CompositeStateRepository;
import org.togglz.core.repository.mem.InMemoryStateRepository;

import java.time.Duration;

var repository = RedisCachingFeatureStateRepository.of(
        new InMemoryStateRepository(),
        redisTemplate,
        feature -> "togglz:state:" + feature.name(),
        Duration.ofMinutes(5));

var chain = new CompositeStateRepository(
        new ReadonlyGuardFeatureStateRepository(),
        repository,
        new ListenerFeatureStateRepository());
```

### Cache key conventions

The `cacheKeyBuilder` receives the `Feature`; returning unique keys per feature is its responsibility:

```java
Function<Feature, String> cacheKeyBuilder = feature -> "features:" + feature.name();
```

## Notes

- Values stored in Redis are `NullableFeatureStateWrapper` records (JSON-serialized through the template's value serializer) — the template must be configured with a serializer able to deserialize them, and the value is what `cacheGetter` returns.
- A Redis outage degrades gracefully on reads (delegate lookup), but write errors surface: the parent class logs them (ERROR) and rethrows — see `CachingFeatureStateRepository`.
- The module declares `spring-data-redis` as a regular dependency; no Redis connection is attempted unless this repository is actually used.

## See Also

- [CachingFeatureStateRepository](CachingFeatureStateRepository.md) — the parent class and its caching semantics
- [NullableFeatureStateWrapper](../domain/NullableFeatureStateWrapper.md) — the cached value type
- [ReadonlyGuardFeatureStateRepository](ReadonlyGuardFeatureStateRepository.md), [ListenerFeatureStateRepository](ListenerFeatureStateRepository.md) — chain companions
- [Module README](../../../../../../README.md)
