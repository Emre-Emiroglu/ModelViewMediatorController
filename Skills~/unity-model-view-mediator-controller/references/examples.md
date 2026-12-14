# ModelViewMediatorController examples

Complete, copy-ready examples (package 1.1.0+). Each one lists the **editor steps** that cannot
be done from code — always pass these on to the user. UI examples use TextMeshPro (`TMPro`) and
`UnityEngine.UI`; swap in whatever the project uses.

## Contents
- [1. Coin HUD with persistence (manual wiring)](#1-coin-hud-with-persistence-manual-wiring)
- [2. The same feature with VContainer](#2-the-same-feature-with-vcontainer)
- [3. Cross-feature messages with SignalBus](#3-cross-feature-messages-with-signalbus)
- [4. Popup panel with show/hide and a CanvasGroup](#4-popup-panel-with-showhide-and-a-canvasgroup)
- [5. Controller with several / optional parameters](#5-controller-with-several--optional-parameters)
- [6. One model, several views (HUD + shop)](#6-one-model-several-views-hud--shop)
- [7. Gameplay feature (non-UI view)](#7-gameplay-feature-non-ui-view)
- [8. Refactoring a fat MonoBehaviour](#8-refactoring-a-fat-monobehaviour)
- [9. Tests](#9-tests)

## 1. Coin HUD with persistence (manual wiring)

Editor steps:
1. *Assets → Create → Game → Coin Settings* → set **Start Coins** / **Coins Per Click**.
2. On the HUD object (a child of the Canvas): add `CoinView`, assign the text and the button.
3. On a separate scene object (not the HUD): add `CoinInstaller`, assign the settings asset and the view.

```csharp
// CoinSettings.cs
using UnityEngine;

[CreateAssetMenu(fileName = "CoinSettings", menuName = "Game/Coin Settings")]
public sealed class CoinSettings : ScriptableObject
{
    #region Fields
    [Header("Coin Settings Fields")]
    [SerializeField, Min(0)] private int startCoins = 100;
    [SerializeField, Min(1)] private int coinsPerClick = 1;
    #endregion

    #region Getters
    public int StartCoins => startCoins;
    public int CoinsPerClick => coinsPerClick;
    #endregion
}
```

```csharp
// CoinModel.cs
using ModelViewMediatorController.Runtime;
using UnityEngine;

public sealed class CoinModel : Model<CoinSettings>
{
    #region Constants
    private const string CoinsKey = "Coins";
    #endregion

    #region Getters
    public int Coins { get; private set; }
    #endregion

    #region Constructor
    public CoinModel(CoinSettings settings) : base(settings) => LoadData();
    #endregion

    #region Executes
    public void Add(int amount)
    {
        Coins += amount;
        SaveData();
    }
    public bool TrySpend(int amount)
    {
        if (amount > Coins)
            return false;

        Coins -= amount;
        SaveData();
        return true;
    }
    public override void LoadData() => Coins = PlayerPrefs.GetInt(CoinsKey, Settings.StartCoins);
    public override void SaveData() => PlayerPrefs.SetInt(CoinsKey, Coins);
    #endregion
}
```

```csharp
// CoinView.cs
using ModelViewMediatorController.Runtime;
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public sealed class CoinView : View
{
    #region Fields
    [Header("Coin View Fields")]
    [SerializeField] private TMP_Text coinText;
    [SerializeField] private Button addButton;
    #endregion

    #region Getters
    public TMP_Text CoinText => coinText;
    public Button AddButton => addButton;
    #endregion
}
```

```csharp
// RefreshCoinTextController.cs
using ModelViewMediatorController.Runtime;

public sealed class RefreshCoinTextController : Controller<CoinModel, CoinSettings, CoinView>
{
    #region Constructor
    public RefreshCoinTextController(CoinModel model, CoinView view) : base(model, view) { }
    #endregion

    #region Executes
    public override void Execute(params object[] parameters) => View.CoinText.SetText(Model.Coins.ToString());
    #endregion
}
```

```csharp
// AddCoinController.cs
using ModelViewMediatorController.Runtime;

public sealed class AddCoinController : Controller<CoinModel, CoinSettings, CoinView>
{
    #region ReadonlyFields
    private readonly RefreshCoinTextController _refreshCoinTextController;
    #endregion

    #region Constructor
    public AddCoinController(CoinModel model, CoinView view, RefreshCoinTextController refreshCoinTextController)
        : base(model, view) => _refreshCoinTextController = refreshCoinTextController;
    #endregion

    #region Executes
    /// <param name="parameters">[0] int amount (optional, defaults to Settings.CoinsPerClick)</param>
    public override void Execute(params object[] parameters)
    {
        int amount = parameters is { Length: > 0 } ? (int)parameters[0] : Model.Settings.CoinsPerClick;

        Model.Add(amount);

        _refreshCoinTextController.Execute();
    }
    #endregion
}
```

```csharp
// CoinMediator.cs
using ModelViewMediatorController.Runtime;

public sealed class CoinMediator : Mediator<CoinModel, CoinSettings, CoinView>
{
    #region ReadonlyFields
    private readonly AddCoinController _addCoinController;
    private readonly RefreshCoinTextController _refreshCoinTextController;
    #endregion

    #region Constructor
    public CoinMediator(CoinModel model, CoinView view, AddCoinController addCoinController,
        RefreshCoinTextController refreshCoinTextController) : base(model, view)
    {
        _addCoinController = addCoinController;
        _refreshCoinTextController = refreshCoinTextController;
    }
    #endregion

    #region Core
    public override void Initialize()
    {
        base.Initialize();

        _refreshCoinTextController.Execute();   // initial state
    }
    public override void SetSubscriptions(bool isSubscribed)
    {
        if (isSubscribed)
            View.AddButton.onClick.AddListener(OnAddButtonClicked);
        else
            View.AddButton.onClick.RemoveListener(OnAddButtonClicked);
    }
    #endregion

    #region ButtonReceivers
    private void OnAddButtonClicked() => _addCoinController.Execute();
    #endregion
}
```

```csharp
// CoinInstaller.cs — composition root (no DI)
using UnityEngine;

public sealed class CoinInstaller : MonoBehaviour
{
    #region Fields
    [Header("Coin Installer Fields")]
    [SerializeField] private CoinSettings coinSettings;
    [SerializeField] private CoinView coinView;
    private CoinMediator _coinMediator;
    #endregion

    #region Core
    private void Awake()
    {
        CoinModel coinModel = new(coinSettings);
        RefreshCoinTextController refreshCoinTextController = new(coinModel, coinView);
        AddCoinController addCoinController = new(coinModel, coinView, refreshCoinTextController);

        _coinMediator = new CoinMediator(coinModel, coinView, addCoinController, refreshCoinTextController);
    }
    private void Start() => _coinMediator.Initialize();
    private void OnDestroy() => _coinMediator?.Dispose();
    #endregion
}
```

Note: a controller may call another controller (here `AddCoinController` reuses the refresh),
but it is injected, never created inside `Execute`.

## 2. The same feature with VContainer

Only the mediator and the installer change. Editor steps: replace `CoinInstaller` with a
`CoinScope` (`LifetimeScope`) object, assign settings and view.

```csharp
// CoinMediator.cs — add the VContainer interfaces, no other change
using System;
using ModelViewMediatorController.Runtime;
using VContainer.Unity;

public sealed class CoinMediator : Mediator<CoinModel, CoinSettings, CoinView>, IInitializable, IDisposable
{
    // ... identical body as in example 1 ...
}
```

```csharp
// CoinScope.cs
using UnityEngine;
using VContainer;
using VContainer.Unity;

public sealed class CoinScope : LifetimeScope
{
    #region Fields
    [Header("Coin Scope Fields")]
    [SerializeField] private CoinSettings coinSettings;
    [SerializeField] private CoinView coinView;
    #endregion

    #region Bindings
    protected override void Configure(IContainerBuilder builder)
    {
        ModelBindings(builder);
        ControllerBindings(builder);
        MediationBindings(builder);
    }
    private void ModelBindings(IContainerBuilder builder)
    {
        builder.RegisterInstance(coinSettings).AsSelf();
        builder.Register<CoinModel>(Lifetime.Singleton).AsSelf();
    }
    private static void ControllerBindings(IContainerBuilder builder)
    {
        builder.Register<RefreshCoinTextController>(Lifetime.Singleton).AsSelf();
        builder.Register<AddCoinController>(Lifetime.Singleton).AsSelf();
    }
    private void MediationBindings(IContainerBuilder builder)
    {
        builder.RegisterInstance(coinView).AsSelf();
        builder.RegisterEntryPoint<CoinMediator>().AsSelf();
    }
    #endregion
}
```

Do not also call `Initialize()` manually — the container does it (otherwise handlers run twice).
If the model is shared across scenes, register settings + model in the root/parent scope instead.

## 3. Cross-feature messages with SignalBus

Goal: when an enemy dies (gameplay feature) the coin HUD (UI feature) adds coins. Features
never reference each other's mediators — they communicate through signals.

```csharp
// EnemyKilledSignal.cs
public readonly struct EnemyKilledSignal
{
    public readonly int Reward;
    public EnemyKilledSignal(int reward) => Reward = reward;
}
```

Declare once (root scope / bootstrap): `signalBus.DeclareSignal<EnemyKilledSignal>();`

```csharp
// Controller in the enemy feature fires it
public override void Execute(params object[] parameters)
{
    // ... death logic ...
    _signalBus.Fire(new EnemyKilledSignal(Model.Settings.KillReward));
}
```

```csharp
// CoinMediator subscribes — inject SignalBus.Runtime.SignalBus through the constructor
public override void SetSubscriptions(bool isSubscribed)
{
    if (isSubscribed)
    {
        _signalBus.Subscribe<EnemyKilledSignal>(OnEnemyKilledSignal);
        View.AddButton.onClick.AddListener(OnAddButtonClicked);
    }
    else
    {
        _signalBus.Unsubscribe<EnemyKilledSignal>(OnEnemyKilledSignal);
        View.AddButton.onClick.RemoveListener(OnAddButtonClicked);
    }
}

#region SignalReceivers
private void OnEnemyKilledSignal(EnemyKilledSignal signal) => _addCoinController.Execute(signal.Reward);
#endregion
```

Without SignalBus: expose `public event Action<int> EnemyKilled;` on a shared model/service and
subscribe/unsubscribe in `SetSubscriptions` the same way.

## 4. Popup panel with show/hide and a CanvasGroup

The view stays active (so it can fade and its mediator's references stay valid); `Show`/`Hide`
are overridden.

Editor steps: the panel needs a `CanvasGroup`; assign it plus the close button to `PausePanelView`.

```csharp
using ModelViewMediatorController.Runtime;
using UnityEngine;
using UnityEngine.UI;

[RequireComponent(typeof(CanvasGroup))]
public sealed class PausePanelView : View
{
    #region Fields
    [Header("Pause Panel View Fields")]
    [SerializeField] private CanvasGroup canvasGroup;
    [SerializeField] private Button resumeButton;
    #endregion

    #region Getters
    public Button ResumeButton => resumeButton;
    #endregion

    #region Executes
    public override void Show() => SetVisible(true);
    public override void Hide() => SetVisible(false);
    private void SetVisible(bool isVisible)
    {
        canvasGroup.alpha = isVisible ? 1f : 0f;
        canvasGroup.interactable = isVisible;
        canvasGroup.blocksRaycasts = isVisible;
    }
    #endregion
}
```

```csharp
public sealed class PausePanelActivationController : Controller<GameModel, GameSettings, PausePanelView>
{
    public PausePanelActivationController(GameModel model, PausePanelView view) : base(model, view) { }

    /// <param name="parameters">[0] bool isPaused</param>
    public override void Execute(params object[] parameters)
    {
        bool isPaused = (bool)parameters[0];

        Model.SetPaused(isPaused);

        if (isPaused) View.Show();
        else View.Hide();
    }
}
```

## 5. Controller with several / optional parameters

```csharp
/// <param name="parameters">[0] CurrencyTypes type, [1] int amount, [2] bool isSet (optional, default false)</param>
public override void Execute(params object[] parameters)
{
    if (parameters is not { Length: >= 2 })
    {
        Debug.LogError($"{nameof(ChangeCurrencyController)} expects (CurrencyTypes, int[, bool]).");
        return;
    }

    CurrencyTypes type = (CurrencyTypes)parameters[0];
    int amount = (int)parameters[1];
    bool isSet = parameters.Length > 2 && (bool)parameters[2];

    Model.ChangeCurrencyValue(type, amount, isSet);
}

// call sites
_changeCurrencyController.Execute(CurrencyTypes.Coin, 50);
_changeCurrencyController.Execute(CurrencyTypes.Gem, 0, true);
```

More than ~3 arguments → pass one struct: `Execute(new PurchaseRequest(itemId, price, currency))`
and read `(PurchaseRequest)parameters[0]`.

## 6. One model, several views (HUD + shop)

`CoinModel` is created **once** and passed to both features; each view has its own mediator
and controllers, all typed with `CoinModel, CoinSettings`.

Add the price to the settings first: `[SerializeField, Min(0)] private int shieldPrice = 50;` and
`public int ShieldPrice => shieldPrice;` in `CoinSettings`.

```csharp
public sealed class ShopView : View
{
    [SerializeField] private Button buyShieldButton;
    [SerializeField] private TMP_Text messageText;
    public Button BuyShieldButton => buyShieldButton;
    public TMP_Text MessageText => messageText;
}

public sealed class BuyShieldController : Controller<CoinModel, CoinSettings, ShopView>
{
    private readonly RefreshCoinTextController _refreshCoinTextController;   // HUD controller, same model

    public BuyShieldController(CoinModel model, ShopView view, RefreshCoinTextController refreshCoinTextController)
        : base(model, view) => _refreshCoinTextController = refreshCoinTextController;

    public override void Execute(params object[] parameters)
    {
        bool success = Model.TrySpend(Model.Settings.ShieldPrice);

        View.MessageText.SetText(success ? "Shield bought!" : "Not enough coins");

        if (success)
            _refreshCoinTextController.Execute();
    }
}
```

With SignalBus, prefer firing a `CoinsChangedSignal` from the model-changing controller and
letting the HUD mediator refresh itself, so the shop doesn't depend on HUD controllers.

## 7. Gameplay feature (non-UI view)

Views don't have to be UI. A player view exposes scene components; controllers drive them.

```csharp
public sealed class PlayerView : View
{
    [SerializeField] private Rigidbody body;
    [SerializeField] private Animator animator;
    public Rigidbody Body => body;
    public Animator Animator => animator;
}

public sealed class PlayerMoveController : Controller<PlayerModel, PlayerSettings, PlayerView>
{
    private static readonly int SpeedHash = Animator.StringToHash("Speed");

    public PlayerMoveController(PlayerModel model, PlayerView view) : base(model, view) { }

    /// <param name="parameters">[0] Vector2 input</param>
    public override void Execute(params object[] parameters)
    {
        Vector2 input = (Vector2)parameters[0];
        Vector3 velocity = new Vector3(input.x, 0f, input.y) * Model.Settings.MoveSpeed;

        View.Body.linearVelocity = new Vector3(velocity.x, View.Body.linearVelocity.y, velocity.z);
        View.Animator.SetFloat(SpeedHash, velocity.magnitude);
    }
}
```

Per-frame input: the mediator subscribes to an input event (Input System `performed`/`canceled`,
or a tick from VContainer `ITickable` on the mediator) and calls the controller. Avoid boxing
in hot paths if it matters — use a typed method on the controller (see
`api.md#extending-without-editing-the-package`).

## 8. Refactoring a fat MonoBehaviour

Before:
```csharp
public class HealthBar : MonoBehaviour
{
    public Slider slider; public int maxHealth = 100; int _health;
    void Start() { _health = PlayerPrefs.GetInt("hp", maxHealth); slider.value = _health / (float)maxHealth; }
    public void Damage(int amount) { _health = Mathf.Max(0, _health - amount); PlayerPrefs.SetInt("hp", _health); slider.value = _health / (float)maxHealth; }
}
```

Split:
| Old code | New place |
|---|---|
| `maxHealth` | `HealthSettings.MaxHealth` (ScriptableObject) |
| `_health`, PlayerPrefs load/save, clamping | `HealthModel` (`Health`, `ApplyDamage(int)`, `LoadData`, `SaveData`) |
| `slider` | `HealthView.Slider` (getter) |
| `slider.value = ...` | `RefreshHealthBarController` |
| `Damage(int)` | `DamageController` (model change + refresh), executed by `HealthMediator` on a `DamageTakenSignal` or a hit event |
| `Start` | model constructor (`LoadData`) + `HealthMediator.Initialize` override (initial refresh) |

Callers that used `healthBar.Damage(10)` now fire a signal (or call the mediator's event source)
instead of referencing the view.

## 9. Tests

```csharp
using ModelViewMediatorController.Runtime;
using NUnit.Framework;
using UnityEngine;

public sealed class CoinFeatureTests
{
    private sealed class TestSettings { public int StartCoins = 10; }
    private sealed class TestModel : Model<TestSettings>
    {
        public int Coins;
        public int SaveCount;
        public TestModel(TestSettings settings) : base(settings) => LoadData();
        public override void LoadData() => Coins = Settings.StartCoins;
        public override void SaveData() => SaveCount++;
    }
    private sealed class TestView : View { }
    private sealed class AddController : Controller<TestModel, TestSettings, TestView>
    {
        public AddController(TestModel model, TestView view) : base(model, view) { }
        public override void Execute(params object[] parameters)
        {
            Model.Coins += parameters is { Length: > 0 } ? (int)parameters[0] : 1;
            Model.SaveData();
        }
    }
    private sealed class TestMediator : Mediator<TestModel, TestSettings, TestView>
    {
        public int SubscribeCalls, UnsubscribeCalls;
        public TestMediator(TestModel model, TestView view) : base(model, view) { }
        public override void SetSubscriptions(bool isSubscribed)
        {
            if (isSubscribed) SubscribeCalls++;
            else UnsubscribeCalls++;
        }
    }

    private TestView _view;

    [SetUp] public void SetUp() => _view = new GameObject("TestView").AddComponent<TestView>();
    [TearDown] public void TearDown() => Object.DestroyImmediate(_view.gameObject);

    [Test]
    public void Model_Loads_Defaults_From_Settings() =>
        Assert.AreEqual(10, new TestModel(new TestSettings()).Coins);

    [Test]
    public void Controller_Adds_Amount_And_Saves()
    {
        TestModel model = new(new TestSettings());
        AddController controller = new(model, _view);

        controller.Execute(5);
        controller.Execute();

        Assert.AreEqual(16, model.Coins);
        Assert.AreEqual(2, model.SaveCount);
    }

    [Test]
    public void Mediator_Initialize_And_Dispose_Toggle_Subscriptions()
    {
        TestMediator mediator = new(new TestModel(new TestSettings()), _view);

        mediator.Initialize();
        mediator.Dispose();

        Assert.AreEqual(1, mediator.SubscribeCalls);
        Assert.AreEqual(1, mediator.UnsubscribeCalls);
    }

    [Test]
    public void View_Hide_Deactivates_GameObject()
    {
        _view.Hide();
        Assert.IsFalse(_view.gameObject.activeSelf);
        _view.Show();
        Assert.IsTrue(_view.gameObject.activeSelf);
    }
}
```

Test asmdef: reference `ModelViewMediatorController.Runtime` and the project's runtime asmdef;
see `api.md#testing`.
