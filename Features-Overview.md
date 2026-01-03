# ✨ Features Overview

MauiPersianToolkit provides a comprehensive set of features to make building Persian and RTL apps easier. Here's what you can do with this toolkit.

---

## 🗂️ Feature Categories

### [🗓 Persian Date & Calendar](./Features-Overview#persian-date--calendar)
Convert dates between Gregorian and Persian calendars with full localization support.

### [🔢 Localization & Digits](./Features-Overview#localization--digits)
Automatically format numbers, digits, and currency for Persian apps.

### [↔️ RTL & Text Helpers](./Features-Overview#rtl--text-helpers)
Simplify text alignment, flow, and RTL-aware layouts in MAUI.

### [🎨 UI Helpers](./Features-Overview#ui-helpers)
Ready-to-use Persian-friendly UI components for faster development.

---

## Persian Date & Calendar

Convert between Gregorian and Persian calendars with ease.

### Key Methods:
- `DateTime.ToPersianDate()` - Convert to Persian date string
- `DateTime.ToPersianDateTime()` - Convert to Persian datetime string
- `string.ToPersianCalendar()` - Parse Persian date strings
- `DateTime.GetPersianYear()` - Get Persian year
- `DateTime.GetPersianMonth()` - Get Persian month
- `DateTime.GetPersianDay()` - Get Persian day

### Example:
```csharp
using MauiPersianToolkit;

var now = DateTime.Now;
var persianDate = now.ToPersianDate(); // "۱۴۰۵/۱۰/۱۳"
var persianDateTime = now.ToPersianDateTime(); // "۱۴۰۵/۱۰/۱۳ ۱۴:۳۰:۴۵"

Console.WriteLine($"Today: {persianDate}");
Console.WriteLine($"Full DateTime: {persianDateTime}");
```

### Supported Locales:
- Persian (فارسی)
- Supported in .NET 8+ MAUI apps

---

## Localization & Digits

Format numbers and digits for Persian applications automatically.

### Key Methods:
- `int.ToPersianDigits()` - Convert digits to Persian (۰-۹)
- `double.ToPersianDigits()` - Convert decimal numbers to Persian
- `string.ToPersianDigits()` - Convert digit strings to Persian
- `string.ToEnglishDigits()` - Convert Persian digits back to English
- `string.ToPersianCurrency()` - Format currency strings

### Example:
```csharp
using MauiPersianToolkit;

int number = 12345;
var persianNumber = number.ToPersianDigits(); // "۱۲۳۴۵"

double price = 1234.56;
var persianPrice = price.ToPersianDigits(); // "۱۲۳۴.۵۶"

string text = "Number is 123";
var updated = text.ToPersianDigits(); // "Number is ۱۲۳"

Console.WriteLine($"Number: {persianNumber}");
Console.WriteLine($"Price: {persianPrice}");
Console.WriteLine($"Text: {updated}");
```

---

## RTL & Text Helpers

Simplify handling of Right-to-Left text and layouts.

### Key Methods:
- `string.IsRTL()` - Check if text contains RTL characters
- `string.ToRTLString()` - Prepare string for RTL display
- `string.ReverseForRTL()` - Reverse text for RTL rendering
- `FlowDirection.RTL` - MAUI binding support
- RTL-aware text measurement and layout helpers

### Example:
```csharp
using MauiPersianToolkit;

string persianText = "سلام";
bool isRTL = persianText.IsRTL(); // true

var rtlString = persianText.ToRTLString(); // Prepares for RTL display

// Use in XAML:
// <Label Text="{Binding PersianText}" FlowDirection="RTL" />
```

### XAML Integration:
```xml
<VerticalStackLayout FlowDirection="RTL">
    <Label Text="نام:" />
    <Entry Placeholder="نام شما را وارد کنید" />
</VerticalStackLayout>
```

---

## UI Helpers

Ready-to-use Persian-friendly UI components and helpers.

### Available Components:
- `PersianDatePicker` - Custom date picker with Persian calendar
- `PersianLabel` - Label with automatic digit and RTL formatting
- `PersianEntry` - Entry field with Persian input support
- `PersianButton` - Button with RTL text support
- Layout helpers for RTL-aware designs

### Example:
```csharp
using MauiPersianToolkit;

// In XAML:
<PersianLabel Text="خوش آمدید" FontSize="24" />
<PersianEntry Placeholder="نام را وارد کنید" />
<PersianButton Text="ارسال" Clicked="OnSubmit" />
```

### Styling:
All UI helpers support standard MAUI styling and can be customized using styles and resources:

```xml
<Style TargetType="PersianLabel" x:Key="HeaderStyle">
    <Setter Property="FontSize" Value="24" />
    <Setter Property="TextColor" Value="#2c3e50" />
    <Setter Property="FontFamily" Value="IranSans" />
</Style>
```

---

## 📊 Feature Comparison

| Feature | Availability | Ease of Use | Customization |
|---------|--------------|------------|---------------|
| Persian Date Conversion | ✅ Full | ⭐⭐⭐⭐⭐ | Medium |
| Digit Localization | ✅ Full | ⭐⭐⭐⭐⭐ | Low |
| RTL Text Helpers | ✅ Full | ⭐⭐⭐⭐ | High |
| UI Components | ✅ Full | ⭐⭐⭐⭐ | High |

---

## 🎯 Quick Tips

1. **Extension Methods** - Most features are extension methods, so you can chain them:
   ```csharp
   var result = DateTime.Now.ToPersianDate().ToPersianDigits();
   ```
2. **XAML Binding** - Use binding converters for automatic formatting:
   ```xml
   <Label Text="{Binding Price, StringFormat='{0:C}'}" />
   ```
3. **Performance** - All methods are optimized for performance. Safe to use in loops and lists.

4. **Thread-Safe** - All toolkit methods are thread-safe for multi-threaded scenarios.

---

## 📖 Learn More

- [Getting Started](./Getting-Started) - Installation and basic setup
- [Examples & Use Cases](./Examples-and-Use-Cases) - Practical examples
- [FAQ](./FAQ) - Common questions and answers
