## **Title:** 🛢️ Potato Database Magic 🥔

### **Content:**

Welcome to the **PotatoScript Database Guide**! 🍠 This tutorial will walk you through how to **store, retrieve**, and **manage** your data using **SQLite** in a **WPF** application. Let’s dive into the world of databases, just like a perfectly mashed potato!

---

### **Step 1: Setting Up SQLite**

1. **Install SQLite NuGet Package**  
   Open your project in Visual Studio and install the SQLite library:  
   - Go to **Tools > NuGet Package Manager > Manage NuGet Packages for Solution**.  
   - Search for `System.Data.SQLite`.  
   - Install it for your project.

2. **Add a Reference**  
   Ensure your project references `System.Data.SQLite`.  

3. **Create a Database File**  
   - Create a file named `potato.db` using SQLite tools or through code.  
   - Place it in your project directory to keep things neat and tidy.

---

### **Step 2: Connecting to the Database**

Now, let’s **connect** to the database and ensure everything is working smoothly.

```csharp
using System.Data.SQLite;

string connectionString = "Data Source=potato.db;Version=3;";

using (var connection = new SQLiteConnection(connectionString))
{
    connection.Open();
    Console.WriteLine("Database connected successfully!");
}
```

---

### **Step 3: Creating a Table for Data**

Next, we will create a table to store all the necessary data. A simple table to keep our potatoes organized!

```csharp
using (var connection = new SQLiteConnection(connectionString))
{
    connection.Open();
    string createTableQuery = @"
        CREATE TABLE IF NOT EXISTS Potatoes (
            Id INTEGER PRIMARY KEY AUTOINCREMENT,
            Type TEXT NOT NULL,
            Size INTEGER NOT NULL,
            HarvestDate TEXT NOT NULL
        );
    ";

    using (var command = new SQLiteCommand(createTableQuery, connection))
    {
        command.ExecuteNonQuery();
        Console.WriteLine("Potato table is ready!");
    }
}
```

---

### **Step 4: Adding Potatoes to the Database**

Let’s **insert** some potato data into the table. This will help us get started with our database.

```csharp
using (var connection = new SQLiteConnection(connectionString))
{
    connection.Open();
    string insertQuery = @"
        INSERT INTO Potatoes (Type, Size, HarvestDate)
        VALUES (@Type, @Size, @HarvestDate);
    ";

    using (var command = new SQLiteCommand(insertQuery, connection))
    {
        command.Parameters.AddWithValue("@Type", "Russet");
        command.Parameters.AddWithValue("@Size", 5);
        command.Parameters.AddWithValue("@HarvestDate", "2024-11-01");
        command.ExecuteNonQuery();
        Console.WriteLine("Potato added!");
    }
}
```

---

### **Step 5: Reading Potatoes from the Database**

Now, let’s **retrieve** the stored potato data and display it in the console. This is where we can see how our potatoes grow!

```csharp
using (var connection = new SQLiteConnection(connectionString))
{
    connection.Open();
    string selectQuery = "SELECT * FROM Potatoes";

    using (var command = new SQLiteCommand(selectQuery, connection))
    using (var reader = command.ExecuteReader())
    {
        while (reader.Read())
        {
            Console.WriteLine($"Id: {reader["Id"]}, Type: {reader["Type"]}, Size: {reader["Size"]}, Harvest Date: {reader["HarvestDate"]}");
        }
    }
}
```

---

### **Step 6: Updating Potato Data**

Let’s **update** the size of a potato. This is where we adjust and refine the data!

```csharp
using (var connection = new SQLiteConnection(connectionString))
{
    connection.Open();
    string updateQuery = @"
        UPDATE Potatoes
        SET Size = @Size
        WHERE Type = @Type;
    ";

    using (var command = new SQLiteCommand(updateQuery, connection))
    {
        command.Parameters.AddWithValue("@Size", 6);
        command.Parameters.AddWithValue("@Type", "Russet");
        command.ExecuteNonQuery();
        Console.WriteLine("Potato size updated!");
    }
}
```

---

### **Step 7: Deleting Potato Data**

Sometimes we need to **delete** unnecessary potatoes. Here’s how you do that:

```csharp
using (var connection = new SQLiteConnection(connectionString))
{
    connection.Open();
    string deleteQuery = "DELETE FROM Potatoes WHERE Type = @Type";

    using (var command = new SQLiteCommand(deleteQuery, connection))
    {
        command.Parameters.AddWithValue("@Type", "Russet");
        command.ExecuteNonQuery();
        Console.WriteLine("Potato removed!");
    }
}
```

---

### **Step 8: Displaying Data in a WPF DataGrid**

To display our potato data in the app, we’ll use a `DataGrid`. Here’s how to set it up and bind the data.

```xml
<DataGrid x:Name="PotatoDataGrid" AutoGenerateColumns="True" />
```

To populate it with data, we’ll use the following code in the `MainWindow.xaml.cs`:

```csharp
using System.Collections.ObjectModel;

public ObservableCollection<Potato> Potatoes { get; set; }

public MainWindow()
{
    InitializeComponent();
    LoadPotatoData();
}

public void LoadPotatoData()
{
    Potatoes = new ObservableCollection<Potato>();

    using (var connection = new SQLiteConnection(connectionString))
    {
        connection.Open();
        string selectQuery = "SELECT * FROM Potatoes";

        using (var command = new SQLiteCommand(selectQuery, connection))
        using (var reader = command.ExecuteReader())
        {
            while (reader.Read())
            {
                Potatoes.Add(new Potato
                {
                    Id = Convert.ToInt32(reader["Id"]),
                    Type = reader["Type"].ToString(),
                    Size = Convert.ToInt32(reader["Size"]),
                    HarvestDate = reader["HarvestDate"].ToString()
                });
            }
        }
    }

    PotatoDataGrid.ItemsSource = Potatoes;
}
```

---

### **Step 9: Best Practices**

1. **Use Parameterized Queries**: Always sanitize your inputs to avoid SQL injection.
2. **Exception Handling**: Make sure your application doesn’t crash by properly handling exceptions.
3. **Asynchronous Database Operations**: Keep your UI responsive by performing database operations asynchronously.

---

### **Bonus: App Deployment**

Package your **PotatoScript** application for easy deployment. Make sure it’s **ready for the world to enjoy**!

---

### **Conclusion**

With this guide, you can now easily manage potato data using **SQLite** in a professional and simple way. Keep things organized, just like a perfectly harvested batch of potatoes! 🍠