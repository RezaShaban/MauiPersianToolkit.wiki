#  Examples & Use Cases
Real-world examples demonstrating how to use MauiPersianToolkit in your MAUI applications.
---

## Table of Contents
1. [Persian Date Display](#persian-date-display) 
2. [Number and Currency Formatting](#number-and-currency-formatting) 
3. [RTL Layout Design](#rtl-layout-design)
4. [Persian Input Forms](#persian-input-forms) 
5. [Invoice and Report Generation](#invoice-and-report-generation) 
6. [E-commerce Product Display](#e-commerce-product-display) 
7. [Calendar Application](#calendar-application)
---

## Persian Date Display

### Basic Date Conversion
Display the current date in Persian calendar format:

```csharp 
// MainPage.xaml.cs 
using MauiPersianToolkit;
namespace MyMauiApp;
public partial class MainPage : ContentPage 
{
  public MainPage()
  {
    InitializeComponent();
    var today = DateTime.Now;
    var persianDate = today.ToPersianDate();
    var persianDateTime = today.ToPersianDateTime();
    DateLabel.Text = $" : {persianDate}";
    DateTimeLabel.Text = $"  : {persianDateTime}";
  } 
}
```
### Display Birth Date in Persian
```csharp 
var birthDate = new DateTime(1990, 5, 15); 
var persianBirthDate = birthDate.ToPersianDate(); 
BirthDateLabel.Text = $" : {persianBirthDate}";
// Calculate age in Persian calendar 
var age = DateTime.Now.Year - birthDate.Year; 
AgeLabel.Text = $": {age} "; 
```
### Events Timeline
```csharp 
var events = new[] 
{
  new { Name = " 1", Date = new DateTime(2024, 1, 15) },
  new { Name = " 2", Date = new DateTime(2024, 6, 20) },
  new { Name = " 3", Date = new DateTime(2024, 12, 25) } 
};
foreach (var @event in events) 
{
  var persianDate = @event.Date.ToPersianDate();
  Console.WriteLine($"{@event.Name}: {persianDate}"); 
} 
```
---

## Number and Currency Formatting

### Product Pricing
Display prices in Persian format:
```csharp
public partial class ProductPage : ContentPage 
{
  public ProductPage()
  {
    InitializeComponent();
    decimal price = 1250000; // 1,250,000 Toman
    var persianPrice = price.ToString("N0").ToPersianDigits();
    PriceLabel.Text = $": {persianPrice} ";
  } 
}
```
### Currency Conversion
```csharp 
decimal priceInDollars = 50; 
decimal exchangeRate = 42000; // 1 USD = 42,000 Toman 
decimal priceInToman = priceInDollars * exchangeRate;
var formattedPrice = priceInToman.ToString("N0").ToPersianDigits(); 
PriceLabel.Text = $": {formattedPrice} "; 
```
### Shopping Cart Total
```csharp
public class CartItem 
{
  public string Name { get; set; }
  public int Quantity { get; set; }
  public decimal Price { get; set; } 
}
var cartItems = new List<CartItem> 
{
  new CartItem { Name = " 1", Quantity = 2, Price = 100000 },
  new CartItem { Name = " 2", Quantity = 1, Price = 250000 } 
};
decimal total = 0;
foreach (var item in cartItems) 
{
  total += item.Price * item.Quantity; 
}
var persianTotal = total.ToString("N0").ToPersianDigits();
TotalLabel.Text = $": {persianTotal} ";
```
### Discount Calculation
```csharp

decimal originalPrice = 500000; 
decimal discountPercent = 20; 
decimal discountAmount = originalPrice * (discountPercent / 100); 
decimal finalPrice = originalPrice - discountAmount;
var persianOriginal = originalPrice.ToString("N0").ToPersianDigits(); 
var persianDiscount = discountPercent.ToPersianDigits(); 
var persianFinal = finalPrice.ToString("N0").ToPersianDigits();
PriceLabel.Text = $" : {persianOriginal} "; 
DiscountLabel.Text = $": {persianDiscount}%"; 
FinalLabel.Text = $" : {persianFinal} ";
```
---

## RTL Layout Design

### Basic RTL Layout
```xml
<!-- MainPage.xaml --> 
<xml version="1.0" encoding="utf-8" >
<ContentPage
  xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
  xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
  x:Class="MyMauiApp.MainPage"
  FlowDirection="RTL"
  Title=" ">
    <VerticalStackLayout Spacing="20" Padding="20">
    <Label Text=" " FontSize="28" FontAttributes="Bold" />
    <Label Text="   " FontSize="16" />
    </VerticalStackLayout>
</ContentPage>
```
### Mixed LTR and RTL Content
```xml 
<VerticalStackLayout FlowDirection="RTL" Spacing="10">
<Label Text=" :  " />
<!-- Mixed content -->
<HorizontalStackLayout Spacing="5">
<Label Text=":" />
<Label Text="CODE-12345" FontAttributes="Bold" />
</HorizontalStackLayout>
<Label Text=":         ." LineBreakMode="WordWrap" /> 
</VerticalStackLayout>
```

### RTL Grid Layout
```xml
<Grid FlowDirection="RTL" ColumnDefinitions="*, *" RowDefinitions="Auto, Auto" ColumnSpacing="10" RowSpacing="10">
  <Label Grid.Row="0" Grid.Column="0" Text=":" FontAttributes="Bold" />
  <Entry Grid.Row="0" Grid.Column="1" Placeholder="    " />
  <Label Grid.Row="1" Grid.Column="0" Text=":" FontAttributes="Bold" />
  <Entry Grid.Row="1" Grid.Column="1" Placeholder="    " /> 
</Grid>
```
---

## Persian Input Forms

### Simple Contact Form
```csharp 
// ContactPage.xaml.cs using MauiPersianToolkit;
public partial class ContactPage : ContentPage 
{
  public ContactPage()
  {
    InitializeComponent();
  }
  private void OnSubmit(object sender, EventArgs e)
  {
    var name = NameEntry.Text;
    var email = EmailEntry.Text;
    var message = MessageEditor.Text;
    if (string.IsNullOrWhiteSpace(name) ||
      string.IsNullOrWhiteSpace(email) ||
      string.IsNullOrWhiteSpace(message))
    {
      DisplayAlert("", "     ", "");
      return;
    }
    // Process form
    DisplayAlert("", "   ", "");
  } 
} 
```
```xml
<!-- ContactPage.xaml -->
<xml version="1.0" encoding="utf-8" > 
<ContentPage
  xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
  xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
  x:Class="MyMauiApp.ContactPage"
  FlowDirection="RTL"
  Title="  ">
  <VerticalStackLayout Padding="20" Spacing="15">
    <Label Text=" " FontSize="24" FontAttributes="Bold" />
    <Label Text=":" FontAttributes="Bold" />
    <Entry x:Name="NameEntry" Placeholder="    " />
    <Label Text=":" FontAttributes="Bold" />
    <Entry x:Name="EmailEntry" Placeholder="    " />
    <Label Text=":" FontAttributes="Bold" />
    <Editor x:Name="MessageEditor" Placeholder="   " HeightRequest="150" />
    <Button Text="" Clicked="OnSubmit" />
  </VerticalStackLayout>
</ContentPage> 
```
---

## Invoice and Report Generation

### Invoice Display
```csharp
public class Invoice 
{
  public int Number { get; set; }
  public DateTime Date { get; set; }
  public string CustomerName { get; set; }
  public List<InvoiceItem> Items { get; set; } }
  public class InvoiceItem {
  public string Description { get; set; }
  public int Quantity { get; set; }
  public decimal UnitPrice { get; set; } }
  // Usage in Page public partial class InvoicePage : ContentPage {
  public InvoicePage()
  {
    InitializeComponent();
    var invoice = new Invoice
    {
      Number = 1001,
      Date = DateTime.Now,
      CustomerName = " ",
      Items = new List<InvoiceItem>
      {
        new InvoiceItem { Description = " ", Quantity = 2, UnitPrice = 100000 },
        new InvoiceItem { Description = " ", Quantity = 1, UnitPrice = 250000 }
      }
    };
    LoadInvoice(invoice);
  }
  private void LoadInvoice(Invoice invoice)
  {
    InvoiceNumberLabel.Text = $" : {invoice.Number.ToPersianDigits()}";
    InvoiceDateLabel.Text = $": {invoice.Date.ToPersianDate()}";
    CustomerLabel.Text = $" : {invoice.CustomerName}";
    decimal total = 0;
    foreach (var item in invoice.Items)
    {
      var amount = item.Quantity * item.UnitPrice;
      total += amount;
      var quantityText = item.Quantity.ToPersianDigits();
      var priceText = item.UnitPrice.ToString("N0").ToPersianDigits();
      var amountText = amount.ToString("N0").ToPersianDigits();
      ItemsStackLayout.Children.Add(new Label
      {
        Text = $"{item.Description} - : {quantityText} - : {priceText} - : {amountText}"
      });
    }
    var totalText = total.ToString("N0").ToPersianDigits();
    TotalLabel.Text = $" : {totalText} ";
  } 
} 
```
---

## E-commerce Product Display

### Product List
```csharp
public class Product 
{
  public int Id { get; set; }
  public string Name { get; set; }
  public string Description { get; set; }
  public decimal Price { get; set; }
  public int Stock { get; set; }
  public string ImageUrl { get; set; } 
}
public partial class ProductListPage : ContentPage 
{
  public ProductListPage()
  {
    InitializeComponent();
    LoadProducts();
  }
  private void LoadProducts()
  {
    var products = new List<Product>
    {
      new Product { Id = 1, Name = " 1", Price = 100000, Stock = 5 },
      new Product { Id = 2, Name = " 2", Price = 250000, Stock = 10 }
    };
    foreach (var product in products)
    {
      var frame = new Frame
      {
        HasShadow = true,
        CornerRadius = 10,
        Margin = 10,
        Content = new VerticalStackLayout
        {
          Spacing = 10,
          Padding = 15,
          Children =
          {
            new Label { Text = product.Name, FontSize = 18, FontAttributes = FontAttributes.Bold },
            new Label { Text = product.Description },
            new Label { Text = $": {product.Price.ToString("N0").ToPersianDigits()} ", FontSize = 16, TextColor = Colors.Red },
            new Label { Text = $": {product.Stock.ToPersianDigits()}", FontSize = 14 }
          }
        }
      };
      ProductsStackLayout.Children.Add(frame);
    }
  } 
} 
```
---

## Calendar Application

### Monthly Calendar View
```csharp
public partial class CalendarPage : ContentPage 
{
  public CalendarPage()
  {
    InitializeComponent();
    DisplayCurrentMonth();
  }
  private void DisplayCurrentMonth()
  {
    var today = DateTime.Now;
    var persianDate = today.ToPersianDate();
    MonthLabel.Text = $" : {persianDate}";
    var daysOfMonth = GetDaysOfMonth(today);
    var persianDigits = string.Join(" - ", daysOfMonth.Select(d => d.ToPersianDigits()));
    DaysLabel.Text = persianDigits;
  }
  private List<int> GetDaysOfMonth(DateTime date)
  {
    var daysInMonth = DateTime.DaysInMonth(date.Year, date.Month);
    return Enumerable.Range(1, daysInMonth).ToList();
  } 
} 
```
---

## Tips and Best Practices
1. **Chain Methods**: Combine operations for cleaner code
```csharp
var result = DateTime.Now.ToPersianDate().ToPersianDigits();
```

2. **Reusable Converters**: Create XAML converters for complex formatting
```csharp
public class PersianDateConverter : IValueConverter
{
  public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
  {
    if (value is DateTime date)
      return date.ToPersianDate().ToPersianDigits();
      return value;
    }
}
```

3. **Localize Everything**: Use Persian for all user-facing text in Persian apps
4. **Test RTL**: Always test layouts on both RTL and LTR devices
5. **Performance**: Use ObservableCollection for large lists instead of manually adding items
---

## More Resources

- [Features Overview](./Features-Overview) - Detailed feature documentation 
- [Installation & Setup](./Installation-and-Setup) - Setup guide 
- [FAQ](./FAQ) - Common questions 
- [Feedback & Community](./Feedback-and-Community) - Get help 
