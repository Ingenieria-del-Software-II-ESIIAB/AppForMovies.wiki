Blazor: setting your culture in your program
Include these sentences in your program for formatting your dates:


```
app.Use(async (context, next) =>
{
    var culture = CultureInfo.CurrentCulture.Clone() as CultureInfo; // Set user culture here
    //culture=CultureInfo.GetCultureInfo("es-ES");  //if you just want to set the spanish culture

    culture.DateTimeFormat.ShortDatePattern = "dd-yyyy-mm";
    
    CultureInfo.CurrentCulture = culture;
    CultureInfo.CurrentUICulture = culture;

    // Call the next delegate/middleware in the pipeline
    await next();
});
```
Remember, this applies only to the text shown in the webpage, if you want to change how the controls work, then you must configure the settings of your browser.