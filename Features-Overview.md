# ✨ Features Overview

MauiPersianToolkit v2.0.7 provides comprehensive features for building professional Persian applications. Here's the complete feature set.

---

## 🗂️ Feature Categories

### [📅 Advanced Multi-Calendar System](./Features-Overview#advanced-multi-calendar-system)
Support for Persian (Jalali), Gregorian, and Islamic (Hijri) calendars with full bidirectional conversion.

### [🎨 UI Controls Library](./Features-Overview#ui-controls-library)
10+ production-ready Persian-friendly UI components for creating modern interfaces.

### [💬 Dialog System](./Features-Overview#dialog-system)
Comprehensive dialog management with Alert, Confirm, Prompt, and Custom dialog types.

### [🔧 Developer Tools](./Features-Overview#developer-tools)
Calendar services, converters, extension methods, and font support for rapid development.

### [↔️ RTL & Localization](./Features-Overview#rtl--localization)
Complete right-to-left support with Persian language and custom font integration.

---

## Advanced Multi-Calendar System

The heart of MauiPersianToolkit is its flexible, extensible calendar system supporting multiple calendar types with seamless conversion.

### Supported Calendars:
- **Persian (Jalali)** - Primary calendar for Persian applications (1403/05/25)
- **Gregorian** - Standard international calendar (2024/08/16)
- **Islamic (Hijri)** - Lunar calendar widely used in Islamic countries (1446/02/21)

### Calendar Service Architecture:
- **Strategy Pattern** - Extensible architecture for adding custom calendars
- **Calendar Service Factory** - `CalendarServiceFactory.GetService(CalendarType)`
- **Calendar Validation** - Automatic week alignment, day positioning, and holiday detection
- **Leap Year Support** - Correct handling of leap years for each calendar system
- **Holiday Detection** - Built-in holiday and weekend detection

### Key Methods:

#### Via Calendar Services:
```csharp
using MauiPersianToolkit.Services.Calendar;
using MauiPersianToolkit.Enums;

// Get calendar service
var persianService = CalendarServiceFactory.GetService(CalendarType.Persian);
var hijriService = CalendarServiceFactory.GetService(CalendarType.Hijri);

// Date conversion
string persianDate = persianService.ToCalendarDate(DateTime.Now);      // "1403/05/25"
DateTime gregorian = persianService.ToGregorianDate("1403/05/25");

// Calendar information
int year = persianService.GetYear(DateTime.Now);
int month = persianService.GetMonth(DateTime.Now);
string monthName = persianService.GetMonthName(month);  // "خرداد"
bool isLeap = persianService.IsLeapYear(1403);
DayOfWeek lastDay = persianService.GetLastDayOfWeek();  // Friday for Persian
bool isHoliday = persianService.IsHoliday(DateTime.Now);
```

#### Via Extension Methods (Backward Compatible):
```csharp
using MauiPersianToolkit;
using MauiPersianToolkit.Enums;

DateTime today = DateTime.Now;

// Default to Persian
string persianDate = today.ToPersianDate();           // "1403/05/25"
string persianDateTime = today.ToPersianDateTime();   // "1403/05/25 14:30:45"

// Convert to other calendars
string gregorianDate = today.ToCalendarDate(CalendarType.Gregorian);
string hijriDate = today.ToCalendarDate(CalendarType.Hijri);

// Parse dates
var parsed = "1403/05/25".ToDateTime();
var gregorianParsed = "2024/08/16".ToDateTime(CalendarType.Gregorian);

// Get components
int persianYear = today.GetPersianYear();
int persianMonth = today.GetPersianMonth();
int persianDay = today.GetPersianDay();
```

### Use Cases:
- Birthday and appointment displays across calendar systems
- Financial and business applications with Persian dates
- International calendar conversions for multi-region apps
- Islamic calendar-based scheduling and events
- Hybrid calendar applications supporting user preferences

---

## UI Controls Library

10+ professional, customizable UI components designed specifically for Persian applications.

### Available Controls:

#### Persian DatePicker
Advanced date selection control with multiple modes:
- **Selection Modes**: Single, Multiple, or Range selection
- **Calendar Types**: Support for Persian, Gregorian, and Hijri calendars
- **Customization**: Colors, fonts, placeholder text, display format
- **Validation**: Automatic date validation and boundary checking
- **Holiday Support**: Holiday highlighting and selection control

