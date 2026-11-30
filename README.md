# Blazor ComboBox - Pass Extra Parameters to ValueChange Handler

A Blazor sample demonstrating how to pass additional parameters to the `ValueChange` event handler of [Blazor ComboBox](https://www.syncfusion.com/blazor-components/blazor-combobox), enabling context-aware event handling with multiple ComboBox instances.

## Overview

This repository demonstrates a common scenario in Blazor applications: passing extra parameters to the `ValueChange` event handler of Blazor ComboBox components. Instead of relying solely on the `ChangeEventArgs`, you can pass additional context data to your event handlers, making it easier to manage state across multiple ComboBox instances or execute different logic based on the source component.

The sample includes two ComboBox instances bound to the same data source, each with its own event handler that receives an identifier parameter to distinguish between them.

## Features

- **Lambda Expression Event Binding** — Demonstrates using lambda expressions to capture and pass additional parameters to event handlers
- **Multi-Instance ComboBox Handling** — Shows how to manage multiple ComboBox components with distinct identifiers
- **Context-Aware Event Logic** — Execute different operations based on which ComboBox instance triggered the event
- **Type-Safe Implementation** — Fully typed generic ComboBox with `TValue` and `TItem` parameters
- **Data Source Binding** — Demonstrates binding ComboBox to strongly-typed data sources with field mapping
- **Interactive Server Rendering** — Built with Blazor Server components for real-time interactivity

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`PassParameterToComboBoxSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `PassParameterToComboBoxSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**: https://blazor.syncfusion.com/documentation/combobox/getting-started-with-server-app

**Online example**: https://blazor.syncfusion.com/demos/combobox/default-functionalities?theme=fluent2