
# 🚀 Getting Started with MauiPersianToolkit

Follow these steps to quickly integrate MauiPersianToolkit into your .NET MAUI app.



## 1️⃣ Requirements

Before installing, make sure you have:

- .NET 8.0 or .NET 9.0 SDK installed
- MAUI workload installed
- A MAUI project created (Android, iOS, or Windows)
- (Optional) Visual Studio 2022 / VS Code



## 2️⃣ Installation

Install via **NuGet Package Manager**:

```bash
dotnet add package MauiPersianToolkit --version 2.0.7
````

Or in Visual Studio **Package Manager Console**:

```powershell
Install-Package MauiPersianToolkit -Version 2.0.7
```



## 3️⃣ Basic Setup

In your MAUI project, add the namespace:

```csharp
using MauiPersianToolkit;
```

Initialize (if needed):

```csharp
MauiPersianToolkitInitializer.Init();
```

> Some features work out-of-the-box, others require calling helper methods.

---

## 4️⃣ First Example

```csharp
using MauiPersianToolkit;

var now = DateTime.Now;
var persianDate = now.ToPersianDate();
Console.WriteLine($"Today in Persian: {persianDate}");
```

> This is all it takes to display Persian dates and numbers in your MAUI app.


## 5️⃣ Next Steps

* [[Features Overview](https://chatgpt.com/c/Features_Overview)](./Features_Overview) → Learn about all toolkit features
* [[Examples & Use Cases](https://chatgpt.com/c/Examples_and_Use_Cases)](./Examples_and_Use_Cases) → Explore practical examples
* [[Feedback & Community](https://chatgpt.com/c/Feedback_and_Community)](./Feedback_and_Community) → Share your suggestions and ideas


