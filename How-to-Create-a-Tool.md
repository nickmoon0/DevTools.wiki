# 🧰 Creating Tools in DevToolsDashboard

This page explains how to create tools, tasks, and parameters that integrate with the **DevToolsDashboard**. Each tool is a class that inherits from `DevTool` and is automatically discovered at runtime when the application loads.

---

## 🛠️ Creating a Tool

To create a new tool:

1. **Create a class** in the `DevTools.Tools` project.
   - The class **must** have a constructor that accepts an `ILogger`.

2. **Inherit** from the abstract base class `DevTools.Common.DevTool`.

3. **Override** the `DisplayName` property — this value will appear in the dashboard UI.

4. *(Optional)* Override the `Description` property to provide extra context in the dashboard.

### 📦 Example

```csharp
public class ExampleTool : DevTool
{
    public ExampleTool(ILogger logger) : base(logger) { }

    public override string DisplayName => "Example Tool";

    public override string Description => "This tool demonstrates basic usage.";
}
```

---

## ⚙️ Creating Tasks

**Tasks** are methods users can execute from the dashboard UI. Any logs you write during task execution will be shown in the tool’s output view.

To define a task:

1. **Create a public method** in your tool class.
   - The method name will be used as the task label in the UI.

2. Add the `[Task]` attribute (`DevTools.Common.Attributes`).

3. *(Optional)* Provide a description via the `Task` attribute to show a tooltip on hover.

### ⚡ Example

```csharp
[Task("This task executes a sample process.")]
public void ExecuteSampleProcess()
{
    Logger.LogInformation("Running Sample Process...");
    // Task logic here
}
```

---

## 🧩 Creating ConfigParams

Use `ConfigParam` properties to collect user input from the dashboard UI before tasks run.

To define a ConfigParam:

1. **Create a public property** with `get` and `set`.

2. Add the `[ConfigParam]` attribute.

3. *(Optional)* Use `ConfigParamOptions` to enforce behavior like required input.

4. *(Optional)* Add a description for a helpful tooltip in the UI.

### 📝 Example

```csharp
[ConfigParam(
    Description = "The number of retries for the operation.",
    Options = ConfigParamOptions.Required)]
public int RetryCount { get; set; }
```

---

## 🔍 Creating Monitored Properties

**Monitored properties** are read-only values shown in the dashboard. Use them to surface status, counters, or other live info.

To define a monitored property:

1. **Create a public property** with at least a `get` accessor.

2. Decorate it with `[Monitored]` from `DevTools.Common.Attributes`.

3. Call `OnPropertyChanged()` or `OnPropertyChanged(nameof(Property))` whenever the value changes to update the UI.

### 🧪 Example

```csharp
private int _currentProgress;

[Monitored]
public int CurrentProgress
{
    get => _currentProgress;
    private set
    {
        if (_currentProgress != value)
        {
            _currentProgress = value;
            OnPropertyChanged(); // Automatically uses the property name
        }
    }
}

[Monitored]
public int Count { get; set; }

[Task]
public void SetName()
{
    Count += 1;
    OnPropertyChanged(nameof(Count)); // Explicit update
}
```

---

Need to plug in your tool at runtime?  
👉 [Learn about Dynamically Loaded Assemblies](Using-Dynamically-Loaded-Assemblies)
