# 🔗 Using Dynamically Loaded Assemblies

The **DevToolsDashboard** application supports loading assemblies dynamically at runtime. This allows you to build and drop in new tools **without recompiling** the dashboard, making development fast, modular, and extensible.

---

## 🛠️ How to Use Dynamically Loaded Assemblies

### 1. Create a Tool Assembly

- Create a new **Class Library** project targeting `.NET 8` or later.
- Add a reference to `DevTools.Common` (locally or via shared project).
- Create a class in this library that inherits from `DevTool`.

Example:

```csharp
public class HelloWorldTool : DevTool
{
    public HelloWorldTool(ILogger logger) : base(logger) { }

    public override string DisplayName => "Hello World Tool";

    [Task("Says hello in the logs")]
    public void SayHello()
    {
        Logger.LogInformation("Hello from a dynamically loaded tool!");
    }
}
```

### 2. Build the Assembly

- Build the project to generate a `.dll` file.
- Ensure all required dependency `.dll` files are in the same directory.

### 3. Launch DevToolsDashboard

- Start the dashboard.
- Click `Load Assembly` and select the `.dll` file you generated in the previous step
- Your new tools will appear in the UI with the `DisplayName` you provided.

### 4. Unload Assemblies

- Click `Unload Assemblies` and select the assemblies you wish to unload
    - `DevTools.Tools` cannot be unloaded as its the default/built-in tools assembly
- Press `Unload`
- The tools which were part of the removed assemblies will be removed

---

## 🧠 Notes & Tips

- Tools are discovered via reflection — any class that inherits from `DevTool` and has an `ILogger` constructor is eligible.
- Avoid duplicate class or assembly names to prevent loading conflicts.

---

## ✅ Summary

- Build tools as `.dll` assemblies with all dependency DLLs in the same directory
- Inherit from `DevTool` in classes and implement your logic
- Launch the dashboard and start using your tools — no rebuild required!

---

Need help getting started?  
👉 [How to Create a Tool](How-to-Create-a-Tool)
