# Flips

A Maven multi-module parent for a set of Paper Minecraft plugins.

## Structure

- **Each `Flips*/` folder is its own nested git repo** and is git-ignored here. The root repo tracks only the parent build files (`pom.xml`, `copy-modules/`) and top-level docs. Commit inside the subproject you changed.
- Each subproject has its own `CLAUDE.md`.
- `FlipsLoader`: an in-house dependency-injection framework that every plugin shades in. It is standalone (no parent pom) and published via JitPack. Plugins reference it through the parent property `flips-loader.version`.
- `FlipsLibs`: shared utilities, shaded into every plugin.
- `FlipsAiCore` (local LLM) and `FlipsNpcs` (NPCs) are Kotlin plugins that expose APIs to other plugins. `FlipsRPG` (Kotlin) builds on both. `FlipsKotlin` is a plugin that provides the Kotlin libraries to all of them.
- `FlipsHttp` (Java) is a library plugin with a shared, hardened HTTP server for other plugins, meant to run behind a reverse proxy.
- The remaining `Flips*` modules are independent Java plugins.
- `copy-modules`: must stay the **last** module. It collects every built plugin jar into `target/modules/`.
- `testing/`: a local Paper test server (git-ignored).

## Parent pom

The parent pom provides paper-api (provided), Lombok, shading and **resource filtering** (`${...}` in `plugin.yml`/configs is substituted). Kotlin modules configure the Kotlin compiler themselves (copy the block from an existing Kotlin module) and get the Kotlin libraries from `FlipsKotlin` (`provided` scope plus `depend: [FlipsKotlin]`) instead of shading them. A module needs `junit-jupiter-engine` in its own pom for tests to run.

## Commands (from the repo root)

```bash
mvn package -DskipTests                                # build everything
mvn clean install -pl <Module> -pl copy-modules -am    # build one module + deps, collect its jar
mvn test -pl <Module> -am -Dtest=Class#method -Dsurefire.failIfNoSpecifiedTests=false
```

Test server scripts (Windows, in `testing/`): `start.bat` runs clean → build → copy and then starts the server with a debugger on port 5005. `buildflipsmodule.bat` builds a single module. `copy.bat` and `clean.bat` hold a **hard-coded list of plugin jars**: a new module must be added there.

## Adding a module

Create it as a nested repo. Add it to `<modules>` before `copy-modules`. Depend on FlipsLoader and FlipsLibs. Add its jar to `testing/copy.bat` and `testing/clean.bat`.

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
