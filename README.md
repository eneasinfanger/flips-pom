# flips-pom

A Maven parent pom for Paper Minecraft plugins. It provides the shared build setup so each plugin pom stays small.

## What it provides

- `paper-api` (provided), Lombok (provided), JUnit and AssertJ (test)
- Java 25, compiled with `--release`
- Shading with `maven-shade-plugin` and the services resource transformer
- Resource filtering: `${...}` in `plugin.yml` and configs is substituted
- The `paperweight-mappings-namespace: mojang` manifest entry
- Pinned plugin versions in `<pluginManagement>`

## Usage

Add the JitPack repository and use the pom as the parent of your plugin:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<parent>
    <groupId>com.github.eneasinfanger</groupId>
    <artifactId>flips-pom</artifactId>
    <version>1.0.0</version>
    <relativePath/>
</parent>
```

Maven reads the parent before your `<repositories>`, so if it cannot be resolved, add the JitPack repository to your `~/.m2/settings.xml` or install the parent locally with `mvn -N install`.

## Properties

A plugin can override any of these in its own `<properties>`:

| Property | Default |
|---|---|
| `java.version` | `25` |
| `paper.version` | `26.3.build.272-stable` |
| `lombok.version` | `1.18.48` |
| `junit.version` | `6.1.3` |
| `commandapi.version` | `12.1.0` |
| `flips-loader.version` | `2.1.0` |

## Notes

- A plugin needs `junit-jupiter-engine` in its own pom for tests to run.
- Kotlin plugins configure the Kotlin compiler themselves.
- After changing this pom locally, run `mvn -N install` so children pick it up from `~/.m2`.
