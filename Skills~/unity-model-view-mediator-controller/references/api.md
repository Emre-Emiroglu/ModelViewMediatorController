# ModelViewMediatorController API reference

Package: `com.emreemiroglu.modelviewmediatorcontroller` · Assembly: `ModelViewMediatorController.Runtime`
(auto-referenced, no dependencies) · Namespace: `ModelViewMediatorController.Runtime`.

## Contents
- [Interfaces](#interfaces)
- [Model&lt;TSettings&gt;](#modeltsettings)
- [View](#view)
- [Mediator&lt;TModel, TSettings, TView&gt;](#mediatortmodel-tsettings-tview)
- [Controller&lt;TModel, TSettings, TView&gt;](#controllertmodel-tsettings-tview)
- [Generic constraints and variance](#generic-constraints-and-variance)
- [Controller parameters](#controller-parameters)
- [Lifecycle](#lifecycle)
- [Wiring: VContainer](#wiring-vcontainer)
- [Wiring: without DI](#wiring-without-di)
- [Wiring: SignalBus](#wiring-signalbus)
- [Extending without editing the package](#extending-without-editing-the-package)
- [Testing](#testing)

## Interfaces

```csharp
public interface IModel<out TSettings> where TSettings : class
{
    TSettings Settings { get; }
    void LoadData();
    void SaveData();
}

public interface IView
{
    void Show();
    void Hide();
}

public interface IMediator<out TModel, TSettings, out TView>
    where TModel : IModel<TSettings> where TSettings : class where TView : IView
{
    TModel Model { get; }
    TView View { get; }
    void Initialize();
    void Dispose();
    void SetSubscriptions(bool isSubscribed);
}

public interface IController<out TModel, TSettings, out TView>
    where TModel : IModel<TSettings> where TSettings : class where TView : IView
{
    TModel Model { get; }
    TView View { get; }
    void Execute(params object[] parameters);
}
```

Older README versions showed `void Execute();` in `IController` — the real signature has
`params object[] parameters`.

## Model&lt;TSettings&gt;

`public abstract class Model<TSettings> : IModel<TSettings> where TSettings : class`

| Member | Behaviour |
|---|---|
| `Model(TSettings settings)` | Stores `settings`. Does **not** call `LoadData`. No null check. |
| `TSettings Settings { get; }` | Get-only; cannot be replaced after construction. |
| `abstract void LoadData()` | Your code: read persisted state (PlayerPrefs, JSON file, the PersistentData package, …). |
| `abstract void SaveData()` | Your code: write persisted state. |

Notes:
- No Unity dependency; can be constructed anywhere (also in EditMode tests).
- If the model has nothing to persist, implement both as empty methods (`{ }`).
- `LoadData`/`SaveData` are called only by your code. Typical: call `LoadData()` at the end of the
  constructor, and `SaveData()` inside each state-changing method (or on application pause/quit).
- Settings are usually shared configuration — don't write runtime state into a `ScriptableObject`
  settings asset (in the Editor that change is saved into the asset).
- First run: if loading throws or finds nothing, fall back to `Settings` defaults and `SaveData()`.

## View

`public abstract class View : MonoBehaviour, IView`

| Member | Behaviour |
|---|---|
| `virtual void Show()` | `gameObject.SetActive(true)` |
| `virtual void Hide()` | `gameObject.SetActive(false)` |

Notes:
- No `Awake`/`Start`/`OnEnable` in the base class — subclasses may add their own Unity messages freely.
- Abstract: always subclass (`AddComponent<View>()` fails at runtime).
- Hiding deactivates the whole GameObject (children too, coroutines stop, `OnDisable` runs).
  Override for `CanvasGroup` fades or animator-driven panels:
  ```csharp
  public override void Show() { canvasGroup.alpha = 1f; canvasGroup.blocksRaycasts = canvasGroup.interactable = true; }
  public override void Hide() { canvasGroup.alpha = 0f; canvasGroup.blocksRaycasts = canvasGroup.interactable = false; }
  ```
- `TView` only needs `IView`; a non-`MonoBehaviour` `IView` (e.g. a UI Toolkit wrapper around a
  `VisualElement`) works with mediators/controllers too.

## Mediator&lt;TModel, TSettings, TView&gt;

`public abstract class Mediator<TModel, TSettings, TView> : IMediator<TModel, TSettings, TView>`

| Member | Behaviour |
|---|---|
| `Mediator(TModel model, TView view)` | Stores both. No null checks, no subscriptions. |
| `TModel Model { get; }`, `TView View { get; }` | Get-only. |
| `virtual void Initialize()` | `SetSubscriptions(true)` |
| `virtual void Dispose()` | `SetSubscriptions(false)` |
| `abstract void SetSubscriptions(bool isSubscribed)` | Your code: subscribe (`true`) / unsubscribe (`false`). |

Notes:
- Not a `MonoBehaviour`; lives as long as whoever created it holds it.
- No "already initialized" guard — protect it yourself if `Initialize` may be called twice.
- `Initialize()`/`Dispose()` have the exact signatures of VContainer's `IInitializable` and
  `System.IDisposable`, so adding those interfaces to the subclass needs no extra code.
- Initial view state (e.g. show current values) belongs in an `Initialize` override after
  `base.Initialize()`, delegated to a controller.
- Controllers and other services are injected through the subclass constructor
  (`: base(model, view)`), stored in `private readonly` fields.

## Controller&lt;TModel, TSettings, TView&gt;

`public abstract class Controller<TModel, TSettings, TView> : IController<TModel, TSettings, TView>`

| Member | Behaviour |
|---|---|
| `Controller(TModel model, TView view)` | Stores both. |
| `TModel Model { get; }`, `TView View { get; }` | Get-only. |
| `abstract void Execute(params object[] parameters)` | Your code. |

Notes:
- A controller can be executed many times; keep it stateless or reset state per call.
- Extra dependencies (signal bus, other models, services) go into the subclass constructor.
- A controller that doesn't need the view still has to take one (the base constructor requires
  it); pass the feature's view.

## Generic constraints and variance

- All three generic types need `TModel : IModel<TSettings>`, `TSettings : class`, `TView : IView`.
- `TSettings` must be the model's settings type. `CoinModel : Model<CoinSettings>` →
  `Mediator<CoinModel, CoinSettings, CoinView>`.
- `IModel<out TSettings>`, `IMediator<out TModel, TSettings, out TView>` and
  `IController<out TModel, TSettings, out TView>` are covariant, so a mediator can hold several
  different controllers of the same feature in one list:
  `List<IController<CoinModel, CoinSettings, CoinView>>`, and
  `IController<CoinModel, CoinSettings, View>` can hold a controller typed with `CoinView`.

## Controller parameters

`Execute(params object[] parameters)` — C# `params` rules:

| Call | `parameters` |
|---|---|
| `Execute()` | empty array (`Length == 0`) |
| `Execute(5, true)` | `{ 5, true }` (values are boxed) |
| `Execute(null)` | **`null`** (null converts to `object[]`) |
| `Execute((object)null)` | `{ null }` |
| `Execute(myObjectArray)` | `myObjectArray` itself (not wrapped) |
| `Execute(myIntArray)` | `{ myIntArray }` (an `int[]` is not an `object[]`) |

Recommendations:
- Document order and types in a `/// <param name="parameters">` comment.
- Unbox with the exact type: `(int)parameters[0]`, `(CurrencyTypes)parameters[0]`.
  A boxed enum can be cast to its enum type or its underlying type.
- Optional arguments: `parameters is { Length: > 0 } ? (int)parameters[0] : defaultValue`.
- Several arguments → consider one small struct/record and pass it as `parameters[0]`.
- For a typed API, add a project-side typed method and let `Execute` forward to it
  (see [Extending](#extending-without-editing-the-package)).

## Lifecycle

```
construct Settings ─► construct Model (LoadData) ─► get View (scene) ─► construct Controllers
   ─► construct Mediator(model, view, controllers…) ─► Initialize() ─► SetSubscriptions(true)
   … events → mediator handlers → controller.Execute(...) …
   ─► Dispose() ─► SetSubscriptions(false)
```

Who calls `Initialize`/`Dispose` (exactly once each):
- VContainer: the container, if the mediator implements `IInitializable`/`IDisposable` and is
  registered as an entry point; `Dispose` when the `LifetimeScope` is destroyed (scene unload).
- Manual: the composition root `MonoBehaviour` (`Start`→`Initialize`, `OnDestroy`→`Dispose`).

## Wiring: VContainer

```csharp
using VContainer;
using VContainer.Unity;

public sealed class CoinScope : LifetimeScope
{
    [SerializeField] private CoinSettings coinSettings;   // ScriptableObject asset
    [SerializeField] private CoinView coinView;           // scene object

    protected override void Configure(IContainerBuilder builder)
    {
        builder.RegisterInstance(coinSettings).AsSelf();
        builder.Register<CoinModel>(Lifetime.Singleton).AsSelf();
        builder.RegisterInstance(coinView).AsSelf();
        builder.Register<AddCoinController>(Lifetime.Singleton).AsSelf();
        builder.RegisterEntryPoint<CoinMediator>().AsSelf();  // mediator: IInitializable, IDisposable
    }
}
```

- Models shared across scenes go in a parent/root scope (`Lifetime.Singleton` there); scene
  scopes only register views, controllers and mediators.
- With a single public constructor VContainer needs no `[Inject]`.
- The mediator must declare `IInitializable, IDisposable`; otherwise `RegisterEntryPoint` does
  not call `Initialize()`.
- Other DI containers (Zenject/Extenject: `IInitializable`, `IDisposable`, `BindInterfacesAndSelfTo`)
  work the same way.

## Wiring: without DI

A composition root `MonoBehaviour` per feature or per scene; see `templates/CompositionRoot.cs.txt`.

```csharp
public sealed class CoinInstaller : MonoBehaviour
{
    [SerializeField] private CoinSettings coinSettings;
    [SerializeField] private CoinView coinView;
    private CoinMediator _coinMediator;

    private void Awake()
    {
        var model = new CoinModel(coinSettings);
        var addCoinController = new AddCoinController(model, coinView);
        _coinMediator = new CoinMediator(model, coinView, addCoinController);
    }
    private void Start() => _coinMediator.Initialize();
    private void OnDestroy() => _coinMediator?.Dispose();
}
```

Share a model between features by creating it once (e.g. in a bootstrap object or a small
static/service holder) and passing the same instance to every feature's installer.

## Wiring: SignalBus

The SignalBus package (`com.emreemiroglu.signalbus`, namespace `SignalBus.Runtime`) is the usual
way for features to talk to each other:
- Signals are plain types (`readonly struct CoinsChangedSignal { public readonly int Coins; … }`).
- Each signal type must be declared once before subscribing/firing: `signalBus.DeclareSignal<T>()`
  (in the root scope / bootstrap); undeclared → exception.
- Mediators subscribe in `SetSubscriptions`: `_signalBus.Subscribe<T>(OnT)` / `Unsubscribe<T>(OnT)`.
- Controllers fire: `_signalBus.Fire(new CoinsChangedSignal(Model.Coins))`.
- The namespace and the class share the name `SignalBus`, so projects write the type as
  `SignalBus.Runtime.SignalBus`.
- Without the package, plain C# `event Action<T>` on a model or a service works the same way.

## Extending without editing the package

Typed controller (project-side base class):
```csharp
public abstract class TypedController<TModel, TSettings, TView, TArg> : Controller<TModel, TSettings, TView>
    where TModel : IModel<TSettings> where TSettings : class where TView : IView
{
    protected TypedController(TModel model, TView view) : base(model, view) { }
    public abstract void Execute(TArg arg);
    public sealed override void Execute(params object[] parameters) => Execute((TArg)parameters[0]);
}
```

Base view with fade, guarded mediator, etc. follow the same idea: derive from the package type in
the project's own assembly.

## Testing

- EditMode is enough for models, controllers and mediators; views need a GameObject:
  `var view = new GameObject("TestView").AddComponent<TestView>();` and
  `Object.DestroyImmediate(view.gameObject)` in `[TearDown]`.
- `View.Show/Hide` → assert `view.gameObject.activeSelf`.
- Test asmdef references: `ModelViewMediatorController.Runtime`, the project's runtime asmdef,
  `UnityEngine.TestRunner`, `UnityEditor.TestRunner`; `overrideReferences: true` with
  `nunit.framework.dll`; `defineConstraints: ["UNITY_INCLUDE_TESTS"]`.
- Settings as `ScriptableObject`: `ScriptableObject.CreateInstance<CoinSettings>()` (set private
  serialized fields through a test-only setter or reflection) or use a plain class settings in tests.
- Model persistence through `PlayerPrefs`: use a test-specific key or `PlayerPrefs.DeleteKey`
  in `[TearDown]`.
