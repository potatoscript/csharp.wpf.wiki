# 🥔 **Potato Radio Button Tutorial** 🥔

Hey there, my spud-tacular friends! 🥔 Potatoscript here, ready to show you how to create **delicious potato-themed radio buttons** in your **DataGrid**. It’s going to be a fun, spud-tacular journey—let's make it a **potato-perfect** experience! 🥔✨

---

## 🥔 **Step 1: Set Up Your Potato Columns** 🥔

We start by crafting the perfect **columns** to hold your **potato radio buttons**. Here’s how to get those columns lined up just right:

```csharp
private void SetPotatoColumns()
{
    try
    {
        // Set up the perfect styles for your Text and TextBox (think mashed potatoes!)
        Style centeredPotatoTextStyle = TemplateHelper.CreatePotatoCenteredStyle(typeof(TextBlock));
        Style centeredPotatoEditingTextStyle = TemplateHelper.CreatePotatoCenteredStyle(typeof(TextBox));

        // Create your list of potato columns—nice and organized, just like your potato storage!
        var potatoColumns = new List<DataGridColumn>
        {
            // This one is hidden, like a potato underground 🥔
            new DataGridTextColumn
            {
                Header = "Potato ID",
                Binding = new Binding("PotatoId") { Mode = BindingMode.OneWay },
                Visibility = Visibility.Collapsed
            },
            // This one is for the Potato Name
            new DataGridTextColumn
            {
                Header = "Potato Name",
                Binding = new Binding("PotatoName") { Mode = BindingMode.TwoWay },
                Width = new DataGridLength(1, DataGridLengthUnitType.Star),
                ElementStyle = centeredPotatoTextStyle,
                EditingElementStyle = centeredPotatoEditingTextStyle
            },
            // The Potato Check column with the cutest RadioPotatoButton ever 🥔
            new DataGridTemplateColumn
            {
                Header = "Potato Checked?",
                Width = 200,
                CellTemplate = new DataTemplate
                {
                    VisualTree = CreatePotatoRadioButtonTemplate(viewModel, potatoDataGrid)
                }
            }
        };

        // Set the potato columns for your DataGrid
        potatoDataGrid.SetPotatoColumns(potatoColumns);
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Oops! There was a problem setting the potato columns: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

## 🥔 **Step 2: Create the Potato Radio Button Template** 🥔

Next, we’ll create the **potato-perfect radio button template** for our potato column. This button will be as **cute and functional** as a baked potato! 🥔💖

```csharp
public static FrameworkElementFactory CreatePotatoRadioButtonTemplate(PotatoViewModel<PotatoModel> viewModel, DataGrid potatoDataGrid)
{
    // Create a border with a soft potato-colored frame
    FrameworkElementFactory potatoBorder = new FrameworkElementFactory(typeof(Border));

    // Set up a StackPanel to hold the Potato Radio Button 🥔
    FrameworkElementFactory potatoStackPanel = new FrameworkElementFactory(typeof(StackPanel));
    potatoStackPanel.SetValue(StackPanel.OrientationProperty, Orientation.Horizontal);
    potatoStackPanel.SetValue(FrameworkElement.MarginProperty, new Thickness(5, 10, 5, 5));

    // Create the RadioPotatoButton
    FrameworkElementFactory potatoRadioButton = new FrameworkElementFactory(typeof(RadioButton));
    potatoRadioButton.SetValue(RadioButton.ContentProperty, "Do you like potatoes? 🥔");
    potatoRadioButton.SetBinding(RadioButton.IsCheckedProperty, new Binding("PotatoChecked") { Mode = BindingMode.TwoWay });
    potatoRadioButton.SetValue(RadioButton.GroupNameProperty,"PotatoGroup");

    // Attach event handlers for when the potato button is checked or unchecked 🥔
    potatoRadioButton.AddHandler(RadioButton.CheckedEvent, new RoutedEventHandler((sender, e) => PotatoRadioButton_StatusChanged(sender, e, viewModel, potatoDataGrid)));
    potatoRadioButton.AddHandler(RadioButton.UncheckedEvent, new RoutedEventHandler((sender, e) => PotatoRadioButton_StatusChanged(sender, e, viewModel, potatoDataGrid)));

    // Add the RadioPotatoButton to the StackPanel!
    potatoStackPanel.AppendChild(potatoRadioButton);

    // Add the StackPanel to the Border (like putting potatoes in a basket 🥔)
    potatoBorder.AppendChild(potatoStackPanel);

    return potatoBorder;
}
```

---

## 🥔 **Step 3: Update the Potato Radio Button Status** 🥔

When someone clicks the potato button, we want to **check** or **uncheck** it and update the **potato data**. Here’s how we do that!

```csharp
private static void PotatoRadioButton_StatusChanged(object sender, RoutedEventArgs e, PotatoViewModel<PotatoModel> viewModel, DataGrid potatoDataGrid)
{
    var potatoRadioButton = sender as RadioButton;

    if (potatoRadioButton != null && potatoRadioButton.DataContext is PotatoModel potatoContext)
    {
        // If the radio button is checked, we set the PotatoChecked value to true 🥔
        if (potatoRadioButton.IsChecked == true)
        {
            potatoContext.PotatoChecked = true;
        }
        else
        {
            // If the radio button is unchecked, we set the PotatoChecked value to false 🥔
            potatoContext.PotatoChecked = false;
        }

        // Commit the changes so your potatoes stay fresh! 🥔
        potatoDataGrid.CommitEdit(DataGridEditingUnit.Row, true);

        // Get the updated potato items from the DataGrid’s ItemsSource
        var potatoItems = potatoDataGrid.ItemsSource as List<PotatoModel>;

        if (potatoItems != null)
        {
            // Save the potato data to the JSON file 🥔
            viewModel.UpdatePotatoJsonFile(potatoItems);
        }
    }
}
```

---

## 🥔 **Step 4: Save the Potato Data to a JSON File** 🥔

Let’s **save** those spud-tacular potato updates into a **JSON file**—just like storing potatoes in a cool cellar! 🥔

```csharp
public void UpdatePotatoJsonFile(List<PotatoModel> potatoItems)
{
    try
    {
        // Save the potato list to a file (think of it like filling your potato pantry!)
        File.WriteAllText("potatoData.json", JsonConvert.SerializeObject(potatoItems, Formatting.Indented));
        MessageBox.Show("Hooray! Your potato data is saved! 🥔", "Potato Update", MessageBoxButton.OK, MessageBoxImage.Information);
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Oops! There was an error while saving your potato data: {ex.Message}", "Potato Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

## 🥔 **Conclusion** 🥔

And that’s how you make **potato-themed radio buttons** in your **DataGrid**! 🥔💖 Now you have buttons that **update** with a click, and the **potato data** is safely stored in a **JSON file** for later use! 🥔✨

You’re officially a **Potato Radio Button Master**! 🥔 If you have any questions or need more potato-powered help, feel free to reach out! 🥔💖