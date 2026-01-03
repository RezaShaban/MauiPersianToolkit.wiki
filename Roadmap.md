#  Roadmap
Future plans and upcoming features for MauiPersianToolkit.

---
## Vision
MauiPersianToolkit aims to become the **most comprehensive Persian development toolkit** for .NET MAUI, helping developers build production-ready Persian applications with ease.

---

## Release Timeline

###  Version 2.0.7 (Current) **Status:**  Released
**Features:** 
-  Persian date/calendar conversion 
-  Persian digit localization 
-  RTL text helpers
-  Basic UI components (Label, Entry, Button, DatePicker) 
-  .NET 8 & 9 support 
-  Cross-platform support (Android, iOS, Windows, macOS)

**Improvements:** 
-  Performance optimizations 
-  Improved documentation 
-  Additional code examples

---

###  Version 2.1.0 (Planned - Q1 2025)
**Features in Progress:**

####  Calendar Components 
- [ ] Advanced PersianCalendarView for date selection 
- [ ] Month/Year picker with Persian names 
- [ ] Event highlighting and marking 
- [ ] Customizable calendar appearance

**Example:**
```xaml
<PersianCalendarView SelectedDate="{Binding SelectedDate}"
  EventsSource="{Binding Events}"
  ShowWeekNumbers="True" />
```
####  Enhanced UI Components 
- [ ] PersianDateRangePicker 
- [ ] PersianTimePicker 
- [ ] PersianComboBox 
- [ ] PersianSearchBar with Persian search support 
- [ ] Enhanced PersianButton with more styles

####  Formatting Helpers 
- [ ] Currency formatting with multiple currencies 
- [ ] Percentage formatting 
- [ ] Phone number formatting for Iranian numbers 
- [ ] National ID formatting (10-digit Persian ID)

**Example:** 
```csharp 
var iranianId = "1234567890".FormatIranianNationalId(); // Output: "123-456-789-0"
var phoneNumber = "09123456789".FormatIranianPhoneNumber(); // Output: "0912 345 6789"
```

####  Localization Enhancements 
- [ ] Built-in Persian locale provider 
- [ ] Automatic culture detection 
- [ ] Support for Persian regional variations
---

###  Version 2.2.0 (Planned - Q2 2025)
**Major Features:**

####  Advanced UI Controls 
- [ ] PersianDataGrid for data display 
- [ ] PersianListView with grouping 
- [ ] PersianCollectionView optimizations 
- [ ] PersianNavigationView (Windows-style navigation)

####  Text & Typography - [ ] Persian text ligature support - [ ] Text justification for Persian text 
- [ ] Automatic text direction detection and adjustment 
- [ ] Persian character validators
**Example:** ```csharp string text = " "; bool isValidPersian = text.IsValidPersianText(); string justified = text.JustifyPersianText(width: 300); ```
####  Business Features 
- [ ] Invoice/Receipt generation 
- [ ] Report generation with Persian formatting 
- [ ] Accounting number formatting 
- [ ] Financial calculation helpers
**Example:**
```csharp 
var invoice = new PersianInvoice {
InvoiceNumber = 1001,
Date = DateTime.Now,
Items = items };
var pdfContent = invoice.GeneratePDF();
```
---

###  Version 2.3.0 (Planned - Q3 2025)
**Features:**

####  Theming & Styling 
- [ ] Built-in Persian-friendly themes 
- [ ] Dark mode support for Persian apps 
- [ ] Font family management 
- [ ] Color palette recommendations for Persian design

####  Location & Maps 
- [ ] Persian location names 
- [ ] Iranian city/province support 
- [ ] Persian address formatting 
- [ ] Maps integration for Iranian regions

####  Settings & Configuration 
- [ ] App-wide Persian settings 
- [ ] Preference management 
- [ ] Language/culture switcher 
- [ ] RTL mode toggle
---

###  Version 3.0.0 (Planned - Q4 2025)
**Major Redesign:**

####  Architecture Improvements 
- [ ] Async/await support throughout 
- [ ] Dependency injection integration 
- [ ] Plugin system for extensibility 
- [ ] Performance improvements (20% faster)

