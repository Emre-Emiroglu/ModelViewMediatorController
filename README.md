# ModelViewMediatorController
ModelViewMediatorController provides a Model-View-Controller (MVC) architecture for Unity, enhanced with a Mediator pattern to decouple views from logic and state management. The package encourages clean separation of responsibilities and modularity through generic interfaces.

## Features
ModelViewMediatorController includes the following key features:
* MVC Architecture: Clear separation between data (Model), gameobject (View), and logic (Controller).
* Mediator Pattern: Views stay purely visual while Mediators handle signals and controller orchestration.
* Modular Design: Uses generic interfaces for easy extendability and reusability.
* AI Agent Skill: A Claude skill (`Skills~/unity-model-view-mediator-controller`) that teaches AI coding assistants how to build features with the package (see [Using with AI assistants](#using-with-ai-assistants-claude-skill)).

## Getting Started
Install via UPM with git URL

`https://github.com/Emre-Emiroglu/ModelViewMediatorController.git`

To install a specific version, append its tag, e.g. `https://github.com/Emre-Emiroglu/ModelViewMediatorController.git#ModelViewMediatorController-1.1.0`.

Clone the repository
```bash
git clone https://github.com/Emre-Emiroglu/ModelViewMediatorController.git
```
This project is developed using Unity version 6000.2.6f2.

## Usage
* Model: Create a model class that holds data.
    ```csharp
    public class MySettings { }
    
    public class MyModel : Model<MySettings>
    {
        public MyModel(MySettings settings) : base(settings) { }
        
        public override void LoadData() { }
        public override void SaveData() { }
    }
    ```

* View: Implement a view that will display the data.
    ```csharp
    public class MyView : View
    {
        public override void Show() => base.Show();
        public override void Hide() => base.Hide();
    }
    ```

* Mediator: The mediator ensures that the view and model do not directly communicate.
    ```csharp
    public class MyMediator : Mediator<MyModel, MySettings, MyView>
    {
        public MyMediator(MyModel model, MyView view) : base(model, view) { }
        
        public override void SetSubscriptions(bool isSubscribed) { }
    }
    ```

* Controller: Implement a controller to manage the flow between the model and view and execute an algorithm.
    ```csharp
    private class MyControllerOne : Controller<MyModel, MySettings, MyView>
    {
        public MyControllerOne(MyModel model, MyView view) : base(model, view) { }
        
        public override void Execute(params object[] parameters) { }
    }
    
    private class MyControllerTwo : Controller<MyModel, MySettings, MyView>
    {
        public MyControllerTwo(MyModel model, MyView view) : base(model, view) { }
        
        public override void Execute(params object[] parameters) { }
    }
    ```

* Generic interfaces: Model, view, mediator, and controller classes inherit generic interfaces written for them.
    ```csharp
    public interface IModel<out TSettings> where TSettings : class
    {
        public TSettings Settings { get; }
        
        public void LoadData();
        
        public void SaveData();
    }
    
    public interface IView
    {
        public void Show();
        
        public void Hide();
    }
    
    public interface IMediator<out TModel, TSettings, out TView>
        where TModel : IModel<TSettings>
        where TSettings : class
        where TView : IView
    {
        public TModel Model { get; }
         
        public TView View { get; }
         
        public void Initialize();
        
        public void Dispose();
        
        public void SetSubscriptions(bool isSubscribed);
    }
    
    public interface IController<out TModel, TSettings, out TView>
        where TModel : IModel<TSettings>
        where TSettings : class
        where TView : IView
    {
        public TModel Model { get; }
        
        public TView View { get; }
        
        public void Execute(params object[] parameters);
    }
    ```

## Using with AI assistants (Claude Skill)
The package ships an [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) in
`Skills~/unity-model-view-mediator-controller/` that teaches AI coding assistants (Claude Code, Claude.ai, etc.) how to
split a feature into Settings, Model, View, Mediator and Controllers, write them in the package's style, wire them
(VContainer, SignalBus or a manual composition root) and troubleshoot common problems.
(The `~` suffix makes Unity ignore the folder, so it adds nothing to your project build.)

The skill contains:
- `SKILL.md` – rules, responsibilities of each layer, workflow, quick reference and troubleshooting
- `references/api.md` – every type and member, generic constraints, controller parameters, lifecycle and wiring
- `references/examples.md` – complete examples (persistent coin HUD, VContainer scope, SignalBus messages, popup panel, shared model, gameplay view, refactoring a `MonoBehaviour`, tests)
- `templates/` – starting points for Settings, Model, View, Controller, Mediator, a composition root and a VContainer scope

**Claude Code** – copy the folder into your Unity project's skills directory:

```bash
mkdir -p .claude/skills && cp -r Packages/com.emreemiroglu.modelviewmediatorcontroller/Skills~/unity-model-view-mediator-controller .claude/skills/
```

If the package was installed via git URL, it lives in `Library/PackageCache/com.emreemiroglu.modelviewmediatorcontroller@<hash>/` instead;
or clone this repository and copy the folder from there. Use `~/.claude/skills/` to make it available in all projects.

> **Installed from a `.unitypackage`?** The skill is not included there: Unity does not import or export folders ending
> with `~`. Copy `Skills~/unity-model-view-mediator-controller` from this repository instead.

**Claude.ai / Claude Desktop** – zip the `unity-model-view-mediator-controller` folder and upload it under *Settings → Capabilities → Skills*.

Then just ask, e.g. *"Add a coin HUD that saves the coin count"*, *"Create a pause popup with a resume button"*,
*"Register the shop feature in VContainer"* or *"Refactor this HealthBar MonoBehaviour into MVC"*.

## Roadmap
Planned features for upcoming versions are listed in [ROADMAP.md](ROADMAP.md).

## Acknowledgments
Special thanks to the Unity community for their invaluable resources and tools.

For more information, visit the GitHub repository.
