----

# 🏠 MauiPersianToolkit
> **Comprehensive Persian & RTL support library for .NET MAUI**
> Advanced multi-calendar system with 10+ UI controls and dialog services 🚀

----

## ✨ Why MauiPersianToolkit

Building professional Persian and RTL applications with .NET MAUI requires specialized components and services. MauiPersianToolkit provides everything you need:

* **📅 Advanced Multi-Calendar System** - Support for Persian (Jalali), Gregorian, and Islamic (Hijri) calendars with full validation
* **🎨 10+ Professional UI Controls** - DatePicker, TreeView, TabView, SlideButton, Picker, Entry, Editor, Expander, and more
* **💬 Comprehensive Dialog System** - Alert, Confirm, Prompt, and Custom dialogs with rich configuration
* **↔️ Native RTL & RTL Support** - Full right-to-left layout and Persian language integration
* **🔧 Developer Tools** - Value converters, calendar services, extension methods, and custom fonts
* **🧪 Well-Tested Foundation** - 20+ unit tests with full calendar and layout validation

Whether you're building **mobile apps**, **cross-platform solutions**, or **enterprise applications**, this toolkit provides **production-ready components** and **developer-friendly APIs**.

----

## 🚀 Key Capabilities

| Feature                        | Description                                                                      |
| ------------------------------ | -----------------------------------------------------------------------------------|
| 📅 Multi-Calendar Support      | Persian, Gregorian, and Islamic (Hijri) calendars with seamless conversion      |
| 🎨 Rich UI Controls            | 10+ customizable controls including advanced DatePicker and TreeView            |
| 💬 Dialog System               | 4 dialog types (Alert, Confirm, Prompt, Custom) with full configuration        |
| ⚙️ Calendar Services           | Strategy pattern architecture for extensible calendar implementations           |
| 🔄 Bidirectional Conversion    | Convert between calendar systems effortlessly                                    |
| ✅ Full Validation             | Automatic week alignment, day positioning, and holiday detection                |
| 🎯 Selection Modes             | Single, Multiple, and Range selection for DatePicker and Picker controls       |
| 🛠️ Extension Methods           | Convenient methods for date manipulation and calendar conversions              |
| 🔤 Persian Typography          | Built-in support for IranianSans and FontAwesome fonts                         |
| 🧪 Production Quality          | 20+ unit tests covering all calendar and layout scenarios                       |

----

## 🧪 Quick Example

```csharp 
using MauiPersianToolkit;
using MauiPersianToolkit.Services.Calendar;
using MauiPersianToolkit.Enums;

// Multi-Calendar Conversion
var today = DateTime.Now;
var persianDate = today.ToPersianDate();           // "1403/05/25"
var hijriDate = today.ToCalendarDate(CalendarType.Hijri);  // "1446/02/21"

// Calendar Service Usage
var persianService = CalendarServiceFactory.GetService(CalendarType.Persian);
bool isLeap = persianService.IsLeapYear(1403);
string monthName = persianService.GetMonthName(5);

// Dialog Usage
var dialogService = ServiceProvider.GetService<IDialogService>();
await dialogService.Alert("Welcome to MauiPersianToolkit!");

Console.WriteLine($"Today: Persian={persianDate}, Hijri={hijriDate}");
```

> Production-ready code with support for multiple calendar systems, extensive UI controls, and dialog management.

----

## 👤 Who is this for

* **.NET MAUI developers** building Persian-language applications
* **Mobile app teams** requiring multi-calendar support
* **Enterprise projects** needing robust dialog and control systems
* **Cross-platform development** targeting Android, iOS, Windows
* **Localization teams** implementing Persian and RTL interfaces
* **Business applications** with calendar-based features (invoicing, scheduling)

----

## ✅ Production Ready

* **Mature & Tested** - 20+ comprehensive unit tests with full coverage
* **Active Development** - Regular updates and improvements
* **Open Source** - Community-driven development
* **Multi-Platform** - Windows, iOS, Android, and macOS support
* **.NET 8+** - Built on latest .NET technology
* **Strategy Pattern** - Extensible architecture for custom calendar types
* **CI/CD Integration** - Automated testing on every commit
* **Enterprise-Grade** - Used in production applications

----

## 📦 Installation

**Quick Install:**
```bash
dotnet add package MauiPersianToolkit --version 2.0.7
```

Or via NuGet Package Manager:
```powershell
Install-Package MauiPersianToolkit
```

> See [Installation & Setup](./Installation-and-Setup) for detailed instructions.

----

## 📘 Next Steps

* [Getting Started](./Getting-Started) → Quick start guide with examples
* [Features Overview](./Features-Overview) → Complete feature documentation
* [Installation & Setup](./Installation-and-Setup) → Detailed setup and configuration
* [Examples & Use Cases](./Examples-and-Use-Cases) → Real-world practical examples
* [FAQ](./FAQ) → Common questions and solutions
* [Feedback & Community](./Feedback-and-Community) → Get involved and contribute
* [Roadmap](./Roadmap) → Future plans and upcoming features

----

## 🎯 Quick Links

| Resource | Purpose |
| -------- | -------- |
| [GitHub Repository](https://github.com/RezaShaban/MauiPersianToolkit) | Source code and project management |
| [NuGet Package](https://www.nuget.org/packages/MauiPersianToolkit/) | Package downloads and versions |
| [GitHub Issues](https://github.com/RezaShaban/MauiPersianToolkit/issues) | Bug reports and feature requests |
| [GitHub Discussions](https://github.com/RezaShaban/MauiPersianToolkit/discussions) | Community discussions and support |
| [Project Documentation](https://github.com/RezaShaban/MauiPersianToolkit/wiki) | Complete wiki documentation |

----

## 📊 Project Statistics

- **Version:** 2.0.7 (Current)
- **Framework:** .NET MAUI 8.0+
- **UI Controls:** 10+ professional components
- **Dialog Types:** 4 (Alert, Confirm, Prompt, Custom)
- **Calendar Support:** 3 systems (Persian, Gregorian, Hijri)
- **Unit Tests:** 20+ with full coverage
- **Code Quality:** CI/CD with automated testing
- **Platforms:** Windows, iOS, Android, macOS

----

✅ **Tip:** Bookmark this page for quick reference on **features, installation, and community resources**.
