# 🍠**Creating Dynamic, DataGrid Styles** 🥔

In this tutorial, we'll demonstrate how to create potato-inspired styles and templates for a `DataGrid` in WPF. We'll work with dynamic resources such as potato-colored text and rustic background textures, adding some extra functionality to your `UserControl`.

Let’s begin by setting up the necessary resources, then customize your `DataGrid` to give it a hearty, potato-inspired look!

---

## **Step 1: Define Potato-Themed Resources in XAML** 🥔

First, we'll define the necessary potato-themed resources inside the `UserControl.Resources`. These include a converter for dynamically adjusting the maximum height, along with styles for text alignment and conditional styles for text color and tooltips.

### **UserControl.Resources with Potato-Style Resources** 🥔

```xml
<UserControl.Resources>
    <!-- Potato-Inspired Converter for Dynamic DataGrid Height -->
    <local:HeightToMaxDataGridHeightConverter x:Key="HeightToMaxDataGridHeightConverter"/>

    <!-- Style for Centered TextBlock (Potato Theme) -->
    <Style x:Key="centeredPotatoTextStyle" TargetType="TextBlock">
        <Setter Property="HorizontalAlignment" Value="Center"/>
        <Setter Property="VerticalAlignment" Value="Center"/>
    </Style>

    <!-- Foreground Style for TextBlock with Potato Color Change Trigger -->
    <Style x:Key="potatoForegroundTextStyle" TargetType="TextBlock">
        <Setter Property="Foreground" Value="{DynamicResource potatoBrush_ThemeForeground}"/>
        <Style.Triggers>
            <DataTrigger Binding="{Binding ComboValue}" Value="{StaticResource potato_value}">
                <Setter Property="Foreground" Value="Transparent"/>
                <Setter Property="ToolTip" Value="This text is read-only!" />
            </DataTrigger>
        </Style.Triggers>
    </Style>
</UserControl.Resources>
```

**Explanation:**

- **HeightToMaxDataGridHeightConverter**: A converter that adjusts the height of the `DataGrid` dynamically.
- **centeredPotatoTextStyle**: Centers the text within a `TextBlock`, giving it a rustic, potato-like appearance.
- **potatoForegroundTextStyle**: Changes the text color when certain conditions are met and includes a tooltip for read-only text.

---

## **Step 2: Creating the Template Helper for Potato Styling** 🥔

Next, we’ll create a helper class called `PotatoTemplateHelper`, where we'll add methods for styling a `ComboBox`, creating `DataTemplates`, and more. Just like preparing a hearty potato dish, we’ll mix in some tasty styling techniques.

### **PotatoTemplateHelper with Useful Methods** 🥔

