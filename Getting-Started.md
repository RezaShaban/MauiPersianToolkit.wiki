# 🚀 Getting Started with MauiPersianToolkit

Follow these steps to quickly integrate MauiPersianToolkit into your .NET MAUI application and start building Persian apps.

## 1️⃣ Requirements

Before installing MauiPersianToolkit, ensure you have:

- **.NET 8.0** or **.NET 9.0** SDK installed on your machine
- **MAUI workload** installed and configured
- An existing **MAUI project** (Android, iOS, Windows, or macOS target)
- **(Recommended)** Visual Studio 2022 (version 17.4 or later) or VS Code

### Verify Your Setup

**Check .NET version:**
```bash
dotnet --version
```

**Check MAUI workload:**
```bash
dotnet workload list
```

**If MAUI isn't installed:**
```bash
dotnet workload install maui
```

---

## 2️⃣ Installation

Choose any of these installation methods:

### Method 1: dotnet CLI (Recommended)
```bash
dotnet add package MauiPersianToolkit --version 2.0.7
```

### Method 2: Visual Studio Package Manager
1. Open **NuGet Package Manager** (Tools → Manage NuGet Packages for Solution)
2. Search for **MauiPersianToolkit**
3. Select version **2.0.7**
4. Click **Install**

### Method 3: Package Manager Console
```powershell
Install-Package MauiPersianToolkit -Version 2.0.7
```

### Method 4: Edit Project File
Add to your `.csproj`:
```xml
<ItemGroup>
    <PackageReference Include="MauiPersianToolkit" Version="2.0.7" />
</ItemGroup>
```

Then restore packages:
```bash
dotnet restore
```

---

## 3️⃣ Basic Setup

### Step 1: Add the Using Statement

Add the namespace to use the toolkit:
```csharp
using MauiPersianToolkit;
```

**Option A: Add to individual files**
```csharp
// In your code file
using MauiPersianToolkit;

public partial class MyPage : ContentPage { }
```

**Option B: Add globally** (Recommended)
Edit `GlobalUsings.cs`:
```csharp
global using MauiPersianToolkit;
```

Or add to your `.csproj`:
```xml
<PropertyGroup>
    <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
```

### Step 2: Optional Initialization

Most features work out-of-the-box, but you can explicitly initialize in your `MauiProgram.cs`:

```csharp
using MauiPersianToolkit;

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
            })
            .UseMauiCommunityToolkit()
            .UseMauiPersianToolkit();
        
        return builder.Build();
    } 
}
```

### Step 3: Optional - Configure Persian Fonts

For better Persian typography, add Persian fonts:

1. Create a `Resources/Fonts` folder in your project
2. Add Persian font files (e.g., `IranSans.ttf`, `Tahoma.ttf`)
3. Reference in `MauiProgram.cs`:

```csharp
.ConfigureFonts(fonts => {
    fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
    fonts.AddFont("IranSans.ttf", "IranSans");
    fonts.AddFont("Tahoma.ttf", "Tahoma"); 
})
```

4. Use in XAML:
```xml 
<Label Text="خوش آمدید" FontFamily="IranSans" FontSize="20" />
```

---

## 4️⃣ First Example

Create a simple page to test the installation:

### Code-Behind (C#):
```csharp
using MauiPersianToolkit;

namespace MyMauiApp;

public partial class MainPage : ContentPage 
{
    public MainPage()
    {
        InitializeComponent();
        
        // Test Persian date conversion
        var persianDate = DateTime.Now.ToPersianDate();
        DateLabel.Text = $"Today: {persianDate}";
        
        // Test Persian digit conversion
        var number = 12345.ToPersianDigits();
        NumberLabel.Text = $"Number: {number}";
        
        // Test RTL text detection
        string text = "سلام";
        bool isRTL = text.IsRTL();
        RTLLabel.Text = $"Is RTL: {isRTL}";
    } 
}
```

