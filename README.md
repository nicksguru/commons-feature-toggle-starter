# [Nicks.Guru](https://nicks.guru) Commons Feature Toggle Starter

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/feature-toggle-starter?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/feature-toggle-starter?label=&color=orange&cacheSeconds=10800)

Starter for making Spring beans functional/non-functional depending on feature states.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 300.* for Spring Boot 3 -->
            <version>400.261119.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
      <groupId>guru.nicks.commons</groupId>
      <artifactId>feature-toggle-starter</artifactId>
  </dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-feature-toggle-starter/apidocs).

This software adheres to the BDD (Behavior-Driven Development) approach. See module usage examples in Cucumber
test [scenarios](src/test/resources/cucumber/) and [steps](src/test/java/guru/nicks/cucumber/).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure).

#### `guru.nicks.commons.feature` — core feature-toggle API

| Class                                                                                   | Purpose                                                                                                 |
|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| [EnhancedFeature](docs/guru/nicks/commons/feature/EnhancedFeature.md)                   | Feature enum base interface: annotation-driven metadata readers and an `isActive()` misuse guard        |
| [FeatureBeanPostProcessor](docs/guru/nicks/commons/feature/FeatureBeanPostProcessor.md) | ByteBuddy bean wrapper that skips (void) or fails (non-void) method calls while the feature is disabled |
| [FeatureTester](docs/guru/nicks/commons/feature/FeatureTester.md)                       | `Predicate<Feature>` for runtime feature checks, with `checkState()` guard methods                      |

#### `guru.nicks.commons.feature.annotation` — feature attributes

| Class                                                                                  | Purpose                                                                                   |
|----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| [BehaviorIfDisabled](docs/guru/nicks/commons/feature/annotation/BehaviorIfDisabled.md) | Feature attribute documenting app behavior when the feature is disabled                   |
| [HowToToggle](docs/guru/nicks/commons/feature/annotation/HowToToggle.md)               | Feature attribute describing how to toggle; `toggleableOnline=false` forbids online edits |
| [Stability](docs/guru/nicks/commons/feature/annotation/Stability.md)                   | Feature attribute carrying the `FeatureStability` lifecycle status                        |

#### `guru.nicks.commons.feature.config` — auto-configuration

| Class                                                                                                              | Purpose                                                                                                         |
|--------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| [CommonsTogglzAutoConfiguration](docs/guru/nicks/commons/feature/config/CommonsTogglzAutoConfiguration.md)         | `togglz.enabled=true` (default): `FeatureTester` bean, single-enum `FeatureProvider`, actuator console endpoint |
| [CommonsTogglzStubAutoConfiguration](docs/guru/nicks/commons/feature/config/CommonsTogglzStubAutoConfiguration.md) | `togglz.enabled=false`: registers an always-false `Predicate<Feature>` so consumers keep working                |

#### `guru.nicks.commons.feature.domain` — DTOs and enums

| Class                                                                                                | Purpose                                                                      |
|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| [FeatureStability](docs/guru/nicks/commons/feature/domain/FeatureStability.md)                       | Lifecycle enum (ALPHA/BETA/RC/STABLE) with lowercase JSON representation     |
| [FeatureStateDto](docs/guru/nicks/commons/feature/domain/FeatureStateDto.md)                         | JSON-serializable DTO for Togglz `FeatureState` with builder and conversions |
| [NullableFeatureStateWrapper](docs/guru/nicks/commons/feature/domain/NullableFeatureStateWrapper.md) | Null-tolerant `FeatureState` wrapper for caches rejecting null values        |

#### `guru.nicks.commons.feature.exception` — exceptions

| Class                                                                                             | Purpose                                                               |
|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [FeatureDisabledException](docs/guru/nicks/commons/feature/exception/FeatureDisabledException.md) | Thrown instead of executing feature-guarded code (HTTP 501 semantics) |

#### `guru.nicks.commons.feature.impl` — implementations

| Class                                                                          | Purpose                                                           |
|--------------------------------------------------------------------------------|-------------------------------------------------------------------|
| [FeatureTesterImpl](docs/guru/nicks/commons/feature/impl/FeatureTesterImpl.md) | Default `FeatureTester` delegating to the Togglz `FeatureManager` |

#### `guru.nicks.commons.feature.repository` — state repositories

| Class                                                                                                                    | Purpose                                                                                      |
|--------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| [CachingFeatureStateRepository](docs/guru/nicks/commons/feature/repository/CachingFeatureStateRepository.md)             | `StateRepository` decorator caching states (including nulls) behind pluggable getter/updater |
| [ListenerFeatureStateRepository](docs/guru/nicks/commons/feature/repository/ListenerFeatureStateRepository.md)           | Last-in-chain repository logging every feature state change                                  |
| [ReadonlyGuardFeatureStateRepository](docs/guru/nicks/commons/feature/repository/ReadonlyGuardFeatureStateRepository.md) | First-in-chain repository forbidding online edits of non-toggleable features                 |
| [RedisCachingFeatureStateRepository](docs/guru/nicks/commons/feature/repository/RedisCachingFeatureStateRepository.md)   | Redis-backed caching of feature states with TTL and graceful read fallback                   |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2026 [nicks.guru](https://nicks.guru). All rights reserved.
