# 🚀 Getting Started with MauiPersianToolkit v2.0.7

Complete guide to installing and using MauiPersianToolkit in your .NET MAUI application.

## 1️⃣ Prerequisites

Ensure you have:

- **.NET 8.0 or .NET 9.0** SDK installed
- **MAUI workload** installed
- A **MAUI project** created (Android, iOS, Windows, macOS)
- **Visual Studio 2022** (v17.4+) or **VS Code** with .NET extensions

### Verify Setup

```bash
dotnet --version        # Check .NET version
dotnet workload list    # Check MAUI workload
dotnet workload install maui  # Install if needed
```

---

## 2️⃣ Installation

### Method 1: dotnet CLI (Recommended)
```bash
dotnet add package MauiPersianToolkit --version 2.0.7
```

### Method 2: Visual Studio NuGet Package Manager
1. Tools → Manage NuGet Packages for Solution
2. Search "MauiPersianToolkit"
3. Select version 2.0.7
4. Click Install

### Method 3: Package Manager Console
```powershell
Install-Package MauiPersianToolkit -Version 2.0.7
```

### Method 4: Edit .csproj File
```xml
<ItemGroup>
    <PackageReference Include="MauiPersianToolkit" Version="2.0.7" />
</ItemGroup>
```

Then restore:
```bash
dotnet restore
```

---

## 3️⃣ Initialization

### Step 1: Configure MauiProgram

Edit `MauiProgram.cs`:

```csharp
using MauiPersianToolkit;
using MauiCommunityToolkit.Extensions;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .ConfigureFonts(fonts =>
            {
                fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
                fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
                fonts.AddFont("IranianSans.ttf", "IranianSans");
                fonts.AddFont("FontAwesome.ttf", "FontAwesome");
            })
            .UseMauiCommunityToolkit()           // Community Toolkit
            .UsePersianUIControls();             // Persian Controls
        
        return builder.Build();
    }
}
```

### Step 2: Register Dialog Service (Optional)

For dialog functionality, register the service:

```csharp
// In MauiProgram.cs, before build.Build()
builder.Services.AddSingleton<IDialogService, DialogService>();
```

### Step 3: Add Using Statements

In your files:
```csharp
using MauiPersianToolkit;
using MauiPersianToolkit.Services.Calendar;
using MauiPersianToolkit.Enums;
using MauiPersianToolkit.Services.Dialog;
```

Or globally in `GlobalUsings.cs`:
```csharp
global using MauiPersianToolkit;
global using MauiPersianToolkit.Services.Calendar;
global using MauiPersianToolkit.Enums;
```

---

## 4️⃣ Basic Usage Examples

### Example 1: Persian DatePicker

**XAML:**
```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:persian="clr-namespace:MauiPersianToolkit.Controls;assembly=MauiPersianToolkit"
             x:Class="MyApp.MainPage"
             Title="Persian DatePicker Demo">

    <VerticalStackLayout Padding="20" Spacing="15">
        <Label Text="Select Your Birth Date" FontSize="18" FontAttributes="Bold"/>
        
        <persian:DatePicker 
            PlaceHolder="Select Date" 
            SelectedPersianDate="{Binding SelectedDate}"
            CalendarType="Persian"
            DisplayFormat="yyyy/MM/dd" />
        
        <Label Text="{Binding SelectedDate, StringFormat='You selected: {0}'}" 
               FontSize="16" />
    </VerticalStackLayout>
</ContentPage>
```

**Code-Behind:**
```csharp
public partial class MainPage : ContentPage
{
    public MainPage()
    {
        InitializeComponent();
        BindingContext = new MainViewModel();
    }
}
```

### Example 2: Multi-Calendar Support

```csharp
using MauiPersianToolkit;
using MauiPersianToolkit.Services.Calendar;
using MauiPersianToolkit.Enums;

public class CalendarDemo
{
    public static void DisplayMultipleCalendars()
    {
        var today = DateTime.Now;
        
        // Using Extension Methods
        string persian = today.ToPersianDate();              // "1403/05/25"
        string hijri = today.ToCalendarDate(CalendarType.Hijri);    // "1446/02/21"
        
        // Using Calendar Services
        var persianService = CalendarServiceFactory.GetService(CalendarType.Persian);
        string monthName = persianService.GetMonthName(5);   // "خرداد"
        bool isLeap = persianService.IsLeapYear(1403);
        
        Debug.WriteLine($"Persian: {persian}");
        Debug.WriteLine($"Month: {monthName}");
        Debug.WriteLine($"Is Leap Year: {isLeap}");
        Debug.WriteLine($"Hijri: {hijri}");
    }
}
```

### Example 3: Dialog Usage

