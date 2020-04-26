Plumbing code for OData web services. Please help out the community by sharing your suggestions and code improvements:

```C#
  public class Program
  {
    public static async Task Main(string[] args)
    {
      var startupSettings = new ODataStartupConfig
      {
        ConfigureServices = services =>
        {
          services.AddHostedService<SqlTableDependencyProviderHostedService>();
        }
      };

      await new ODataHost<StartupBaseWithOData>().RunAsync(args, startupSettings);
    }
```
Additional OData serve configuration options:

```C#
    private static ODataStartupConfig ODataStartupConfigExample()
    {
      var configuration = new ConfigurationBuilder()
        .AddEnvironmentVariables()
        .Build();

      //all settings are optional
      var startupSettings = new ODataStartupConfig
      {
        ConfigureServices = services => { services.AddHostedService<SqlTableDependencyProviderHostedService>(); },
        Urls = new[] { @"https://localhost:32778/" },
        Configuration = configuration
      };

      return startupSettings;
    }
  }
```

How to call not configured webHostBuilder extensions:

```C#
  public class ODataHostExample : ODataHost<StartupBaseWithOData>
  {
    protected override void OnConfigureWebHostBuilder(IWebHostBuilder webHostBuilder)
    {
      webHostBuilder.CustomExtension();
    }
  }
```

Calling of webHostBuilder.Build inside OnConfigureWebHostBuilder is not recommended. ODataHost.Run will call it as the final step instead of you. 

### Work in progress:
ODataControllerBase<TEntity> for OData CRUD operations