## Creating Tools

To create a new tool that integrates with the DevToolsDashboard:

1. **Create a new class** in the project `DevTools.Tools`.
   - The class **must** have a constructor accepting a single parameter of type `ILogger`.

2. **Inherit** from the abstract base class `DevTools.Common.DevTool`.

3. **Override** the property `DisplayName` to set the name that will appear in the DevToolsDashboard.

4. *(Optional)* Override the `Description` property to provide additional details visible within DevToolsDashboard.

### Example:
```csharp
public class ExampleTool : DevTool
{
    public ExampleTool(ILogger logger) : base(logger)
    {
    }

    public override string DisplayName => "Example Tool";

    public override string Description => "This tool demonstrates basic usage.";
}
```
---

## Creating Tasks

Tasks define executable actions within your tool. Any logs produced during task execution are automatically displayed within the tool's view in the dashboard.

1. **Create a public method** within your tool class.
   - The method's name will appear as the task name within DevToolsDashboard.

2. Mark the method with the `[Task]` attribute (`DevTools.Common.Attributes`).

3. *(Optional)* Provide a description parameter in the `[Task]` attribute to show a tooltip when hovering over the task button in the dashboard.

### Example:
```csharp
[Task("This task executes a sample process.")]
public void ExecuteSampleProcess()
{
    Logger.LogInformation("Running Sample Process...");
    // Task logic here
}
```

---

## Creating ConfigParams

`ConfigParam` attributes allow your tool to accept user-provided input via the DevToolsDashboard UI.

1. **Define a public property** with both `get` and `set` modifiers.

2. Decorate the property with the `[ConfigParam]` attribute.

3. *(Optional)* Specify configuration options by providing a `ConfigParamOptions` instance to control input behavior.

4. *(Optional)* Provide a description to display a helpful tooltip when hovering over the parameter in the dashboard UI.

### Example:
```csharp
[ConfigParam(Description = "The number of retries for the operation.", Options = ConfigParamOptions.Required)]
public int RetryCount { get; set; }
```
---

## Creating Monitored Properties

Monitored properties display read-only values within the UI. Users cannot directly modify these values.

1. **Create a public property** with at least a `get` accessor.

2. Add the `[Monitored]` attribute (`DevTools.Common.Attributes`) to the property.

3. **Always** invoke `OnPropertyChanged(nameof(YourProperty))` when the property's value changes to ensure the UI updates accordingly.
    - You can invoke `OnPropertyChanged()` if you call it within the property's `set` modifier

### Example:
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
            OnPropertyChanged();
        }
    }
}

[Monitored]
public int Count { get; set; }

[Task]
public void SetName()
{
    Count += 1;
    OnPropertyChanged(nameof(Count));
}
```