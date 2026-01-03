#  Installation & Setup
Complete guide to installing and configuring MauiPersianToolkit in your .NET MAUI project.

---

## Prerequisites
Before you begin, ensure you have:

- **.NET 8.0** or **.NET 9.0** SDK installed 
- **MAUI workload** installed 
- A **MAUI project** created (Android, iOS, macOS, or Windows) 
- **Visual Studio 2022** (version 17.4 or later) or **VS Code** with .NET extensions

### Check Your Setup
Verify your .NET version: ```bash dotnet --version ```
Check installed MAUI workload: ```bash dotnet workload list ```
If MAUI isn't installed: ```bash dotnet workload install maui ```

---

## Installation Methods

### Method 1: Using dotnet CLI (Recommended)
```bash
dotnet add package MauiPersianToolkit --version 2.0.7
```
### Method 2: Visual Studio Package Manager
1. Open **NuGet Package Manager** (Tools  NuGet Package Manager  Manage NuGet Packages for Solution) 2. Search for **MauiPersianToolkit** 3. Select version **2.0.7** 4. Click **Install**

### Method 3: Package Manager Console
```powershell
Install-Package MauiPersianToolkit -Version 2.0.7
```
### Method 4: Edit `.csproj` File Manually
Add this line to your `.csproj` file:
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

## Initial Setup

### Step 1: Add Using Statement
Add the namespace to your C# file or globally:
```csharp
using MauiPersianToolkit;
```
To add globally, edit your `.csproj`: 
```xml
<ItemGroup>
  <CompilationMetadata Include="MauiPersianToolkit" /> 
</ItemGroup> 
```
Or in `GlobalUsings.cs`: 
```csharp
global using MauiPersianToolkit;
```

### Step 2: Initialize (Optional)
Most features work out-of-the-box, but you can explicitly initialize:
```csharp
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
      });
      // Initialize MauiPersianToolkit
      MauiPersianToolkitInitializer.Init();
    return builder.Build();
  } 
}
```

### Step 3: Configure Persian Fonts (Optional)
For better Persian typography, add Persian fonts to your project:
1. Create a `Fonts` folder in your project 
2. Add Persian fonts (e.g., IranSans.ttf, Tahoma.ttf) 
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
<Label Text=" " FontFamily="IranSans" /> 
```
---

## Project Structure
After installation, your typical MAUI project looks like:
```
MyMauiApp/ 
  Resources/ 
  Fonts/ 
    IranSans.ttf 
    OpenSans-Regular.ttf 
   Images/ 
   Styles/
  Pages/ 
   MainPage.xaml 
   MainPage.xaml.cs
   MauiProgram.cs
   App.xaml
  MyMauiApp.csproj 
 ```
---

## Platform-Specific Setup

### Android
No additional setup needed. MauiPersianToolkit works out-of-the-box on Android.
**Optional:** For RTL text support, ensure your `AndroidManifest.xml` includes: ```xml <application android:supportsRtl="true" ... > ```
### iOS
No additional setup needed. MauiPersianToolkit works out-of-the-box on iOS.
**Optional:** Add to `Info.plist` for RTL support: 
```xml
<key>NSAppTransportSecurity</key> 
<dict>
  <key>NSAllowsArbitraryLoads</key>
  <true/>
</dict> 
```

### Windows
No additional setup needed. MauiPersianToolkit works out-of-the-box on Windows.

### macOS
No additional setup needed. MauiPersianToolkit works out-of-the-box on macOS.

---

## Verification
Create a simple test page to verify installation:
```csharp
// MainPage.xaml.cs using MauiPersianToolkit;
namespace MyMauiApp;
public partial class MainPage : ContentPage 
{
  public MainPage()
  {
    InitializeComponent();
    // Test Persian date
    var persianDate = DateTime.Now.ToPersianDate();
    MainLabel.Text = $"Today: {persianDate}";
    // Test Persian digits
    var number = 12345.ToPersianDigits();
    NumberLabel.Text = $"Number: {number}";
  } 
} 
```

```xml 
<!-- MainPage.xaml --> <xml version="1.0" encoding="utf-8" > <ContentPage
xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
x:Class="MyMauiApp.MainPage"
FlowDirection="RTL">
<VerticalStackLayout Spacing="20" Padding="20">
<Label x:Name="MainLabel" FontSize="24" />
<Label x:Name="NumberLabel" FontSize="20" />
</VerticalStackLayout>
</ContentPage> 
```
Expected output: 
``` 
Today: // Number:  
```

---

## Troubleshooting

### Package Not Found 
- Ensure you're connected to nuget.org 
- Clear NuGet cache: `dotnet nuget locals all --clear` - Try: `dotnet add package MauiPersianToolkit --version 2.0.7`

### Extensions Not Available 
- Verify `using MauiPersianToolkit;` is added 
- Rebuild the project: `dotnet build --force` 
- Check that the package is in `.csproj` dependencies

### RTL Not Working 
- Check `FlowDirection="RTL"` is set on parent layouts 
- Verify platform supports RTL (all platforms supported) 
- Test with simple Persian text first

### Font Issues 
- Ensure Persian font files are in `Resources/Fonts/` 
- Rebuild project after adding fonts 
- Verify font name in `MauiProgram.cs` matches file name
---

## Next Steps

- [Getting Started](./Getting-Started) - Quick start guide 
- [Features Overview](./Features-Overview) - Learn all features 
- [Examples & Use Cases](./Examples-and-Use-Cases) - Practical examples 
- [FAQ](./FAQ) - Common questions 
