## [1.1.0] - 2026-12-14

### Added
- **Claude Agent Skill** (`Skills~/unity-model-view-mediator-controller`): teaches AI assistants how to split a feature into Settings, Model, View, Mediator and Controllers, write them in the package's style, wire them (VContainer, SignalBus or a manual composition root) and troubleshoot common problems
  - `SKILL.md`: rules, responsibilities of each layer, workflow, quick reference and troubleshooting table
  - `references/api.md`: every type and member, generic constraints, `params object[]` behaviour, lifecycle, wiring with VContainer / without DI / with SignalBus, extending without editing the package, testing
  - `references/examples.md`: complete examples (persistent coin HUD, VContainer scope, SignalBus messages, popup with `CanvasGroup`, controller parameters, shared model, gameplay view, refactoring a fat `MonoBehaviour`, tests)
  - `templates/`: starting points for Settings, Model, View, Controller, Mediator, a composition root and a VContainer scope
- README section on using the package with AI assistants (the skill is not part of the `.unitypackage`; copy it from the repository)
- README: install instructions for a specific version tag
- `ROADMAP.md` with planned features

### Changed
- N/A

### Fixed
- README: `IController` interface snippet showed `Execute()`; the actual signature is `Execute(params object[] parameters)`
- `.unitypackage`: test assembly definitions now reference the Runtime assembly shipped in the package (in 1.0.0 they pointed to a missing GUID, so the tests did not compile)

### Removed
- N/A

## [1.0.0] - 2026-01-29

### Added
- Added Model-View-Controller (MVC) architecture implementation.
- Added Mediator pattern to decouple views from logic and state management.
- Added generic interfaces (IModel, IView, IMediator, IController) for extensibility.
- Added base classes (Model, View, Mediator, Controller) with core functionality.
- Added comprehensive unit tests for both Edit Mode and Play Mode scenarios.
- Added complete documentation with usage examples.

### Changed
- N/A

### Fixed
- N/A

### Removed
- N/A