### XAML Markup:
```xml 
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    x:Class="MyMauiApp.MainPage"
    FlowDirection="RTL"
    Title="Welcome to MauiPersianToolkit">
    
    <VerticalStackLayout Spacing="20" Padding="20">
        <Label x:Name="DateLabel" FontSize="18" FontAttributes="Bold" />
        <Label x:Name="NumberLabel" FontSize="18" />
        <Label x:Name="RTLLabel" FontSize="18" />
    </VerticalStackLayout>
    
</ContentPage>
```

### Expected Output:
```
Today: ۱۴۰۵/۱۰/۱۳
Number: ۱۲۳۴۵
Is RTL: True
```

---

## 5️⃣ Common Use Cases

### Display a Persian Date
```csharp
var birthday = new DateTime(1990, 5, 15);
var persianBirthday = birthday.ToPersianDate();
BirthdayLabel.Text = $"تولد: {persianBirthday}";
```

### Format Currency in Persian
```csharp
decimal price = 250000;
var persianPrice = price.ToString("N0").ToPersianDigits();
PriceLabel.Text = $"قیمت: {persianPrice} ریال";
```

### Create an RTL Form
```xml
<VerticalStackLayout FlowDirection="RTL" Spacing="10" Padding="20">
    <Label Text="فرم ثبت نام" FontSize="20" FontAttributes="Bold" />
    <Label Text="نام:" />
    <Entry Placeholder="نام خود را وارد کنید" />
    <Label Text="ایمیل:" />
    <Entry Placeholder="ایمیل خود را وارد کنید" />
    <Button Text="ثبت نام" Clicked="OnRegisterClicked" />
</VerticalStackLayout>
```

---

## 6️⃣ Next Steps

Now that you have MauiPersianToolkit installed, explore:

### Learn More
* [Features Overview](./Features-Overview) → Explore all available features
* [Examples & Use Cases](./Examples-and-Use-Cases) → See practical examples
* [Installation & Setup](./Installation-and-Setup) → Detailed configuration guide

### Get Help
* [FAQ](./FAQ) → Common questions and solutions
* [Feedback & Community](./Feedback-and-Community) → Get support and contribute

### What to Build
* Persian e-commerce apps with price formatting
* Appointment/calendar apps with Persian dates
* Multi-language apps with RTL support
* Business applications with Persian localization
* Content management systems for Persian users

---

## 🎯 Quick Tips

1. **Use Extension Methods** - Most features extend .NET types:
   ```csharp
   int number = 123;
   string persianNumber = number.ToPersianDigits(); // "۱۲۳"
   ```

2. **Chain Operations** - Combine methods for powerful results:
   ```csharp
   var result = DateTime.Now
       .ToPersianDate()
       .ToPersianDigits();
   ```

3. **RTL in XAML** - Set FlowDirection on layouts:
   ```xml
   <ContentPage FlowDirection="RTL">
   ```

4. **Performance** - All methods are optimized and thread-safe.

5. **No Configuration Needed** - Most features work out-of-the-box!

---

## Troubleshooting

### Package Not Installing?
1. Check internet connection
2. Clear NuGet cache: `dotnet nuget locals all --clear`
3. Try again: `dotnet add package MauiPersianToolkit`

### Extension Methods Not Available?
1. Verify `using MauiPersianToolkit;` is added
2. Rebuild: `dotnet build --force`
3. Check package in `.csproj` dependencies

### Persian Text Shows as Boxes?
1. Add a Persian font to your project
2. Set font in XAML: `FontFamily="IranSans"`
3. Rebuild the project

---

## Related Links

- [Home](./Home) - Project overview
- [Features Overview](./Features-Overview) - All available features
- [Examples & Use Cases](./Examples-and-Use-Cases) - Practical examples
- [Installation & Setup](./Installation-and-Setup) - Detailed setup guide
- [FAQ](./FAQ) - Common questions and answers
