<html>
<body>
<h1><strong>🥔 PotatoScript's Magical Guide to JSON Data! 🍟✨</strong></h1>
<p>Welcome to <strong>PotatoScript’s Spud-tacular World</strong>, where we treat data like <strong>magical potatoes</strong> 🥔, storing and retrieving them in the most adorable and efficient way possible! Whether you're <strong>storing, updating, or deleting potatoes</strong> (or data, really!), you’ll find it <strong>delightful</strong> and <strong>easy</strong> to manage everything like a pro spud chef. 🍠💖</p>
<hr>
<h2><strong>🥔 What is a JSON File?</strong></h2>
<p>Think of a <strong>JSON file</strong> as a <strong>super-organized potato recipe book</strong> 🥔📖! It’s where we store all our favorite potato recipes, but instead of using paper and ink, we store it <strong>digitally</strong> in a <strong>beautiful format</strong>! This way, our <strong>PotatoScript</strong> program can easily access, update, and delete entries whenever we need them. 🍟✨</p>
<hr>
<h2><strong>🥔 Step 1: Reading Data from a JSON File (Getting Our Potatoes!)</strong></h2>
<h3><strong>Method Name: <code inline="">ReadPotatoDataAsync&lt;T&gt;</code></strong></h3>
<p><strong>(Reads your potato data like a recipe book!)</strong></p>
<p>Here’s how you can read a JSON file and <strong>get back your potatoes</strong> (or data) in a <strong>cute list</strong>! 🍟</p>
<pre><code class="language-csharp">public static async Task&lt;T?&gt; ReadPotatoDataAsync&lt;T&gt;(string potatoPath) where T : class
{
    if (!File.Exists(potatoPath))
        return null; // 🥔 No potatoes? Return nothing!

    try
    {
        using (var stream = new FileStream(potatoPath, FileMode.Open, FileAccess.Read, FileShare.Read))
        using (var reader = new StreamReader(stream, Encoding.UTF8))
        {
            string jsonData = await reader.ReadToEndAsync();
            return JsonConvert.DeserializeObject&lt;T&gt;(jsonData);
        }
    }
    catch (IOException ex)
    {
        System.Diagnostics.Debug.WriteLine($"🥔 Oops! Couldn’t read the potato file: {ex.Message}");
        return null;
    }
}
</code></pre>
<h3><strong>🥔 Example Usage:</strong></h3>
<pre><code class="language-csharp">var myPotatoes = await ReadPotatoDataAsync&lt;List&lt;PotatoData&gt;&gt;("potatoBox.json");
if (myPotatoes != null)
{
    foreach (var potato in myPotatoes)
    {
        Console.WriteLine($"🥔 {potato.Name} is {potato.Type}!");
    }
}
</code></pre>
<hr>
<h2><strong>🥔 Step 2: Deserializing Data from JSON (Turning Raw Potatoes into Delicious Dishes!)</strong></h2>
<h3><strong>Method Name: <code inline="">DeserializePotatoList&lt;T&gt;</code></strong></h3>
<p><strong>(Turning raw JSON into a list of yummy potatoes!)</strong></p>
<p>When you have raw potato data (in JSON form), it’s time to turn it into <strong>actual potato objects</strong> you can work with! 🍠✨</p>
<pre><code class="language-csharp">public static List&lt;T&gt; DeserializePotatoList&lt;T&gt;(string jsonData)
{
    try
    {
        if (string.IsNullOrWhiteSpace(jsonData))
            return new List&lt;T&gt;(); // 🥔 No data? Return an empty potato bag.

        return JsonConvert.DeserializeObject&lt;List&lt;T&gt;&gt;(jsonData) ?? new List&lt;T&gt;();
    }
    catch (JsonException ex)
    {
        System.Diagnostics.Debug.WriteLine($"🥔 Oops! Couldn’t deserialize data: {ex.Message}");
        return new List&lt;T&gt;(); // 🥔 If something went wrong, return an empty list!
    }
}
</code></pre>
<h3><strong>🥔 Example Usage:</strong></h3>
<pre><code class="language-csharp">string potatoJsonData = File.ReadAllText("potatoBox.json");
var potatoes = DeserializePotatoList&lt;PotatoData&gt;(potatoJsonData);

