## 🔒 Spudtacular Login 🍠

**Content:**

Secure your spud farm with login/logout! 🍠

Welcome to the world of spudtacular logins! 🍟 In this tutorial, we’re going to show you how to set up a basic login and authentication system for your WPF application. Whether you're securing your potato farm 🍠 or any other precious spud data, this guide will help you implement a login system that’s both simple and effective. Let’s dig in!

---

### **Step 1: Designing the Login UI 🍟**

The first step is to create the user interface (UI) for the login page. We’ll need a `TextBox` for the username, a `PasswordBox` for the password, and a `Button` to submit the login information.

Here’s a simple layout in XAML:

```xml
<Window x:Class="PotatoFarmApp.LoginWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Potato Farm Login" Height="250" Width="400">

    <StackPanel VerticalAlignment="Center" HorizontalAlignment="Center" Spacing="15">
        <!-- Username Field -->
        <TextBox x:Name="Username" Width="200" Height="30" Margin="10" PlaceholderText="Enter Username" />

        <!-- Password Field -->
        <PasswordBox x:Name="Password" Width="200" Height="30" Margin="10" PlaceholderText="Enter Password" />

        <!-- Login Button -->
        <Button Content="Login" Width="200" Height="40" Click="Login_Click" />
    </StackPanel>

</Window>
```

**Potato Vibe:**
- 🍠 **`TextBox`**: For entering your spud-tacular username.
- 🥔 **`PasswordBox`**: A special box to securely enter your password (the text will be masked).
- 🌟 **`Button`**: The login button that, when clicked, will validate your username and password.

---

### **Step 2: Writing the Login Logic 🥔**

Now let’s write the logic behind the login button. This will check if the entered username and password match the correct credentials.

Here’s the C# code for authentication:

```csharp
private void Login_Click(object sender, RoutedEventArgs e)
{
    // Predefined login credentials (can be replaced with a database or other methods)
    string validUsername = "spudAdmin";
    string validPassword = "potato123";

    // Check if entered credentials match
    if (Username.Text == validUsername && Password.Password == validPassword)
    {
        // If valid, show a welcome message and close the login window
        MessageBox.Show("Welcome to the Potato Farm! 🍠");
        this.Close(); // Close the login window (can navigate to the main window)
    }
    else
    {
        // If invalid, show an error message
        MessageBox.Show("Invalid login! 🥔", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

**Potato Vibe:**
- 🍠 **`Username.Text`** and **`Password.Password`**: Access the text from the `TextBox` and `PasswordBox` controls, respectively.
- 🥔 **`if` condition**: If the username and password match the predefined ones (`"spudAdmin"` and `"potato123"`), the user is authenticated and welcomed with a message.
- 🌟 **`MessageBox.Show`**: Displays a message to the user, either a welcome message or an error message.
- 🍟 **`this.Close()`**: Closes the login window and could navigate to the main window of the application.

---

### **Step 3: Handling Failed Login Attempts 🍠**

It's a good idea to prevent repeated failed login attempts. You can limit the number of failed login attempts and lock the user out after a certain number of incorrect tries.

Here’s how to add that functionality:

```csharp
private int failedAttempts = 0; // Track failed attempts

private void Login_Click(object sender, RoutedEventArgs e)
{
    string validUsername = "spudAdmin";
    string validPassword = "potato123";

    // Check if entered credentials match
    if (Username.Text == validUsername && Password.Password == validPassword)
    {
        MessageBox.Show("Welcome to the Potato Farm! 🍠");
        this.Close(); // Close login window
    }
    else
    {
        failedAttempts++;

        if (failedAttempts >= 3)
        {
            MessageBox.Show("Too many failed attempts! Please try again later.", "Login Locked", MessageBoxButton.OK, MessageBoxImage.Warning);
            this.Close(); // Close the login window after too many failed attempts
        }
        else
        {
            MessageBox.Show($"Invalid login! You have {3 - failedAttempts} attempts left.", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
        }
    }
}
```

**Potato Vibe:**
- 🍠 **`failedAttempts`**: A counter to keep track of the number of failed login attempts.
- 🥔 **`if (failedAttempts >= 3)`**: After 3 failed attempts, the system locks the user out, showing a warning message and closing the window.
- 🌟 **`MessageBox.Show`**: Displays the remaining number of attempts or a warning when the limit is reached.

---

### **Step 4: Using a Database for Authentication 🍠**

For a more advanced approach, you can authenticate users using a database (like SQLite). Here’s how you can modify the logic to query the database:

```csharp
private void Login_Click(object sender, RoutedEventArgs e)
{
    using (var conn = new SQLiteConnection("Data Source=users.db"))
    {
        conn.Open();
        var cmd = new SQLiteCommand("SELECT * FROM Users WHERE Username = @Username AND Password = @Password", conn);
        cmd.Parameters.AddWithValue("@Username", Username.Text);
        cmd.Parameters.AddWithValue("@Password", Password.Password);

        using (var reader = cmd.ExecuteReader())
        {
            if (reader.Read())
            {
                MessageBox.Show("Welcome to the Potato Farm! 🍠");
                this.Close(); // Close login window
            }
            else
            {
                MessageBox.Show("Invalid login! 🥔", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
    }
}
```

**Potato Vibe:**
- 🍠 **`SQLiteConnection`**: Connects to an SQLite database.
- 🥔 **`cmd.Parameters.AddWithValue`**: Adds the username and password securely to the query.
- 🌟 **`ExecuteReader()`**: Executes the query and checks if there’s a matching user in the database.

---

### **Step 5: Implementing Logout 🍠**

Add a `Logout` button to log out users and return them to the login screen.

Here’s an example:

```xml
<Button Content="Logout" Click="Logout_Click" />
```

```csharp
private void Logout_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("You have successfully logged out! 🍠");
    // Optionally, navigate back to the login screen
    this.Close(); // Close the main window (or navigate to login screen)
}
```

**Potato Vibe:**
- 🍠 **`MessageBox.Show`**: Confirms that the user has successfully logged out.
- 🌟 **`this.Close()`**: Closes the current window. If you have a main window, you can reopen the login window here.

---

### **Step 6: Keeping Track of User Sessions 🥔**

For more advanced features, track user sessions (like the current logged-in user) using static variables.

```csharp
public static class SessionManager
{
    public static string CurrentUser { get; set; }
}

private void Login_Click(object sender, RoutedEventArgs e)
{
    if (Username.Text == "spudAdmin" && Password.Password == "potato123")
    {
        SessionManager.CurrentUser = Username.Text; // Store the current user
        MessageBox.Show($"Welcome to the Potato Farm, {SessionManager.CurrentUser}! 🍠");
    }
}
```

**Potato Vibe:**
- 🍠 **`SessionManager.CurrentUser`**: Stores the current logged-in user.
- 🌟 **`MessageBox.Show`**: Displays a personalized welcome message for the logged-in user.

---

### **Conclusion 🥔**

And there you have it—your very own spudtacular login and authentication system for WPF! 🍟 Whether you're securing your potato farm 🍠 or any other important data, this guide gives you the foundation to build a safe and user-friendly login page. You can expand this with a database, session management, or even integrate with external services like OAuth. Stay secure and enjoy your spudtacular journey! 🌟🍠🍟