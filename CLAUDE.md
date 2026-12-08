# Flips

A Maven multi-module parent for a set of Paper Minecraft plugins.

## Structure

- **Each `Flips*/` module is its own git repo and lives next to this folder in `plugins/`.** This repo tracks only the parent `pom.xml` (`ch.eneas:Flips`, no `<modules>`) and top-level docs. Modules use it with an empty `<relativePath/>`, so it is always resolved from the local Maven repo: run `mvn -N install` here after changing it. `plugins/pom.xml` is an untracked aggregator (`flips-all`) that only lists the modules for building them together. Commit inside the subproject you changed.
- Each subproject has its own `CLAUDE.md`.
- `FlipsLoader`: an in-house dependency-injection framework that every plugin shades in. It is standalone (no parent pom) and published via JitPack. Plugins reference it through the parent property `flips-loader.version`.
- `FlipsLibs`: shared utilities, shaded into every plugin.
- `FlipsAiCore` (local LLM) and `FlipsNpcs` (NPCs) are Kotlin plugins that expose APIs to other plugins. `FlipsRPG` (Kotlin) builds on both. `FlipsKotlin` is a plugin that provides the Kotlin libraries to all of them.
- `FlipsHttp` (Java) is a library plugin with a shared, hardened HTTP server for other plugins, meant to run behind a reverse proxy.
- The remaining `Flips*` modules are independent Java plugins.
- `FlipsDev`: a development plugin that adds `/dev` to the test server (see below).
- `testing/`: a local Paper test server (git-ignored), managed by the shared `TestServer` script in `minecraft/tools/TestServer`.

## Parent pom

The parent pom provides paper-api (provided), Lombok, shading and **resource filtering** (`${...}` in `plugin.yml`/configs is substituted). Kotlin modules configure the Kotlin compiler themselves (copy the block from an existing Kotlin module) and get the Kotlin libraries from `FlipsKotlin` (`provided` scope plus `depend: [FlipsKotlin]`) instead of shading them. A module needs `junit-jupiter-engine` in its own pom for tests to run.

## Commands (from `plugins/`, the folder with the aggregator pom)

```bash
mvn package -DskipTests                                   # build everything
mvn clean package -pl <Module> -am -DskipTests         # build one module + deps
mvn test -pl <Module> -am -Dtest=Class#method -Dsurefire.failIfNoSpecifiedTests=false
(cd Flips && mvn -N install)                              # install the parent pom into ~/.m2 after changing it
```

Test server: run `java ../tools/TestServer/TestServer.java [module | --no-build]` (see its header) from `plugins/`. The script reads the modules from the aggregator pom.

## Adding a module

Create it as its own repo in `plugins/`. Add it to the aggregator `plugins/pom.xml`, use `ch.eneas:Flips` as parent with `<relativePath/>`. Depend on FlipsLoader and FlipsLibs.

## Using FlipsLoader (2.0+)

- Listeners, services and command registers are only discovered if they are `@Injectable`.
- By default, only the package of the plugin main class (and its sub-packages) is scanned.
- CommandAPI is an optional dependency: a plugin that uses `CommandRegister` must add `commandapi-paper-shade` itself.
- Initialization fails fast and rolls back. Errors in `startup()` or during command/listener registration stop the plugin's init.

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
