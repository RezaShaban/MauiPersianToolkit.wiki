# ❓ FAQ

Frequently asked questions about MauiPersianToolkit.

---

## General Questions

### Q: What is MauiPersianToolkit?
A: MauiPersianToolkit is a comprehensive .NET MAUI library that provides Persian language support, Persian calendar conversion, RTL (Right-to-Left) text handling, and Persian-friendly UI components for building production-ready Persian applications.

### Q: Which .NET versions are supported?
A: MauiPersianToolkit supports:
- .NET 8.0
- .NET 9.0

Both versions must have MAUI workload installed.

### Q: Can I use it with older versions of .NET?
A: No, MauiPersianToolkit requires .NET 8.0 or later due to MAUI framework requirements.

### Q: Is the toolkit open-source?
A: Yes, MauiPersianToolkit is open-source. You can contribute or report issues on GitHub.

### Q: How much does it cost?
A: MauiPersianToolkit is completely free and open-source.

---

## Installation & Setup

### Q: How do I install MauiPersianToolkit?
A: You can install it via NuGet:
```bash
dotnet add package MauiPersianToolkit --version 2.0.7
```

Or via Visual Studio Package Manager Console:
```powershell
Install-Package MauiPersianToolkit -Version 2.0.7
```

See [Installation & Setup](./Installation-and-Setup) for detailed instructions.

### Q: Do I need to initialize the toolkit?
A: Most features work out-of-the-box without initialization. However, you can explicitly initialize it in `MauiProgram.cs`:
```csharp
MauiPersianToolkitInitializer.Init();
```

### Q: Which platforms are supported?
A: MauiPersianToolkit works on all MAUI-supported platforms:
- Android
- iOS
- macOS
- Windows

### Q: Do I need special permissions for Persian text?
A: No, there are no special permissions needed. Just ensure your project includes Persian fonts for optimal typography.

---

## Features & Functionality

### Persian Date Conversion

#### Q: How do I convert a Gregorian date to Persian?
A: Use the `ToPersianDate()` extension method:
```csharp
var persianDate = DateTime.Now.ToPersianDate();
// Output: ۱۴۰۵/۱۰/۱۳
```

#### Q: Can I get individual Persian date components?
A: Yes, use these methods:
```csharp
var now = DateTime.Now;
int year = now.GetPersianYear();
int month = now.GetPersianMonth();
int day = now.GetPersianDay();
```

#### Q: How do I convert from Persian date back to Gregorian?
A: Use the `ToGregorianDate()` method:
```csharp
string persianDate = "1405/10/13";
var gregorianDate = persianDate.ToGregorianDate();
```

#### Q: Does it handle leap years correctly?
A: Yes, the toolkit correctly handles Persian leap years (30-day months in Farvardin).

### Digit & Number Formatting

#### Q: How do I convert English digits to Persian?
A: Use the `ToPersianDigits()` method:
```csharp
var number = 12345;
var persianNumber = number.ToPersianDigits();
// Output: ۱۲۳۴۵
```

#### Q: Can I convert strings containing numbers?
A: Yes:
```csharp
string text = "My number is 123";
var updated = text.ToPersianDigits();
// Output: My number is ۱۲۳
```

#### Q: How do I convert Persian digits back to English?
A: Use the `ToEnglishDigits()` method:
```csharp
string persianNumber = "۱۲۳۴۵";
var englishNumber = persianNumber.ToEnglishDigits();
// Output: 12345
```

#### Q: Can I format currency amounts?
A: Yes:
```csharp
decimal price = 1250000;
var persianPrice = price.ToString("N0").ToPersianDigits();
// Output: ۱٬۲۵۰٬۰۰۰
```

### RTL & Text Handling

#### Q: How do I enable RTL in XAML?
A: Set `FlowDirection="RTL"` on the parent layout:
```xml
<VerticalStackLayout FlowDirection="RTL">
    <Label Text="سلام جهان" />
</VerticalStackLayout>
```

#### Q: Can I mix RTL and LTR content?
A: Yes, set different `FlowDirection` on individual controls:
```xml
<HorizontalStackLayout FlowDirection="RTL">
    <Label Text="نام:" />
    <Label Text="John" FlowDirection="LTR" />
</HorizontalStackLayout>
```

#### Q: How do I check if text is RTL?
A: Use the `IsRTL()` method:
```csharp
string text = "سلام";
bool isRtl = text.IsRTL(); // true
```

