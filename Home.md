----

# 🏠 MauiPersianToolkit
> **Powerful Persian & RTL support toolkit for .NET MAUI apps**
> Build production-ready Persian applications faster and easier 🚀

----

## ✨ Why MauiPersianToolkit

Creating Persian and RTL applications in .NET MAUI can be challenging. MauiPersianToolkit simplifies common development tasks:

* **🗓 Persian Calendar & Date** conversions - Convert between Gregorian and Persian calendars effortlessly
* **🔢 Persian numbers & digits** localization - Automatic formatting for Persian digit display
* **↔️ RTL (Right-to-Left) text** helpers - Simplified text alignment and layout management
* **🎨 UI helpers** tailored for Persian layouts - Ready-to-use Persian-friendly components
* **🔍 Text validation & analysis** - Tools for Persian text processing

Whether you're building **personal apps**, **business solutions**, or **enterprise projects**, this toolkit gives you **ready-to-use components** and **developer-friendly APIs**.

----

## 🚀 Key Capabilities

| Feature                           | Description                                                               |
| --------------------------------- | --------------------------------------------------------------------------|
| 🗓 Persian Date / Calendar        | Convert and display dates in Persian calendar with full localization      |
| 🔢 Number / Digit Localization    | Automatically format numbers, digits, and currency for Persian apps       |
| ↔️ RTL & Text Helpers             | Simplify text alignment, flow, and RTL-aware layouts in MAUI            |
| 🎨 UI Helpers                     | Ready-to-use Persian-friendly UI components for faster development       |
| 🔍 Text Validation & Analysis     | Tools for validating and analyzing Persian text content                  |
| ⚡ Performance Optimized          | All methods optimized for high-frequency operations and loops            |
| 🔒 Thread-Safe                    | Safe for multi-threaded scenarios and concurrent operations              |
| 🎯 Easy Integration               | Extension methods that work seamlessly with your existing MAUI code      |

> Each feature is designed to **save time**, **reduce errors**, and **avoid common pitfalls** when building Persian applications.

----

## 🧪 Quick Example

```csharp 
using MauiPersianToolkit;

// Persian Date Conversion
var now = DateTime.Now; 
var persianDate = now.ToPersianDate(); 
// Output: ۱۴۰۵/۱۰/۱۳ 

// Number Localization
var persianNumber = 12345.ToPersianDigits(); 
// Output: ۱۲۳۴۵

// Text Validation
string text = "سلام";
bool isRTL = text.IsRTL(); // true

// Output
Console.WriteLine($"Today: {persianDate}, Number: {persianNumber}"); 
```

> Simple, readable, and ready to integrate into your MAUI app in minutes.

----

## 👤 Who is this for

* .NET MAUI developers building **Persian applications**
* Apps that require **RTL (Right-to-Left) layouts**
* Developers looking for **production-ready localization** components
* Teams needing **time-saving development tools**
* Projects requiring **robust text processing** in Persian

----

## ✅ Production Ready

* **Used in real-world projects** by MAUI developers worldwide
* **Actively maintained** with regular updates and improvements
* **Open-source community** welcoming contributions
* Compatible with **.NET 8+**, **.NET 9**, and future releases
* Tested across **Android, iOS, Windows, and macOS**
* **Performance optimized** for all scenarios
* **Thread-safe** for enterprise applications

----

## 📦 Installation

**Quick Install:**
```bash
dotnet add package MauiPersianToolkit --version 2.0.7
```

> See [Installation & Setup](./Installation-and-Setup) for detailed instructions.

----

## 📘 Next Steps

* [Getting Started](./Getting-Started) → Learn how to install and setup quickly
* [Features Overview](./Features-Overview) → Explore all toolkit features in detail
* [Installation & Setup](./Installation-and-Setup) → Detailed setup and configuration guide
* [Examples & Use Cases](./Examples-and-Use-Cases) → See practical, real-world usage examples
* [FAQ](./FAQ) → Find answers to common questions and troubleshooting
* [Feedback & Community](./Feedback-and-Community) → Share your suggestions and get help
* [Roadmap](./Roadmap) → See what's coming in future versions

----

## 🎯 Quick Links

| Resource | Purpose |
| -------- | -------- |
| [GitHub Repository](https://github.com/RezaShaban/MauiPersianToolkit) | Source code and issue tracking |
| [NuGet Package](https://www.nuget.org/packages/MauiPersianToolkit/) | Package download and version history |
| [GitHub Issues](https://github.com/RezaShaban/MauiPersianToolkit/issues) | Bug reports and issue tracking |
| [GitHub Discussions](https://github.com/RezaShaban/MauiPersianToolkit/discussions) | Feature requests and community discussions |

----

✅ **Tip:** Bookmark this page for quick reference on **API, examples, and feature highlights**.
