There have been reports about using Jikan.Net with Winforms. For example, a code below should be executed during loading Form:

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    IJikan jikan = new Jikan();

    var animeTest = jikan.GetAnimeAsync(1).Result;

    this.label1.Text = animeTest.Title;
}
```

But for some reason, the IDE just hangs and no form is loaded... No error or warning either.

The catch is, Winforms is not so great with async methods, even when you use `.Result` to get data from Jikan.Net requests. The solution is to use async methods for Winforms events.

Changed code:

```csharp
private async void Form1_Load(object sender, EventArgs e)
{
    IJikan jikan = new Jikan();

    var animeTest = await jikan.GetAnimeAsync(1);

    this.label1.Text = animeTest.Title;
}
```

Our label in form will now display "Cowboy Bebop" shortly after loading.


Very similar case has been reported for .NET MAUI platform