#### Q: Does the toolkit handle bi-directional text?
A: Yes, it can detect and properly format mixed RTL/LTR text.

### UI Components

#### Q: Are there pre-built Persian UI components?
A: Yes, the toolkit includes:
- PersianLabel
- PersianEntry
- PersianButton
- PersianDatePicker

#### Q: Can I style Persian components?
A: Yes, they support all standard MAUI styling and can be customized with styles and resources.

#### Q: Do Persian components support binding?
A: Yes, all Persian components support MAUI binding and can be used with MVVM patterns.

---

## Performance & Optimization

### Q: Is the toolkit performance optimized?
A: Yes, all methods are optimized for performance and safe to use in loops and high-frequency operations.

### Q: Will using the toolkit slow down my app?
A: No, the toolkit uses efficient algorithms and has minimal overhead.

### Q: Can I safely use it in binding converters?
A: Yes, absolutely. The methods are designed for repeated calls.

### Q: Is it thread-safe?
A: Yes, all toolkit methods are thread-safe.

---

## Localization & Languages

### Q: Does it support other Persian dialects?
A: The toolkit uses standard Persian (Farsi) as used in Iran.

### Q: Can I add support for other languages?
A: Currently, the toolkit focuses on Persian. For other languages, consider using MAUI's built-in localization features.

### Q: How do I handle both Persian and English in the same app?
A: Use the toolkit for Persian features and MAUI's localization for multi-language support:
```csharp
var locale = CultureInfo.CurrentCulture;
if (locale.Name.StartsWith("fa"))
{
    // Use Persian formatting
    var persianDate = DateTime.Now.ToPersianDate();
}
```

---

## Troubleshooting

### Q: Persian dates are showing in English. Why?
A: Check that `ToPersianDate()` is being called. The method converts the entire date to Persian format, including Persian digits.

### Q: RTL text is not working on my page. What should I do?
A: 1. Verify `FlowDirection="RTL"` is set
2. Check that your platform supports RTL (all MAUI platforms do)
3. Test with simple Persian text first
4. Check platform-specific requirements

### Q: My Persian characters are displaying as boxes. How do I fix this?
A: 1. Add a Persian font to your project (IranSans, Tahoma, etc.)
2. Set the font in your XAML or code-behind
3. Rebuild your project

### Q: The package is not installing. What should I do?
A: 1. Check your internet connection
2. Clear NuGet cache: `dotnet nuget locals all --clear`
3. Verify .NET 8+ is installed: `dotnet --version`
4. Try restoring: `dotnet restore`

### Q: Extension methods are not available in my file. How do I fix this?
A: Add the using statement:
```csharp
using MauiPersianToolkit;
```

Or add it globally in `GlobalUsings.cs`:
```csharp
global using MauiPersianToolkit;
```

### Q: I'm getting a compilation error. What should I do?
A: 1. Rebuild the project: `dotnet build --force`
2. Clean and rebuild: `dotnet clean && dotnet build`
3. Check the error message for specific issues
4. Verify the package version matches your .NET version

---

## Compatibility & Versions

### Q: Is version 2.0.7 stable?
A: Yes, version 2.0.7 is the current stable release and is production-ready.

### Q: How often are updates released?
A: The toolkit is actively maintained with regular updates and bug fixes.

### Q: Can I use older versions?
A: Yes, but we recommend using the latest stable version (2.0.7) for best compatibility and features.

### Q: Will my code break in future versions?
A: The toolkit follows semantic versioning. Major versions (X.0.0) may have breaking changes, but minor and patch versions will maintain backward compatibility.

---

## Contributing & Support

### Q: How can I report a bug?
A: Visit the GitHub repository and create an issue with:
- Description of the bug
- Steps to reproduce
- Expected vs. actual behavior
- Your .NET and MAUI versions

### Q: How can I request a feature?
A: Create a feature request on GitHub with:
- Clear description of the feature
- Use cases
- Why it would be useful

### Q: Can I contribute code?
A: Yes! The project is open-source. Check the GitHub repository for contribution guidelines.

### Q: Where can I get help?
A: 1. Check this FAQ
2. Read the [Features Overview](./Features-Overview)
3. Explore [Examples & Use Cases](./Examples-and-Use-Cases)
4. Visit the [Feedback & Community](./Feedback-and-Community) page

---

## Still Have Questions?

If you don't find your answer here:
- Visit the [Feedback & Community](./Feedback-and-Community) page
- Check the GitHub repository discussions
- Create an issue on GitHub