```xml
<!-- Single Selection -->
<persian:DatePicker 
    PlaceHolder="Select Date" 
    SelectedPersianDate="{Binding SelectedDate}"
    CalendarType="Persian"
    DisplayFormat="yyyy/MM/dd"
    SelectDayColor="Blue" />

<!-- Multiple Selection -->
<persian:DatePicker 
    SelectionMode="Multiple"
    SelectedDates="{Binding SelectedDates}"
    CalendarType="Persian" />

<!-- Range Selection -->
<persian:DatePicker 
    SelectionMode="Range"
    StartDate="{Binding StartDate}"
    EndDate="{Binding EndDate}"
    CanSelectHolidays="False" />
```

#### TreeView
Hierarchical data display with advanced selection:
- **Selection Modes**: None, Single, or Multiple selection
- **Hierarchy Support**: Parent-child relationships with expand/collapse
- **Customizable Appearance**: Icons, colors, and text styling
- **Performance Optimized**: Handles large datasets efficiently

```xml
<persian:TreeView ItemsSource="{Binding TreeItems}" 
                  SelectionMode="Multiple"
                  SelectedItems="{Binding SelectedItems}" />
```

#### TabView
Customizable tab control for organizing content:
- **Multiple Tabs**: Dynamic tab management
- **Custom Content**: Any content type per tab
- **Styling**: Background colors, text colors, fonts
- **RTL Support**: Proper right-to-left tab ordering

```xml
<persian:TabView>
    <persian:TabItem Title="Tab 1">
        <Label Text="Content 1" />
    </persian:TabItem>
    <persian:TabItem Title="Tab 2">
        <Label Text="Content 2" />
    </persian:TabItem>
</persian:TabView>
```

#### Other Controls:
- **SlideButton** - Confirmation action with slide gesture
- **Picker** - Single/Multiple selection dropdown
- **EntryView** - Enhanced entry with Persian support
- **Editor** - Multi-line text editor with RTL support
- **Expander** - Expandable/collapsible container
- **CheckBox** - Custom styled checkbox
- **Button** - Persian-optimized button
- **CircleImage** - Circular image display

### Control Features:
- All controls support **data binding** and MVVM patterns
- Full **RTL support** for Persian language
- **Customizable styling** through properties and styles
- **Validation support** for form controls
- **Performance optimized** for smooth scrolling and interactions

---

## Dialog System

Comprehensive dialog management for user interaction and notifications.

### Dialog Types:

#### Alert Dialog
Simple message notification:

```csharp
var dialogService = ServiceProvider.GetService<IDialogService>();
await dialogService.Alert("This is an alert message");
```

#### Confirm Dialog
User confirmation with Yes/No options:

```csharp
var config = new ConfirmConfig
{
    Title = "Confirm Action",
    Message = "Are you sure?",
    AcceptText = "Yes",
    CancelText = "No",
    OnAction = (result) =>
    {
        if (result)
            Debug.WriteLine("User confirmed");
        else
            Debug.WriteLine("User cancelled");
    }
};

await _dialogService.Confirm(config);
```

#### Prompt Dialog
Capture user text input:

```csharp
var config = new PromptConfig
{
    Title = "Enter Name",
    Message = "Please enter your name:",
    Placeholder = "Name",
    AcceptText = "OK",
    CancelText = "Cancel",
    OnAction = (result) =>
    {
        if (result.IsOk)
            Debug.WriteLine($"User entered: {result.Input}");
    }
};

await _dialogService.Prompt(config);
```

#### Custom Dialog
Fully customizable dialog with any content:

```csharp
var customContent = new StackLayout
{
    Children =
    {
        new Label { Text = "Custom Form" },
        new persian:EntryView { Placeholder = "Name" },
        new persian:DatePicker { Placeholder = "Birth Date" },
        new Button { Text = "Submit" }
    }
};

var config = new CustomDialogConfig
{
    Title = "Registration",
    Content = customContent,
    AcceptText = "Register",
    CancelText = "Cancel"
};

await _dialogService.CustomDialog(config);
```

### Dialog Features:
- **Configuration-based** - Define dialogs via config objects
- **Async/Await** - Full async support for modern C# code
- **Callbacks** - Handle user actions with callback functions
- **Styling** - Customize appearance through properties
- **Modal** - Blocks interaction with background

---

## Developer Tools

Essential tools for rapid development and integration.

### Converters:
- **PersianDateConverter** - Convert DateTime to Persian date strings in XAML
- **PersianDateTimeConverter** - Full datetime conversion with time components
- **CalendarConverter** - Convert between calendar types
- **Custom Converters** - Framework for creating custom converters