```csharp
public static class PotatoTemplateHelper
{
    public static Style CreateComboBoxPotatoStyle(SelectionChangedEventHandler selectionChangedEventHandler)
    {
        var style = new Style(typeof(ComboBox));

        // Set the event handler for SelectionChanged
        style.Setters.Add(new EventSetter(ComboBox.SelectionChangedEvent, selectionChangedEventHandler));

        // Center the content in the ComboBox (like mashed potatoes in a bowl!)
        style.Setters.Add(new Setter(ComboBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center));
        style.Setters.Add(new Setter(ComboBox.VerticalContentAlignmentProperty, VerticalAlignment.Center));

        // Style the ComboBoxItems with a rustic, potato-colored background
        style.Setters.Add(new Setter(ComboBox.ItemContainerStyleProperty, new Style(typeof(ComboBoxItem))
        {
            Setters =
            {
                new Setter(ComboBoxItem.BackgroundProperty, Brushes.BurlyWood),
                new Setter(ComboBoxItem.ForegroundProperty, Brushes.Black)
            },

            Triggers =
            {
                new DataTrigger
                {
                    Binding = new Binding("IsSelected"),
                    Value = true,
                    Setters =
                    {
                        new Setter(ComboBoxItem.BackgroundProperty, Brushes.SaddleBrown),
                        new Setter(ComboBoxItem.ForegroundProperty, Brushes.White)
                    }
                },
                new Trigger
                {
                    Property = ComboBoxItem.IsMouseOverProperty,
                    Value = true,
                    Setters =
                    {
                        new Setter(ComboBoxItem.BackgroundProperty, Brushes.Wheat),
                        new Setter(ComboBoxItem.ForegroundProperty, Brushes.Black)
                    }
                }
            }
        }));

        return style;
    }

    public static DataTemplate CreatePotatoTextTemplate(string bindingProperty, bool isPotatoRelated = false, ResourceDictionary resources = null)
    {
        var dataTemplate = new DataTemplate(typeof(TextBlock));

        var textBlockFactory = new FrameworkElementFactory(typeof(TextBlock));
        textBlockFactory.SetBinding(TextBlock.TextProperty, new Binding(bindingProperty) { Mode = BindingMode.OneWay });

        // Apply Potato Styles from resources
        var centeredPotatoStyle = (Style)resources["centeredPotatoTextStyle"];
        var potatoForegroundStyle = (Style)resources["potatoForegroundTextStyle"];

        // Combine the potato styles into a new one
        var combinedPotatoStyle = new Style(typeof(TextBlock), centeredPotatoStyle);

        foreach (var setter in potatoForegroundStyle.Setters)
        {
            combinedPotatoStyle.Setters.Add(setter);
        }

        foreach (var trigger in potatoForegroundStyle.Triggers)
        {
            combinedPotatoStyle.Triggers.Add(trigger);
        }

        // Set the style to the TextBlock
        textBlockFactory.SetValue(TextBlock.StyleProperty, centeredPotatoStyle);

        if (isPotatoRelated)
        {
            textBlockFactory.SetValue(TextBlock.StyleProperty, combinedPotatoStyle);
        }

        dataTemplate.VisualTree = textBlockFactory;
        return dataTemplate;
    }

    public static DataTemplate CreateEditingPotatoTemplate(string bindingProperty, string potatoInfo = null)
    {
        var dataTemplate = new DataTemplate(typeof(TextBox));

        var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));
        textBoxFactory.SetBinding(TextBox.TextProperty, new Binding(bindingProperty) { Mode = BindingMode.TwoWay });
        textBoxFactory.SetValue(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center);
        textBoxFactory.SetValue(TextBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center);

        if (potatoInfo != null)
        {
            textBoxFactory.SetValue(FrameworkElement.TagProperty, potatoInfo);
            textBoxFactory.AddHandler(TextBox.KeyUpEvent, new System.Windows.Input.KeyEventHandler(PotatoTextBox_KeyUp));
        }

        dataTemplate.VisualTree = textBoxFactory;
        return dataTemplate;
    }

    // KeyUp event handler to show potato-related info
    private static void PotatoTextBox_KeyUp(object sender, System.Windows.Input.KeyEventArgs e)
    {
        if (sender is TextBox textBox && textBox.IsFocused)
        {
            string potatoInfo = textBox.Tag as string;

            if (potatoInfo != null)
            {
                textBox.Text = "Potato-licious!"; // Reset value
                MessageBox.Show($"{potatoInfo} is a potato-related item! No more changes.", "Potato Info", MessageBoxButton.OK, MessageBoxImage.Information);
            }
        }
    }
}
```

---

## **Step 3: Applying the Potato Style to Your DataGrid** 🥔

Now, let’s apply these potato-themed styles and templates to your `DataGrid`. This will provide a rustic and functional user interface while maintaining a friendly potato aesthetic.

### **XAML Code for the Potato-Style DataGrid** 🥔

```xml
<DataGrid x:Name="potatoDataGrid" AutoGenerateColumns="False" Height="300" Width="500">
    <!-- Apply the potato-style cell templates for each column -->
    <DataGrid.Columns>
        <DataGridTextColumn Header="Potato Variety" Binding="{Binding PotatoName}" CellTemplate="{Binding RelativeSource={RelativeSource AncestorType=UserControl}, Path=Resources[centeredPotatoTextStyle]}"/>
        <DataGridTextColumn Header="Potato Color" Binding="{Binding PotatoColor}" CellTemplate="{Binding RelativeSource={RelativeSource AncestorType=UserControl}, Path=Resources[potatoForegroundTextStyle]}"/>
        <DataGridTemplateColumn Header="Potato Info" CellTemplate="{Binding RelativeSource={RelativeSource AncestorType=UserControl}, Path=Resources[CreatePotatoTextTemplate]}" />
    </DataGrid.Columns>
</DataGrid>
```

---

## **Step 4: Adding Interaction Logic for Your DataGrid** 🥔

Finally, let’s connect some simple behavior where users can interact with the `DataGrid` and trigger potato-related actions.

### **UserControl Logic for Potato-Style DataGrid** 🥔

```csharp
public partial class PotatoUserControl : UserControl
{
    public PotatoUserControl()
    {
        InitializeComponent();

        // Example list of potato items
        var potatoItems = new List<PotatoItem>
        {
            new PotatoItem { PotatoName = "Russet", PotatoColor = "Brown" },
            new PotatoItem { PotatoName = "Yukon Gold", PotatoColor = "Yellow" }
        };

        // Set the data source for the DataGrid
        potatoDataGrid.ItemsSource = potatoItems;
    }
}

// Define a simple PotatoItem class
public class PotatoItem
{
    public string PotatoName { get; set; }
    public string PotatoColor { get; set; }
}
```

---

## **Conclusion** 🥔

Congratulations! You’ve just learned how to create a **potato-themed DataGrid** in WPF, complete with custom styles and templates. Here's a recap of what we did:

- **Created Potato-Themed Styles** 🥔
- **Applied `DataTemplates` for custom cell appearances** 🥔
- **Added interactive templates** for text boxes 🥔