foreach (var potato in potatoes)
{
    Console.WriteLine($"🥔 {potato.Name} is {potato.Type}!");
}
</code></pre>
<hr>
<h2><strong>🥔 Step 3: Adding or Updating Potatoes (Keeping Your Potato Garden Fresh!)</strong></h2>
<h3><strong>Method Name: <code inline="">AddOrUpdatePotato&lt;T&gt;</code></strong></h3>
<p><strong>(Add a new potato or update an old one!)</strong></p>
<p>If you need to <strong>add or update</strong> a potato, this method will check if the potato already exists. If it does, it updates it; if not, it adds it to your potato patch! 🥔✨</p>
<pre><code class="language-csharp">public static async Task AddOrUpdatePotato&lt;T&gt;(string potatoPath, Func&lt;T, bool&gt; matchPotato, T newPotato) where T : class
{
    var potatoList = await ReadPotatoDataAsync&lt;List&lt;T&gt;&gt;(potatoPath) ?? new List&lt;T&gt;();

    var existingPotato = potatoList.FirstOrDefault(matchPotato);
    if (existingPotato != null)
    {
        var index = potatoList.IndexOf(existingPotato);
        potatoList[index] = newPotato;
    }
    else
    {
        potatoList.Add(newPotato);
    }

    await SavePotatoDataAsync(potatoPath, potatoList);
}
</code></pre>
<h3><strong>🥔 Example Usage:</strong></h3>
<pre><code class="language-csharp">await AddOrUpdatePotato(
    "potatoPatch.json",
    potato =&gt; potato.Id == 1,
    new PotatoData { Id = 1, Name = "Spud Deluxe", Type = "Golden" }
);
</code></pre>
<hr>
<h2><strong>🥔 Step 4: Saving Potatoes to a JSON File (Store Your Spud Recipes Forever!)</strong></h2>
<h3><strong>Method Name: <code inline="">SavePotatoDataAsync&lt;T&gt;</code></strong></h3>
<p><strong>(Save your updated potato collection like a proud chef!)</strong></p>
<p>Once you’ve updated or added new potatoes, you need to <strong>save your potato patch</strong> back to the JSON file! 🥔💖</p>
<pre><code class="language-csharp">public static async Task SavePotatoDataAsync&lt;T&gt;(string potatoPath, T data)
{
    if (data == null) return;

    try
    {
        string jsonData = JsonConvert.SerializeObject(data, Formatting.Indented);

        using (var stream = new FileStream(potatoPath, FileMode.Create, FileAccess.Write, FileShare.None))
        using (var writer = new StreamWriter(stream, Encoding.UTF8))
        {
            await writer.WriteAsync(jsonData);
        }
    }
    catch (IOException ex)
    {
        System.Diagnostics.Debug.WriteLine($"🥔 Oops! Couldn’t write to potato file: {ex.Message}");
    }
}
</code></pre>
<h3><strong>🥔 Example Usage:</strong></h3>
<pre><code class="language-csharp">var potatoes = new List&lt;PotatoData&gt;
{
    new PotatoData { Id = 1, Name = "Crispy Fry", Type = "French" }
};

await SavePotatoDataAsync("potatoPatch.json", potatoes);
</code></pre>
<hr>
<h2><strong>🥔 Step 5: Removing Potatoes (When You No Longer Need Those Taters!)</strong></h2>
<h3><strong>Method Name: <code inline="">RemovePotato&lt;T&gt;</code></strong></h3>
<p><strong>(Remove a potato if it’s no longer needed!)</strong></p>
<p>Sometimes, you might want to <strong>remove a potato</strong> from your patch. This method finds the potato by its <strong>ID</strong> and removes it. 🍟💔</p>
<pre><code class="language-csharp">public static void RemovePotato&lt;T&gt;(long potatoId, string potatoPath) where T : class, IHasId
{
    if (string.IsNullOrWhiteSpace(potatoPath) || !File.Exists(potatoPath))
        return;

    try
    {
        List&lt;T&gt; potatoList;

        using (var reader = new StreamReader(potatoPath))
        {
            string jsonData = reader.ReadToEnd();
            if (string.IsNullOrWhiteSpace(jsonData)) return;

            potatoList = JsonConvert.DeserializeObject&lt;List&lt;T&gt;&gt;(jsonData) ?? new List&lt;T&gt;();
        }

        var potatoToRemove = potatoList.FirstOrDefault(x =&gt; x.Id == potatoId);
        if (potatoToRemove != null)
        {
            potatoList.Remove(potatoToRemove);

            using (var writer = new StreamWriter(potatoPath, false, Encoding.UTF8))
            {
                writer.Write(JsonConvert.SerializeObject(potatoList, Formatting.Indented));
            }
        }
    }
    catch (JsonException ex)
    {
        throw new InvalidOperationException($"🥔 Couldn’t read or parse potato file: {potatoPath}", ex);
    }
    catch (IOException ex)
    {
        throw new InvalidOperationException($"🥔 File access error: {potatoPath}", ex);
    }
}
</code></pre>
<h3><strong>🥔 Example Usage:</strong></h3>
<pre><code class="language-csharp">RemovePotato&lt;PotatoData&gt;(1, "potatoPatch.json");
</code></pre>
<hr>
<h1><strong>🥔 Summary of Our Potato Methods!</strong></h1>

🥔 PotatoScript Method | 📖 What It Does?
-- | --
ReadPotatoDataAsync<T> | Reads potato data from a JSON file 🍟
DeserializePotatoList<T> | Turns raw potato data into a list of potato objects 🍠✨
AddOrUpdatePotato<T> | Adds or updates a potato in the patch 🍠
SavePotatoDataAsync<T> | Saves the updated potato patch to a JSON file 🍟📖
RemovePotato<T> | Removes a potato from the patch 🍠💔


<hr>
<h1>🎀 <strong>Final Thoughts from PotatoScript! 🥔✨</strong></h1>
<p>Now you can manage all your <strong>spud-tacular data</strong> in the cutest, most <strong>organized potato patch</strong> ever! 🥔💖 Whether it's reading, updating, or deleting potatoes, you have everything you need to **keep your</p></body></html><!--EndFragment-->
</body>
</html>