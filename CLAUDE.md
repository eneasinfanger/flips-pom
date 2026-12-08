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

## Code conventions

- Javadoc only on public API. For package-private or protected members only when necessary, and kept concise. Never on private members.
- Use Lombok where it fits (e.g. `@UtilityClass` instead of a private constructor and `final`). Members of a `@UtilityClass` that are statically imported must be declared `static` explicitly.
- Comments only where necessary; remove them when they become outdated.
- Pass state explicitly as parameters instead of reading it from mutable (e.g. nullable "currently running") fields. Unavoidable shared state goes into a small dedicated class.
- Java names should read like Java, not Kotlin (e.g. no `*Scope` for a class that runs actions).
- Lambda parameters get a short name (e.g. `s`) if the lambda is a one-liner or the parameter is used once right away.

## Tests

- Add unit tests while changing code, not at the end. Only for logic that can be tested without Paper/the server. Not everything needs a test. Keep them simple.
- Name tests `method_when_then` (or `feature_when_then`).
- Structure tests with `// arrange`, `// act`, `// assert` comments, without empty lines before `// act` or `// assert`.

## Commits

- Keep commits small. Related changes may be grouped.
- Subject: imperative and capitalized, without a trailing period (see `git log`). Body: plain sentences without manual line breaks.
- No `Co-Authored-By` line.
- Bump a version in its own `Release x.y.z` commit after all changes for that release, not together with a feature.
- Ask before implementing decisions with several options or big changes.
- Only commit when explicitly asked to. Permission for one commit does not cover follow-up changes.
