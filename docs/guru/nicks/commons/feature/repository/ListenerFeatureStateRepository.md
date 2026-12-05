# ListenerFeatureStateRepository

`guru.nicks.commons.feature.repository.ListenerFeatureStateRepository` — module `commons-feature-toggle-starter`.

`org.togglz.core.repository.StateRepository` that only observes: it never contributes a state (`getFeatureState` always returns `null`, letting Togglz try the next repository) and logs every state change at INFO. Must be the **last** repository in the chain.

## Overview

- `getFeatureState(Feature)` — always returns `null` (pass-through in read chains).
- `setFeatureState(FeatureState)` — logs `"Feature state updated: <feature>=<enabled|disabled>"` and does nothing else.
- Useful as a lightweight audit/notification hook at the end of a `CompositeStateRepository` chain (replace the log line with real notification logic by extending/wrapping if needed).

## Quick Start

```java
import guru.nicks.commons.feature.repository.CachingFeatureStateRepository;
import guru.nicks.commons.feature.repository.ListenerFeatureStateRepository;
import org.togglz.core.repository.composite.CompositeStateRepository;
import org.togglz.core.repository.mem.InMemoryStateRepository;

var chain = new CompositeStateRepository(
        new InMemoryStateRepository(),        // real storage
        new ListenerFeatureStateRepository()); // logs every change
```

## Examples

### Chaining with guard and cache

```java
import guru.nicks.commons.feature.repository.CachingFeatureStateRepository;
import guru.nicks.commons.feature.repository.ListenerFeatureStateRepository;
import guru.nicks.commons.feature.repository.ReadonlyGuardFeatureStateRepository;
import org.togglz.core.repository.composite.CompositeStateRepository;

var chain = new CompositeStateRepository(
        new ReadonlyGuardFeatureStateRepository(), // first
        cachingRepository,                         // middle (see CachingFeatureStateRepository)
        new ListenerFeatureStateRepository());     // last
```

## Notes

- `getFeatureState` returning `null` is the documented contract for "no state here" — Togglz continues with the next repository in the chain.
- The repository performs no persistence; without a storage repository earlier in the chain, states would be logged but not saved.

## See Also

- [CachingFeatureStateRepository](CachingFeatureStateRepository.md) — typical predecessor in the chain
- [ReadonlyGuardFeatureStateRepository](ReadonlyGuardFeatureStateRepository.md) — the first chain element
- [Module README](../../../../../../README.md)