####  New Packages 
- [ ] **MauiPersianToolkit.UI** - Enhanced UI components 
- [ ] **MauiPersianToolkit.Data** - Data access helpers 
- [ ] **MauiPersianToolkit.Localization** - Advanced localization 
- [ ] **MauiPersianToolkit.Reports** - Report generation

####  Platform-Specific Features 
- [ ] Android-specific optimizations 
- [ ] iOS-specific optimizations 
- [ ] Windows-specific optimizations 
- [ ] macOS-specific optimizations
---

## Community-Requested Features
Based on GitHub discussions and issues:

### High Priority 
-  Better text measurement for Persian fonts 
-  Persian spell checker/validator 
-  Better keyboard support for Persian input 
-  More number formatting options

### Medium Priority 
-  MVVM toolkit helpers 
-  Design system components 
-  Chart/graph components 
-  Persian security/cryptography helpers

### Lower Priority 
-  Web components (Blazor support) 
-  AI/ML integration 
-  Cloud integration
---

## Experimental Features

### Currently Exploring

####  AI-Powered Features 
- Persian text-to-speech 
- Persian speech recognition 
- Intelligent formatting suggestions

####  Blockchain Integration 
- Support for Persian wallet applications 
- Persian-formatted blockchain data display

####  Real-time Sync 
- Multi-device synchronization 
- Collaborative editing for Persian text
> **Note:** These are experimental and may not be included in future releases.
---

## Breaking Changes Policy

- **Major Versions (X.0.0):** May include breaking changes with migration guides - **Minor Versions (X.Y.0):** Backward compatible, new features - **Patch Versions (X.Y.Z):** Bug fixes only, fully backward compatible
---

## How to Influence the Roadmap

### Vote for Features 
1. Visit [GitHub Discussions](https://github.com/RezaShaban/MauiPersianToolkit/discussions) 
2. Upvote features you want 
3. Add your use cases

### Suggest New Features 
1. Create a new discussion 
2. Describe the feature and its use cases 3. Provide code examples if possible

### Prioritize Features 
- Features with more votes are prioritized 
- Critical bugs are addressed immediately 
- Community input shapes development
---

## Current Development Status

```
Completed (2.0.7)
 100% In Progress (2.1.0)

45% Planned (2.2.0 - 3.0.0)

20% Research Phase

10% 
```
---

## Dependencies & Compatibility

### Current 
- **MAUI Framework:** Latest (9.0+) 
- **.NET:** 8.0 and 9.0 
- **Platforms:** Android, iOS, Windows, macOS

### Future Considerations 
- .NET 10.0+ support 
- MAUI preview features 
- Platform-specific features as they become available
---

## Known Limitations

### Current Version (2.0.7) 
-  Limited RTL text measurement in some scenarios 
-  No built-in speech recognition 
-  No blockchain integration 
-  Limited Blazor support

These limitations are candidates for future versions.

---

## Release Schedule

| Version | Target Date | Status | Progress | 
|---------|------------|--------|----------| 
| 2.0.7 | Sep 2024 |  Released | 100% | 
| 2.1.0 | Q1 2025 |  In Progress | 45% | 
| 2.2.0 | Q2 2025 |  Planned | 20% | 
| 2.3.0 | Q3 2025 |  Planned | 10% | 
| 3.0.0 | Q4 2025 |  Target | 5% |

*Dates are estimates and subject to change based on community feedback and resources.*

---

## Get Involved
Want to help shape the future of MauiPersianToolkit
1. **Vote on Features** - [GitHub Discussions](https://github.com/RezaShaban/MauiPersianToolkit/discussions) 
2. **Report Issues** - [GitHub Issues](https://github.com/RezaShaban/MauiPersianToolkit/issues) 
3. **Contribute Code** - Submit a pull request 
4. **Test Preview Features** - Help test new features 
5. **Provide Feedback** - Share your thoughts and ideas
---

## Questions About the Roadmap

Check the 
- [FAQ](./FAQ) - Visit 
- [Feedback & Community](./Feedback-and-Community) - Create a discussion on GitHub - Contact the maintainers
---

## Related Links

- [Home](./Home) - Project overview
- [Features Overview](./Features-Overview) - Current features 
- [Installation & Setup](./Installation-and-Setup) - Get started 
- [Feedback & Community](./Feedback-and-Community) - Get involved 