### Extension Methods:
```csharp
// Date manipulation
DateTime tomorrow = DateTime.Now.AddPersianDays(1);
DateTime nextMonth = DateTime.Now.AddPersianMonths(1);
DateTime nextYear = DateTime.Now.AddPersianYears(1);

// Calendar operations
bool same = date1.IsSamePersianDate(date2);
int diff = date1.DaysBetween(date2);
string formatted = date1.ToPersianDateString("yyyy/MM/dd");
```

### Calendar Services:
- **Factory Pattern** - Get services via `CalendarServiceFactory`
- **Strategy Pattern** - Extensible architecture for custom calendars
- **Service Interface** - `ICalendarService` for implementation

### Font Support:
- **IranianSans Font** - Professional Persian typography
- **FontAwesome** - Icon font support
- **Custom Fonts** - Easy integration of custom font files

### Configuration:
```csharp
// In MauiProgram.cs
public static MauiApp CreateMauiApp()
{
    var builder = MauiApp.CreateBuilder();
    builder
        .UseMauiApp<App>()
        .ConfigureFonts(fonts =>
        {
            fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
            fonts.AddFont("IranianSans.ttf", "IranianSans");
            fonts.AddFont("FontAwesome.ttf", "FontAwesome");
        })
        .UseMauiCommunityToolkit()
        .UsePersianUIControls();  // Initialize Persian controls
    
    return builder.Build();
}
```

---

## RTL & Localization

Complete right-to-left support and Persian language integration.

### Features:
- **Native RTL Support** - Built into all controls
- **Automatic Text Direction** - Detects and applies RTL automatically
- **Persian Typography** - Proper character rendering and ligatures
- **Mixed Content** - Handle mixed Persian/English text seamlessly
- **Custom Fonts** - Support for Persian-specific fonts

### XAML Integration:
```xml
<!-- RTL Page -->
<ContentPage FlowDirection="RTL">
    <!-- All content flows right-to-left -->
</ContentPage>

<!-- Mixed Content -->
<HorizontalStackLayout FlowDirection="RTL">
    <Label Text="Name:" />
    <Label Text="John Doe" FlowDirection="LTR" />
</HorizontalStackLayout>
```

### Extension Methods:
```csharp
string text = "سلام";
bool isRTL = text.IsRTL();
string rtlMarked = text.ToRTLString();
```

---

## 📊 Feature Comparison

| Feature | Availability | Maturity | Platform Support |
|---------|--------------|----------|------------------|
| Persian Calendar | ✅ Full | ✅ Production | All |
| Gregorian Calendar | ✅ Full | ✅ Production | All |
| Hijri Calendar | ✅ Full | ✅ Production | All |
| DatePicker Control | ✅ Full | ✅ Production | All |
| TreeView Control | ✅ Full | ✅ Production | All |
| TabView Control | ✅ Full | ✅ Production | All |
| Dialog System | ✅ Full | ✅ Production | All |
| RTL Support | ✅ Full | ✅ Production | All |
| 10+ UI Controls | ✅ Full | ✅ Production | All |
| Calendar Services | ✅ Full | ✅ Production | All |

---

## 🎯 Quick Tips

1. **Calendar Service Factory** - Use factory pattern for extensibility:
   ```csharp
   var service = CalendarServiceFactory.GetService(CalendarType.Persian);
   ```

2. **Dialog Service Dependency** - Inject dialog service in constructors:
   ```csharp
   public MyPage(IDialogService dialogService) { }
   ```

3. **Extension Methods** - Convenient shorthand for common operations:
   ```csharp
   string persianDate = DateTime.Now.ToPersianDate();
   ```

4. **Control Customization** - All properties are bindable:
   ```xml
   <persian:DatePicker SelectDayColor="{Binding DayColor}" />
   ```

5. **Selection Modes** - DatePicker supports Single, Multiple, and Range:
   ```xml
   <persian:DatePicker SelectionMode="Range" />
   ```

---

## 📖 Learn More

- [Getting Started](./Getting-Started) - Quick start guide
- [Examples & Use Cases](./Examples-and-Use-Cases) - Real-world examples
- [FAQ](./FAQ) - Common questions
- [Installation & Setup](./Installation-and-Setup) - Detailed setup
- [GitHub Repository](https://github.com/RezaShaban/MauiPersianToolkit) - Source code
