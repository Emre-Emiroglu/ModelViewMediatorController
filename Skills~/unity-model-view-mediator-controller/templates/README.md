# Templates

Starting points for one ModelViewMediatorController feature. Replace the placeholders, rename
each file to `{ClassName}.cs` (e.g. `Model.cs.txt` → `CoinModel.cs`), and move it to the
project's folder and namespace (match existing `Models/`, `Views/`, `Controllers/` folders).

| Placeholder | Meaning | Example |
|---|---|---|
| `__NAMESPACE__` | The project's namespace (match neighbouring files) | `MyGame.Runtime` |
| `__FEATURE__` | Feature name, PascalCase | `Coin` |
| `__ACTION__` | Controller action name, PascalCase | `AddCoin` |
| `__ACTION_CAMEL__` | Same action, camelCase (fields/parameters) | `addCoin` |
| `__MENU__` | Root of the *Assets → Create* menu | `MyGame` |

| File | Becomes | Notes |
|---|---|---|
| `Settings.cs.txt` | `{Feature}Settings` (`ScriptableObject`) | Skip if the feature reuses an existing settings type |
| `Model.cs.txt` | `{Feature}Model : Model<{Feature}Settings>` | Skip if the feature reuses an existing model |
| `View.cs.txt` | `{Feature}View : View` | One per visual object |
| `Controller.cs.txt` | `{Action}Controller` | One file per action; copy as often as needed |
| `Mediator.cs.txt` | `{Feature}Mediator` | One per view; add a constructor parameter + field per controller |
| `CompositionRoot.cs.txt` | `{Feature}Installer` (`MonoBehaviour`) | Wiring **without** DI |
| `Scope.cs.txt` | `{Feature}Scope` (VContainer `LifetimeScope`) | Wiring **with** VContainer; use instead of `CompositionRoot` |

Use either `CompositionRoot` or `Scope`, never both (the mediator would be initialized twice).

Remember to tell the user the editor steps: create the Settings asset, add the View component
and assign its fields, add the installer/scope to the scene and assign settings + view.
