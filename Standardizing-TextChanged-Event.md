# 🍠 Standardizing `TextChanged` Event Handling with a Potato Twist 🥔

## 🥔 Before the Tater Makeover: Spud-tacular Mess!

Before we started sprucing things up, our `TextBox` input handling was like mashed potatoes without seasoning—plain, repetitive, and prone to mistakes. Let's take a look at what we had before the potatoes got roasted! 🥔

### 🥔 Before Code: Starchy & Messy

```csharp
private void PotatoTextBox_TextChanged(object sender, TextChangedEventArgs e)
{
    try
    {
        if (sender is TextBox textBox)
        {
            string inputText = textBox.Text.Trim();

            // Validate the input
            if (inputText == "Spud" || inputText == "Tater")
            {
                // Reset background color to default potato skin color
                textBox.ClearValue(TextBox.BackgroundProperty);

                // Update the potato list
                var items = PotatoDataGrid.ItemsSource as List<PotatoModel>;
                if (items != null)
                {
                    PotatoViewModel.UpdatePotatoList(items);
                }
            }
            else
            {
                // Invalid input: Make the background mash-tastic (pink)!
                textBox.Background = System.Windows.Media.Brushes.LightPink;
                MessageBox.Show("Only 'Spud' or 'Tater' are valid inputs!", "Error", MessageBoxButton.OK, MessageBoxImage.Warning);
            }
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Oops! A potato peeler error: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

### What Went Wrong? 🧐
1. **Too Much Repetition**: The logic for validating input and updating data was mashed up everywhere.
2. **Hard to Maintain**: Making a change meant hunting through several spots to update the same logic.
3. **Error Prone**: Copy-pasting potatoes increases the risk of mistakes.

---

## 🥔 After the Tater Makeover: Fresh & Reusable Potato Code

### Key Change: Centralize the Logic into a Helper Method

With a little help from our `PotatoHelper`, we've made things smoother than a buttery mashed potato! Here's how we did it.

---

### Step 1: Create the `PotatoHelper` Class

This little helper class handles:
1. **Input Validation**: Checks if your potato name is "Spud" or "Tater".
2. **Data Update**: Dynamically applies an action (`updateAction`) to update your list of potatoes.

Here’s the new mashed-up code:

```csharp
public static class PotatoHelper
{
    /// <summary>
    /// Validates the input and updates the potato list if valid.
    /// </summary>
    /// <typeparam name="T">The type of the model associated with the DataGrid.</typeparam>
    /// <param name="textBox">The TextBox being validated.</param>
    /// <param name="itemsSource">The collection bound to the DataGrid.</param>
    /// <param name="updateAction">The action to perform when updating the data source.</param>
    public static void HandleTextChanged<T>(TextBox textBox, IEnumerable<T> itemsSource, Action<IEnumerable<T>> updateAction)
    {
        if (textBox == null) return;

        string inputText = textBox.Text.Trim();

        // Validate input
        if (inputText == "Spud" || inputText == "Tater")
        {
            // Reset background color to default potato skin color
            textBox.ClearValue(TextBox.BackgroundProperty);

            if (itemsSource != null)
            {
                // Update the potato data source
                updateAction?.Invoke(itemsSource);
            }
        }
        else
        {
            // Invalid input: Mash that background pink!
            textBox.Background = System.Windows.Media.Brushes.LightPink;
        }
    }
}
```

---

### 🥔 What’s So Special About `updateAction`?

#### What Is `Action<IEnumerable<T>>`?

- **`Action<T>`**: A delegate that takes in one parameter and returns no value.
- **`Action<IEnumerable<T>>`**: A special delegate where the parameter is a collection of items (like a list of potatoes!).

#### Why Use `updateAction`?

The `updateAction` allows us to **keep things flexible**. Instead of hardcoding the update logic, we can pass in different update methods depending on what’s needed. Reusable and tasty!

---

### Setting `updateAction`

Here’s how you can use the helper method:

```csharp
private void PotatoTextBox_TextChanged(object sender, TextChangedEventArgs e)
{
    try
    {
        if (sender is TextBox textBox)
        {
            // Get the potato list (yum!)
            var items = PotatoDataGrid.ItemsSource as List<PotatoModel>;

            // Pass the update logic (let’s store these taters in a file)
            PotatoHelper.HandleTextChanged(textBox, items, (updatedItems) =>
            {
                // Serialize and save the potato data to a file
                string json = Newtonsoft.Json.JsonConvert.SerializeObject(updatedItems, Newtonsoft.Json.Formatting.Indented);
                File.WriteAllText("potatoes.json", json);
            });
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Oops! A potato peeler error: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

### 🥔 The Potato Benefits

1. **Flexibility**: You can pass any logic for updating the potato data. It’s all about customizing that potato dish!
2. **Clean Code**: No more spaghetti code with mashed potato logic spread around. The helper method does all the work.
3. **Easy Maintenance**: If you want to tweak how we store potatoes (like moving to a database), just modify the helper method without touching every handler.

---

## 🍟 Before vs After: A Tasty Comparison

### Before Code (Messy Like Leftover Mashed Potatoes):

```csharp
if (inputText == "Spud" || inputText == "Tater")
{
    textBox.ClearValue(TextBox.BackgroundProperty);

    var items = PotatoDataGrid.ItemsSource as List<PotatoModel>;
    if (items != null)
    {
        PotatoViewModel.UpdatePotatoList(items);
    }
}
else
{
    textBox.Background = System.Windows.Media.Brushes.LightPink;
}
```

### After Code (Fresh & Reusable Like a Potato Salad):

```csharp
PotatoHelper.HandleTextChanged(textBox, items, (updatedItems) =>
{
    string json = Newtonsoft.Json.JsonConvert.SerializeObject(updatedItems, Newtonsoft.Json.Formatting.Indented);
    File.WriteAllText("potatoes.json", json);
});
```

---

## 🍠 Conclusion: Clean, Fresh Potatoes for All!

With our trusty `PotatoHelper` and `updateAction` magic, we’ve:
1. **Smashed** repetition.
2. **Baked** a reusable, flexible solution.
3. **Sautéed** error handling into one delicious, maintainable helper.

Now, your potato code will stay fresh and crispy! 🥔🍟
