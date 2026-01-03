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

### [🔍 Text Validation & Analysis](./Features-Overview#text-validation--analysis)
Tools to validate and analyze Persian text content.

---

## Persian Date & Calendar

Convert between Gregorian and Persian calendars with ease. Perfect for displaying dates, scheduling events, and calendar-based applications.

### Key Methods:
- `DateTime.ToPersianDate()` - Convert to Persian date string (format: ۱۴۰۵/۱۰/۱۳)
- `DateTime.ToPersianDateTime()` - Convert to Persian datetime string (format: ۱۴۰۵/۱۰/۱۳ ۱۴:۳۰:۴۵)
- `string.ToGregorianDate()` - Parse Persian date strings back to Gregorian
- `DateTime.GetPersianYear()` - Get Persian year as integer
- `DateTime.GetPersianMonth()` - Get Persian month as integer (1-12)
- `DateTime.GetPersianDay()` - Get Persian day as integer (1-31)

### Example:
```csharp
using MauiPersianToolkit;

var now = DateTime.Now;
var persianDate = now.ToPersianDate(); // "۱۴۰۵/۱۰/۱۳"
var persianDateTime = now.ToPersianDateTime(); // "۱۴۰۵/۱۰/۱۳ ۱۴:۳۰:۴۵"

// Get individual components
int year = now.GetPersianYear();
int month = now.GetPersianMonth();
int day = now.GetPersianDay();

Console.WriteLine($"Today: {persianDate}");
Console.WriteLine($"Full DateTime: {persianDateTime}");
Console.WriteLine($"Year: {year}, Month: {month}, Day: {day}");
```

### Supported Locales:
- Persian (فارسی) - Primary support
- Supported in .NET 8+ MAUI apps
- Compatible with all MAUI platforms (Android, iOS, Windows, macOS)
- Handles Persian leap years correctly

### Use Cases:
- Birthday and appointment displays
- Event scheduling applications
- Invoices and financial documents
- Historical record-keeping
- Calendar applications

---

## Localization & Digits

Format numbers and digits for Persian applications automatically. Includes support for converting between English and Persian digit systems, and currency formatting.

### Key Methods:
- `int.ToPersianDigits()` - Convert digits to Persian (۰-۹)
- `double.ToPersianDigits()` - Convert decimal numbers to Persian
- `string.ToPersianDigits()` - Convert digit strings to Persian
- `string.ToEnglishDigits()` - Convert Persian digits back to English
- `string.ToPersianCurrency()` - Format currency strings for Persian display

### Example:
```csharp
using MauiPersianToolkit;

// Integer conversion
int number = 12345;
var persianNumber = number.ToPersianDigits(); // "۱۲۳۴۵"

// Decimal conversion
double price = 1234.56;
var persianPrice = price.ToPersianDigits(); // "۱۲۳۴.۵۶"

// String with mixed content
string text = "Number is 123";
var updated = text.ToPersianDigits(); // "Number is ۱۲۳"

// Currency formatting
decimal amount = 1250000;
var formatted = amount.ToString("N0").ToPersianDigits(); // "۱٬۲۵۰٬۰۰۰"

// Convert back to English
string persianNum = "۱۲۳";
var englishNum = persianNum.ToEnglishDigits(); // "123"

Console.WriteLine($"Number: {persianNumber}");
Console.WriteLine($"Price: {persianPrice}");
Console.WriteLine($"Text: {updated}");
Console.WriteLine($"Currency: {formatted} ریال");
```

### Performance:
- All methods are optimized for high-frequency operations
- Safe to use in loops and binding converters
- Thread-safe for multi-threaded scenarios
- Minimal memory overhead

### Use Cases:
- Product pricing in e-commerce apps
- Financial applications and accounting
- Invoice and receipt generation
- User input display and validation
- Dashboard and analytics displays

---

## RTL & Text Helpers

Simplify handling of Right-to-Left text and layouts. MAUI's built-in `FlowDirection` property works seamlessly with Persian text.

### Key Methods:
- `string.IsRTL()` - Check if text contains RTL characters
- `string.ToRTLString()` - Prepare string for RTL display
- `string.ReverseForRTL()` - Reverse text for RTL rendering
- `FlowDirection.RTL` - MAUI binding support for RTL layouts
- RTL-aware text measurement and layout helpers

### Example:
```csharp
using MauiPersianToolkit;

// Check if text is RTL
string persianText = "سلام";
bool isRTL = persianText.IsRTL(); // true

string englishText = "Hello";
bool isEnglishRTL = englishText.IsRTL(); // false

// Prepare for RTL display
var rtlString = persianText.ToRTLString(); // Adds RTL markers if needed

// Use in mixed content
string mixed = "Welcome خوش آمدید";
bool hasBothDirections = mixed.IsRTL(); // true (contains RTL chars)
```

