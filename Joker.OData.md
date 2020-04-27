Plumbing code for OData web services. Please help out the community by sharing your suggestions and code improvements:

`Install-Package Joker.OData -Version 0.9.0`

### ODataHost:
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
Additional OData server configuration options:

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

# ODataStartup:
```C#
  public class StartupBaseWithOData : ODataStartup
  {
    public StartupBaseWithOData(IWebHostEnvironment env) 
      : base(env)
    {
    }

    protected override ODataModelBuilder OnCreateEdmModel(ODataModelBuilder oDataModelBuilder)
    {
      oDataModelBuilder.Namespace = "Example";

      oDataModelBuilder.EntitySet<Product>("Products");
      oDataModelBuilder.AddPluralizedEntitySet<Product>();

      return oDataModelBuilder;
    }

    private void ConfigureNLog()
    {
      var config = new LoggingConfiguration();

      // Targets where to log to: File and Console
      var logfile = new FileTarget("logfile") { FileName = "logs.txt" };
      var logconsole = new ConsoleTarget("logconsole");

      // Rules for mapping loggers to targets            
      config.AddRule(LogLevel.Info, LogLevel.Fatal, logconsole);
      config.AddRule(LogLevel.Debug, LogLevel.Fatal, logfile);

      LogManager.Configuration = config;
    }

    protected override void OnConfigureServices(IServiceCollection services)
    {
      ConfigureNLog();
    }
    
    protected override void RegisterTypes(ContainerBuilder builder)
    {
      ContainerBuilder.RegisterModule(new ProductsAutofacModule());

      ContainerBuilder.RegisterType<ProductsConfigurationProvider>()
        .As<IProductsConfigurationProvider>()
        .SingleInstance();

      ContainerBuilder.RegisterType<SchedulersFactory>().As<ISchedulersFactory>()
        .SingleInstance();
    }
  }
```

### Work in progress (release 1.0):
`ODataControllerBase<TEntity>` for OData CRUD operations. You can intercept all CRUD operations see delete entity example below.
```C#
  public class ProductsController : ODataControllerBase<Product>
  {
    public ProductsController(IRepository<Product> repository)
      : base(repository)
    {
    }

    protected override Task<int> OnDelete(int key)
    {
      //intercept delete entity example
      return base.OnDelete(key);
    }
  }
```

[Code Samples](https://github.com/tomasfabian/SqlTableDependency.Extensions/tree/master/Samples/OData/SelfHostedODataService)
