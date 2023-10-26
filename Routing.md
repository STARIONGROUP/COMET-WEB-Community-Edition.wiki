On navigation, some verification are made to allow or not the navigation. 

To access a page, it is required that an _Application_ has been registered for the specific URL and that this _Application_ is not _Disabled_.

Example: Create _Applications_ static class
```csharp
/// <summary>
/// Provides all available application contained into the current web application
/// </summary>
public static class Applications
{
    /// <summary>
    /// List of <see cref="Application" /> 
    /// </summary>
    public static List<Application> ExistingApplications => new()
    {
        new Application
        {
            Name = "Page A",
            Url = "AnURL"
        }
    }
}
```

Inside the _Program.cs_, when registering the Common library:

```csharp
 builder.Services.RegisterCommonLibrary(options =>
            {
                options.Applications = Applications.ExistingApplications;
            }
```

With that setup, navigating to _AnURL_ is allowed