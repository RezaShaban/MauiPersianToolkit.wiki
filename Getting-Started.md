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
```

Or in Visual Studio **Package Manager Console**:
```powershell
Install-Package MauiPersianToolkit -Version 2.0.7
```

> For detailed setup instructions, see [Installation & Setup](./Installation-and-Setup).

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

## 4️⃣ First Example
```csharp
using MauiPersianToolkit;
var now = DateTime.Now; var persianDate = now.ToPersianDate(); 
Console.WriteLine($"Today in Persian: {persianDate}");
```

> This is all it takes to display Persian dates and numbers in your MAUI app.

## 5️⃣ Next Steps

* [Features Overview](./Features-Overview) → Learn about all toolkit features 
* [Examples & Use Cases](./Examples-and-Use-Cases) → Explore practical examples

* [Installation & Setup](./Installation-and-Setup) → Detailed setup guide 
* [FAQ](./FAQ) → Common questions and answers 
* [Feedback & Community](./Feedback-and-Community) → Share your suggestions and ideas  
