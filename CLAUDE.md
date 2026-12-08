# Flips

A Maven parent pom (`com.github.eneasinfanger:flips-pom`, published through JitPack, see `jitpack.yml`) for Paper Minecraft plugins. It has no `<modules>`: plugins are their own projects and use it as their parent with an empty `<relativePath/>`, so it is always resolved from the local Maven repo. Run `mvn -N install` here after changing it.

## Parent pom

The parent pom provides paper-api (provided), Lombok, JUnit and AssertJ (test), shading and **resource filtering** (`${...}` in `plugin.yml`/configs is substituted).

- Versions are properties that a child can override in its own `<properties>`: `java.version`, `paper.version`, `lombok.version`, `junit.version`, `commandapi.version`, `flips-loader.version`.
- Plugin versions are pinned in `<pluginManagement>`.
- Kotlin modules configure the Kotlin compiler themselves.
- A module needs `junit-jupiter-engine` in its own pom for tests to run.

## Commands

```bash
mvn -N install    # install the parent pom into ~/.m2 after changing it
```