```csharp
public partial class DialogDemoPage : ContentPage
{
    private readonly IDialogService _dialogService;
    
    public DialogDemoPage()
    {
        InitializeComponent();
        _dialogService = ServiceProvider.GetService<IDialogService>();
    }
    
    private async void OnAlertClicked(object sender, EventArgs e)
    {
        await _dialogService.Alert("Welcome to MauiPersianToolkit!");
    }
    
    private async void OnConfirmClicked(object sender, EventArgs e)
    {
        var config = new ConfirmConfig
        {
            Title = "Confirmation",
            Message = "Do you want to continue?",
            AcceptText = "Yes",
            CancelText = "No",
            OnAction = (result) =>
            {
                Debug.WriteLine($"User chose: {(result ? "Yes" : "No")}");
            }
        };
        
        await _dialogService.Confirm(config);
    }
    
    private async void OnPromptClicked(object sender, EventArgs e)
    {
        var config = new PromptConfig
        {
            Title = "Enter Name",
            Message = "What is your name?",
            Placeholder = "Your name here",
            AcceptText = "OK",
            CancelText = "Cancel",
            OnAction = (result) =>
            {
                if (result.IsOk)
                    Debug.WriteLine($"Entered: {result.Input}");
            }
        };
        
        await _dialogService.Prompt(config);
    }
}
```

### Example 4: TreeView Control

```xml
<persian:TreeView ItemsSource="{Binding TreeItems}" 
                  SelectionMode="Multiple"
                  SelectedItems="{Binding SelectedItems}">
    <persian:TreeView.ItemTemplate>
        <DataTemplate>
            <Label Text="{Binding Name}" />
        </DataTemplate>
    </persian:TreeView.ItemTemplate>
</persian:TreeView>
```

---

## 5️⃣ Common Use Cases

### Persian Date Display
```csharp
var birthDate = new DateTime(1990, 5, 15);
var persian = birthDate.ToPersianDate();  // "1369/02/25"
```

### Calendar Conversion
```csharp
var persianService = CalendarServiceFactory.GetService(CalendarType.Persian);
var hijriService = CalendarServiceFactory.GetService(CalendarType.Hijri);

var gregorianDate = DateTime.Now;
var persianDate = persianService.ToCalendarDate(gregorianDate);
var hijriDate = hijriService.ToCalendarDate(gregorianDate);
```

### Selection Modes
```xml
<!-- Single Selection (default) -->
<persian:DatePicker SelectionMode="Single" />

<!-- Multiple Selection -->
<persian:DatePicker SelectionMode="Multiple" />

<!-- Range Selection -->
<persian:DatePicker SelectionMode="Range" />
```

---

## 6️⃣ Customization

### Custom Colors
```xml
<persian:DatePicker 
    SelectDayColor="Blue"
    SelectedDayColor="Red"
    TodayColor="Green" />
```

### Custom Fonts
```xml
<persian:DatePicker 
    FontFamily="IranianSans"
    FontSize="16" />
```

### Holiday Configuration
```xml
<persian:DatePicker 
    CanSelectHolidays="False"
    HighlightHolidays="True" />
```

---

## 7️⃣ Troubleshooting

### Package Not Installing
```bash
dotnet nuget locals all --clear
dotnet add package MauiPersianToolkit
```

### Controls Not Found
- Verify `xmlns:persian="clr-namespace:MauiPersianToolkit.Controls;assembly=MauiPersianToolkit"`
- Check `.UsePersianUIControls()` is called in MauiProgram

### Persian Text Shows as Boxes
- Add IranianSans.ttf to your Fonts folder
- Configure in MauiProgram.cs
- Set `FontFamily="IranianSans"` in XAML

### Dialog Service Null
- Ensure `AddSingleton<IDialogService>()` is registered
- Inject service in constructor
- Use dependency injection, not direct instantiation

---

## 8️⃣ Next Steps

Now that you're set up:

1. **Explore Features** → Read [Features Overview](./Features-Overview)
2. **See Examples** → Check [Examples & Use Cases](./Examples-and-Use-Cases)
3. **Get Help** → Visit [FAQ](./FAQ)
4. **Contribute** → Join [Feedback and Community](./Feedback-and-Community)

---

## 🎯 Key Points to Remember

✅ Always call `.UsePersianUIControls()` in MauiProgram
✅ Register dialog service if using dialogs
✅ Use proper XAML namespace for Persian controls
✅ Add IranianSans font for proper Persian display
✅ All controls support data binding and MVVM patterns

---

## 📚 Learn More

- [Features Overview](./Features-Overview) - All features documented
- [Installation & Setup](./Installation-and-Setup) - Detailed setup
- [Examples & Use Cases](./Examples-and-Use-Cases) - Real examples
- [FAQ](./FAQ) - Common questions
