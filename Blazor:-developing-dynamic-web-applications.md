# Tutorial: Build web applications with Blazor
Learn how to build your first web application with the Blazor web user-interface framework. [Start](https://learn.microsoft.com/en-us/training/paths/build-web-apps-with-blazor/?view=aspnetcore-6.0)

# Blazor documentation
This article explains how to create and use Razor components in Blazor apps, including guidance on Razor syntax, component naming, namespaces, and component parameters. [Start](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/?view=aspnetcore-6.0)

# Blazor: setting your culture in your program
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