---
name: unity-model-view-mediator-controller
description: Build and change features in a Unity project that uses the ModelViewMediatorController package (com.emreemiroglu.modelviewmediatorcontroller), an MVC framework where a Mediator sits between a View and its Controllers. Use whenever the user wants to add a new screen, panel, HUD, popup, menu or gameplay feature "the MVC/MVMC way", create or change a Model, Settings, View, Mediator or Controller, wire button clicks or signals to logic, persist feature data with LoadData/SaveData, register the classes in VContainer (LifetimeScope) or wire them by hand without DI, combine them with SignalBus, refactor a fat MonoBehaviour into Model/View/Mediator/Controller, or write tests for them. Also use when debugging events that never fire or fire twice, Initialize/Dispose never being called, InvalidCastException or IndexOutOfRangeException in Execute(params object[]), "type ... cannot be used as type parameter" generic constraint errors, or a view that disappears unexpectedly, and when the code references Model<TSettings>, View, Mediator<TModel, TSettings, TView>, Controller<TModel, TSettings, TView>, IModel, IView, IMediator, IController, SetSubscriptions or the ModelViewMediatorController.Runtime namespace.
---

# Unity ModelViewMediatorController

ModelViewMediatorController (`com.emreemiroglu.modelviewmediatorcontroller`, Unity 6000.2+)
is a tiny MVC framework in one namespace, `ModelViewMediatorController.Runtime`. It ships
**only base classes and interfaces** — no manager, no DI container, no reflection. Everything
is wired by the project (by hand or with a DI container such as VContainer).

A feature (`{Feature}`, e.g. `Currency`) is made of up to five classes that share **one
`TSettings` type**:

| Piece | Base type | Kind | Responsibility |
|---|---|---|---|
| `{Feature}Settings` | any `class` (usually a `ScriptableObject`) | data asset / POCO | Static configuration: defaults, limits, prefabs, texts |
| `{Feature}Model` | `Model<{Feature}Settings>` | plain C# class | Runtime state + persistence (`LoadData` / `SaveData`) |
| `{Feature}View` | `View` | `MonoBehaviour` | Visuals only: serialized UI/scene references exposed through getters; `Show`/`Hide` |
| `{Feature}Mediator` | `Mediator<{Feature}Model, {Feature}Settings, {Feature}View>` | plain C# class | Listens (view events, signals) and **delegates** to controllers |
| `{Action}Controller` | `Controller<{Feature}Model, {Feature}Settings, {Feature}View>` | plain C# class | One action/use case: changes the model, updates the view, fires signals |

```
 user input / signals
        │
        ▼
 View ──events──► Mediator ──Execute(args)──► Controller ──► Model (state, Load/Save)
  ▲                                              │              ▲
  └──────────── updates visuals ─────────────────┘              │
                                       Settings (config) ───────┘
```

Your job with this skill: split the feature into these pieces correctly, write them in the
package's style, wire them (composition root or DI), and tell the user which editor steps
remain (adding the View component, assigning references, creating the Settings asset).

## Hard rules

1. **Check installation and assembly references first.**
   - Installed? Look for `com.emreemiroglu.modelviewmediatorcontroller` in
     `Packages/manifest.json` (or `packages-lock.json`), or for the package files under `Assets/`
     if imported as a `.unitypackage`. If missing, tell the user to add it via
     *Package Manager → Add package from git URL* →
     `https://github.com/Emre-Emiroglu/ModelViewMediatorController.git`.
   - Assembly `ModelViewMediatorController.Runtime` is auto-referenced, so `Assembly-CSharp`
     sees it. Code in its **own asmdef** must list `"ModelViewMediatorController.Runtime"` in
     `references`, otherwise `CS0246 ... 'ModelViewMediatorController' could not be found`.
   - Add `using ModelViewMediatorController.Runtime;`.
2. **Never edit the package.** It is read-only under `Packages/` / `Library/PackageCache/`.
   Need more (e.g. typed parameters, a base view with fading)? Write a project-side base class
   that derives from the package types (see `references/api.md#extending-without-editing-the-package`).
3. **One `TSettings` per feature, the same in all four generic types.** The constraints are
   `TModel : IModel<TSettings>`, `TSettings : class`, `TView : IView`. A mediator/controller for
   `CurrencyModel` must be `Mediator<CurrencyModel, CurrencySettings, CurrencyView>` — using a
   different settings type gives `CS0311: The type 'CurrencyModel' cannot be used as type
   parameter 'TModel'`. `TSettings` must be a class (`struct` settings → `CS0452`).
