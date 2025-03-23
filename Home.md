# DevTools Wiki

Welcome to the **DevTools** documentation! This tool provides a dynamic WPF-based dashboard interface for loading and executing custom developer tools at runtime. Each tool is built as a class that inherits from `DevTools.Common.DevTool` and plugs seamlessly into the dashboard.

---

## 🚀 Getting Started

To get up and running:

1. Clone the repository.
2. Build the solution using .NET 8 or .NET 9.
3. Launch the **DevToolsDashboard** project.
4. Start creating your custom tools.

👉 Check out the [How to Create a Tool](How-to-Create-a-Tool) guide to start building your own tools.  
👉 Learn how tools are discovered and plugged in using [Dynamically Loaded Assemblies](Using-Dynamically-Loaded-Assemblies).

---

## 📚 Documentation

| Topic                           | Description                                               |
|--------------------------------|-----------------------------------------------------------|
| [How to Create a Tool](How-to-Create-a-Tool#creating-tools)       | Step-by-step guide to implementing your own DevTool.     |
| [Creating Tasks](How-to-Create-a-Tool#creating-tasks)                   | Learn how to add executable methods (Tasks) to your tool.|
| [Using ConfigParams](How-to-Create-a-Tool#creating-configparams)        | Make your tools configurable via the dashboard UI.       |
| [Using Monitored Properties](How-to-Create-a-Tool#creating-monitored-properties) | Display live data from your tools in the UI.             |
| [Dynamically Loaded Assemblies](Using-Dynamically-Loaded-Assemblies) | Understand how the dashboard discovers and loads tools.  |

---

## 🧩 Project Structure

- `DevToolsDashboard`: WPF GUI host for running tools.
- `DevTools.Common`: Shared contracts, attributes, and base classes.
- `DevTools.Tools`: Custom tools go here! Each tool must inherit from `DevTool`.

---

## 📦 Requirements

- .NET 8 or .NET 9 SDK is required  
  [Download .NET 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) | [Download .NET 9](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)