### XAML Integration:
```xml
<!-- Simple RTL layout -->
<VerticalStackLayout FlowDirection="RTL">
    <Label Text="نام:" />
    <Entry Placeholder="نام شما را وارد کنید" />
</VerticalStackLayout>

<!-- Mixed RTL and LTR content -->
<HorizontalStackLayout FlowDirection="RTL">
    <Label Text=":" />
    <Label Text="John Doe" FlowDirection="LTR" />
</HorizontalStackLayout>

<!-- Complete RTL page -->
<ContentPage FlowDirection="RTL">
    <!-- Page content here -->
</ContentPage>
```

### Use Cases:
- Right-to-left application layouts
- Persian text in mixed-language apps
- Proper text alignment in RTL mode
- Navigation and menu systems
- Form design and input handling

---

## UI Helpers

Ready-to-use Persian-friendly UI components and helpers for faster development.

### Available Components:
- `PersianLabel` - Label with automatic digit and RTL formatting
- `PersianEntry` - Entry field with Persian input support
- `PersianButton` - Button with RTL text support
- `PersianDatePicker` - Custom date picker with Persian calendar
- Layout helpers for RTL-aware designs

### Example:
```csharp
using MauiPersianToolkit;

// In XAML:
// <PersianLabel Text="خوش آمدید" FontSize="24" />
// <PersianEntry Placeholder="نام را وارد کنید" />
// <PersianButton Text="ارسال" Clicked="OnSubmit" />

// In Code-Behind:
public partial class MyPage : ContentPage
{
    public MyPage()
    {
        InitializeComponent();
        
        var label = new PersianLabel 
        { 
            Text = "خوش آمدید", 
            FontSize = 24 
        };
        
        var entry = new PersianEntry 
        { 
            Placeholder = "نام را وارد کنید" 
        };
    }
}
```

### Styling:
All UI helpers support standard MAUI styling and can be customized:

```xml
<Style TargetType="PersianLabel" x:Key="HeaderStyle">
    <Setter Property="FontSize" Value="24" />
    <Setter Property="TextColor" Value="#2c3e50" />
    <Setter Property="FontFamily" Value="IranSans" />
    <Setter Property="FontAttributes" Value="Bold" />
</Style>

<Style TargetType="PersianEntry" x:Key="FormEntryStyle">
    <Setter Property="FontFamily" Value="IranSans" />
    <Setter Property="FontSize" Value="14" />
    <Setter Property="TextColor" Value="#333" />
    <Setter Property="PlaceholderColor" Value="#999" />
</Style>
```

### Features:
- Automatic RTL text direction
- Built-in Persian digit formatting
- Persian-friendly default styling
- Full MAUI binding support
- Customizable fonts and colors

### Use Cases:
- Persian form inputs
- User interface localization
- Dashboard and display pages
- Data entry applications
- Persian-first app development

---

## Text Validation & Analysis

Tools for validating and analyzing Persian text content in your applications.

### Key Methods:
- Text validation for Persian characters
- RTL/LTR content detection
- Character analysis and statistics
- Persian text processing helpers

### Use Cases:
- Input validation in forms
- Text content analysis
- Language detection
- Character set validation

---

## 📊 Feature Comparison

| Feature | Availability | Ease of Use | Customization | Performance |
|---------|--------------|------------|---------------|------------|
| Persian Date Conversion | ✅ Full | ⭐⭐⭐⭐⭐ | Medium | Optimized |
| Digit Localization | ✅ Full | ⭐⭐⭐⭐⭐ | Low | Optimized |
| RTL Text Helpers | ✅ Full | ⭐⭐⭐⭐ | High | Optimized |
| UI Components | ✅ Full | ⭐⭐⭐⭐ | High | Optimized |
| Text Validation | ✅ Full | ⭐⭐⭐⭐ | Medium | Optimized |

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

5. **Chaining** - Combine multiple operations for powerful results:
   ```csharp
   var formatted = DateTime.Now
       .ToPersianDate()
       .ToPersianDigits();
   ```

---

## 📖 Learn More

- [Getting Started](./Getting-Started) - Installation and basic setup
- [Examples & Use Cases](./Examples-and-Use-Cases) - Practical examples
- [FAQ](./FAQ) - Common questions and answers
- [Installation & Setup](./Installation-and-Setup) - Detailed setup guide