4. **Nothing is called automatically.** The base classes have no Unity callbacks.
   - The **Model** does not load itself: call `LoadData()` (usually at the end of the model's
     constructor, falling back to defaults / `SaveData()` when there is nothing saved yet).
   - The **Mediator** subscribes only when someone calls `Initialize()` and unsubscribes only on
     `Dispose()`. Without DI, a composition-root `MonoBehaviour` must call them (`Start`/`OnDestroy`).
     With VContainer, add `IInitializable, IDisposable` (`VContainer.Unity`, `System`) to the mediator
     and register it with `RegisterEntryPoint<T>()` — the inherited `Initialize()`/`Dispose()`
     methods satisfy those interfaces.
   - `Mediator.Dispose()` is **not** `System.IDisposable` by itself; `using` or a container's
     auto-dispose only works if your mediator declares `IDisposable`.
5. **`SetSubscriptions(bool)` must be symmetric.** Every `+=`/`AddListener`/`Subscribe` in the
   `true` branch needs the matching `-=`/`RemoveListener`/`Unsubscribe` in the `false` branch,
   with the **same method** (never a lambda — it can't be removed). If you override
   `Initialize()`/`Dispose()`, call `base.Initialize()`/`base.Dispose()` or subscriptions never
   change. `Initialize()` has no guard: calling it twice subscribes twice (handlers run twice).
6. **Controllers take `params object[] parameters`.** Arguments are read by index and cast:
   `var amount = (int)parameters[0];`. Document the expected order in an XML comment, check
   `parameters.Length` when arguments are optional, and keep the cast types exact (`(int)` on a
   boxed `long`/`float` throws `InvalidCastException`). Calling `Execute()` gives an empty
   array, `Execute(null)` gives a **null** array, and passing an existing `object[]` passes it as
   the whole parameter list (see `references/api.md#controller-parameters`).
7. **Keep each layer in its lane.**
   - View: no game logic, no reference to model/mediator/controller/signal bus. Expose
     `[SerializeField] private` references through read-only properties (and, if needed, small
     visual methods like `SetCoins(string)`).
   - Mediator: no business logic; just route `View`/signal events to controllers. One mediator per view.
   - Controller: one responsibility; no subscriptions (the mediator owns them). Controllers don't
     know the mediator.
   - Model: no `UnityEngine` scene objects; state + persistence + small state-changing methods.
     A model can be shared by several mediators/controllers (e.g. `CurrencyModel` used by the
     HUD and the shop).
8. **`View.Hide()` deactivates the View's GameObject** (`SetActive(false)`): `OnDisable` runs,
   coroutines stop and children hide too. Never put a View on the same GameObject as the
   composition root / `LifetimeScope`, and override `Show`/`Hide` (e.g. `CanvasGroup` alpha +
   `blocksRaycasts`) when the object must stay active.
9. **Follow the package's code style** in code you write next to it: `sealed` classes,
   `#region Fields / ReadonlyFields / Getters / Constructor / Core / Executes / ...Receivers`
   blocks, `private` serialized fields with `camelCase`, `_camelCase` private fields, expression
   bodies for one-liners. Match the project's namespace and folder layout if it already uses
   the package (look for existing `Models/`, `Views/`, `Controllers/` folders, `*Mediator.cs`).

## Workflow: adding a feature

1. **Explore.** Find existing features (`grep -r "Mediator<" Assets`), the namespace/folder
   convention, and how they are wired: a VContainer `LifetimeScope` (`Configure(IContainerBuilder)`),
   another DI container, or a manual composition root. Check whether the project uses the
   SignalBus package (`SignalBus.Runtime`) for cross-feature messages.
2. **Split the feature.** List: settings values, model state + what is persisted, view
   references (buttons, texts, images), events the mediator listens to, and one controller per
   action. Reuse an existing model/settings if the feature extends one (e.g. a shop panel uses the
   existing `CurrencyModel`) — then the new mediator/controllers use *that* model's settings type.
3. **Write the classes** from `templates/` (placeholders are listed in `templates/README.md`).
   Check that none of the files exist yet; never overwrite user code.
4. **Wire it.**
   - VContainer: register settings with `RegisterInstance(settings)`, the model with
     `Register<{Feature}Model>(Lifetime.Singleton)`, the view (scene object) with
     `RegisterInstance(view)` (or `RegisterComponent`), controllers with `Register<T>(Lifetime.Singleton)`
     (or `RegisterEntryPoint<T>().AsSelf()` as existing scopes may do), the mediator with
     `RegisterEntryPoint<{Feature}Mediator>()`. Follow whatever the project's scopes already do.
   - No DI: use `templates/CompositionRoot.cs.txt` — creates model, controllers and mediator in
     `Awake`, calls `Initialize()` in `Start` (or `OnEnable`) and `Dispose()` in `OnDestroy`
     (or `OnDisable`, matching the pair).
5. **Finish with the editor steps** for the user: add the View component to the UI object and
   assign its fields; create the Settings asset (*Assets → Create → …* via the `[CreateAssetMenu]`
   on the settings class) and assign it to the scope / composition root; add the scope/root to
   the scene.

Full, realistic examples (HUD counter with persistence, popup panel, SignalBus wiring,
VContainer scope, manual composition root, refactoring a fat MonoBehaviour, tests):
`references/examples.md`. Exact API, lifecycle and edge cases: `references/api.md`.

## Quick reference

```csharp
using ModelViewMediatorController.Runtime;

public sealed class CoinModel : Model<CoinSettings>
{
    public int Coins { get; private set; }
    public CoinModel(CoinSettings settings) : base(settings) => LoadData();
    public void Add(int amount) { Coins += amount; SaveData(); }
    public override void LoadData() => Coins = PlayerPrefs.GetInt("coins", Settings.StartCoins);
    public override void SaveData() => PlayerPrefs.SetInt("coins", Coins);
}

public sealed class CoinView : View
{
    [SerializeField] private TMP_Text coinText;
    [SerializeField] private Button addButton;
    public TMP_Text CoinText => coinText;
    public Button AddButton => addButton;
}

public sealed class AddCoinController : Controller<CoinModel, CoinSettings, CoinView>
{
    public AddCoinController(CoinModel model, CoinView view) : base(model, view) { }
    /// <param name="parameters">[0] int amount (optional, defaults to Settings.CoinsPerClick)</param>
    public override void Execute(params object[] parameters)
    {
        int amount = parameters is { Length: > 0 } ? (int)parameters[0] : Model.Settings.CoinsPerClick;
        Model.Add(amount);
        View.CoinText.SetText(Model.Coins.ToString());
    }
}

public sealed class CoinMediator : Mediator<CoinModel, CoinSettings, CoinView>
{
    private readonly AddCoinController _addCoinController;
    public CoinMediator(CoinModel model, CoinView view, AddCoinController addCoinController)
        : base(model, view) => _addCoinController = addCoinController;

    public override void SetSubscriptions(bool isSubscribed)
    {
        if (isSubscribed) View.AddButton.onClick.AddListener(OnAddButtonClicked);
        else View.AddButton.onClick.RemoveListener(OnAddButtonClicked);
    }
    private void OnAddButtonClicked() => _addCoinController.Execute();
}
```

## Troubleshooting

| Symptom | Cause → fix |
|---|---|
| Button/signal handlers never run | Mediator's `Initialize()` never called (no composition root call, or VContainer registration without `IInitializable` / `RegisterEntryPoint`), or an `Initialize` override without `base.Initialize()`. |
| Handlers run twice | `Initialize()` called twice (e.g. manual call **and** VContainer entry point), duplicate registration, or two mediators for one view. |
| Handlers still run after the screen/scene is gone, `MissingReferenceException` | `Dispose()` never called, or the `false` branch of `SetSubscriptions` doesn't remove what the `true` branch added (lambda, different method, `RemoveAllListeners` on the wrong object). |
| `InvalidCastException` in `Execute` | Wrong argument order/type at the call site, or boxed numeric type mismatch (`(int)` on a `float`/`long`). Cast exactly; convert with `Convert.ToInt32` only on purpose. |
| `IndexOutOfRangeException` in `Execute` | Caller passed fewer arguments; check `parameters.Length`. |
| `NullReferenceException` on `parameters` | Caller wrote `Execute(null)`; use `Execute((object)null)` to pass one null argument, or guard `parameters == null`. |
| `CS0311` / `CS0315` generic constraint errors | Model's `TSettings` differs from the one given to `Mediator<,,>`/`Controller<,,>`, or the view doesn't derive from `View`/implement `IView`. |
| `CS0452` on `TSettings` | Settings is a `struct`; make it a `class` or `ScriptableObject`. |
| `CS0144` on `new` of a base class, or `AddComponent<View>()` logs "abstract" | `Model`/`View`/`Mediator`/`Controller` are abstract; derive `{Feature}Model`/`{Feature}View`/… and use those. |
| Model values are defaults every run | `LoadData()` never called, or `SaveData()` never called after changes. |
| Model `Settings` is null | Settings asset not assigned in the scope/composition root before the model is created. |
| Whole UI (or the composition root) disappears on `Hide()` | `Hide()` deactivates the View's GameObject; move the View to its own child object or override `Show`/`Hide`. |
| `CS0246 'ModelViewMediatorController' could not be found` | Project asmdef doesn't reference `ModelViewMediatorController.Runtime`. |

## Tests

Models, controllers and mediators are plain C# classes and are easy to test in EditMode; a
View needs a GameObject (`new GameObject().AddComponent<TestView>()`). Test asmdefs must
reference `ModelViewMediatorController.Runtime` (plus `UnityEngine.TestRunner`,
`UnityEditor.TestRunner`, `nunit.framework.dll`) and the project's own assembly. Destroy created
GameObjects in `[TearDown]` (`Object.DestroyImmediate` in EditMode). See `references/examples.md#9-tests`.
