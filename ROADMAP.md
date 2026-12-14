# ModelViewMediatorController Roadmap

Planned work after **1.1.0**. Items are grouped by target version; minor versions (1.x) stay
backward compatible, breaking changes wait for 2.0. Order inside a group is the suggested priority.

## 1.2.0 — Safer lifecycle

- `Mediator`: `IsInitialized` and a guard so a second `Initialize()` / `Dispose()` does not subscribe or unsubscribe twice.
- `Mediator`: implement `System.IDisposable`, so `using` and DI containers dispose it without extra code.
- Optional null checks (with clear messages) for the model, view and settings passed to the constructors.

## 1.3.0 — Typed controllers

- `Controller<TModel, TSettings, TView, TArg>` (and a two-argument variant) with a typed `Execute(TArg)`, keeping `Execute(params object[])` working.
- Controllers that don't need a view (model-only base class), instead of passing an unused view.

## 1.4.0 — Views and tooling

- Optional `CanvasGroupView` base class (show/hide without deactivating the GameObject, optional fade).
- Editor window that generates the Settings/Model/View/Mediator/Controller files of a feature from a name (same output as the skill templates).

## 2.0.0 — Breaking changes (only when needed)

- Revisit `params object[]` in `IController.Execute` in favour of typed parameters.

## Ongoing

- Keep the AI agent skill (`Skills~/unity-model-view-mediator-controller`) in sync with every API change.
- Add evaluation prompts for the skill (new UI panel, VContainer wiring, SignalBus messaging, refactoring a MonoBehaviour) and check them on each release.
- Continuous integration running Edit/Play Mode tests (e.g. GameCI).
