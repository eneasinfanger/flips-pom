# TODO

Known bugs and loose ends found while analysing the modules. Remove an entry once it is fixed.

## FlipsLoader
- [ ] `Instantiator.createNewInstance`: the guard for non-static nested `@Injectable` classes is inverted. It throws when the declaring class *is* `@Injectable` or the plugin.
- [ ] `injectFields` only scans `getDeclaredFields()`, so `@Inject` fields declared in superclasses are never injected.
- [ ] The `commandapi-annotations` processor version in the parent pom differs from the CommandAPI runtime version that FlipsLoader shades.
- [ ] The version in the `README.md` dependency snippet is stale.

## FlipsLibs
- [ ] `JsonStorage.load` never closes its `FileReader`.
- [ ] `JsonStorage`/`YamlStorage` don't create parent directories on store; `ObjectStorage`/`TextListStorage` do.

## FlipsAlias
- [ ] There is no `onDisable` calling `FlipsLoader.deinitPlugin(this)`, so `Service.shutdown` never runs and aliases are never saved. Every change is lost on restart.

## FlipsTimer
- [ ] There is no `onDisable` calling `FlipsLoader.deinitPlugin(this)`. As a result the config is not saved, the task is not cancelled, and the server tick freeze is not reset.
- [ ] `run()` runs on an async task, but it changes timer state (unsynchronized with the commands) and calls main-thread Bukkit APIs (action bar, tick manager, broadcast).
- [ ] A missing `mode` key in `config.yml` causes an NPE (only an invalid value falls back to `LIVE_TIME`).

## FlipsChatGame
- [ ] `/cg reload` does not reschedule the timer, so a changed `challenge-delay` needs a restart.
- [ ] `saveResources()` copies the data files only if `config.yml` doesn't exist yet, so new resource files never reach existing servers.
- [ ] Text answers must match the solution's length exactly and are not trimmed.
- [ ] `/cg` has no permission checks.
- [ ] Unused code: `GameResult`, `CGProcessor.gameResults`, `CGConfigType.STRING_LIST`.

## FlipsFun
- [ ] The `BoostMace` settings map is keyed by `Player` and never cleared, so it leaks memory.
- [ ] Its `ChatColors` class has the same name as `ch.eneas.flips.libs.text.ChatColors`.

## FlipsPlugger
- [ ] Hot reload does not remove commands from the help map.

## FlipsPocketHomes
- [ ] `PocketWand.isPocketWand` compares the whole `ItemMeta`, so renaming, enchanting or changing the meta in code breaks recognition, including for wands players already own.

## FlipsAiCore
- [ ] The fallback defaults in code differ from the shipped `config.yml` (e.g. `backend` falls back to `litertlm` but ships as `llama-server`; `sampler.*` too).
- [ ] Leftover `FlipsAiRpg` strings (inference thread name, download User-Agent).

## FlipsRPG
- [ ] Nothing fires `AsyncPlayerEnterStructureEvent` / `AsyncPlayerInactivityEvent`, so Visit objectives can't progress.
