```C#
  public class ProductsController : ODataControllerBase<Product>
  {
    public ProductsController(IRepository<Product> repository) 
      : base(repository)
    {
    }

    protected override IQueryable<Product> OnGetAll(ODataQueryOptions<Product> queryOptions)
    {
      return base.OnGetAll(queryOptions);
    }

    protected override Task<int> OnPost(Product entity)
    {
      return base.OnPost(entity);
    }

    protected override Task<int> OnPut(Product entity)
    {
      return base.OnPut(entity);
    }

    protected override Task<int> OnDelete(int key)
    {
      return base.OnDelete(key);
    }

    protected override dynamic TryGetDbSet(Type entityType)
    {
      return base.TryGetDbSet(entityType);
    }

    protected override Task<IActionResult> OnCreateRef(string navigationProperty, Uri link)
    {
      return base.OnCreateRef(navigationProperty, link);
    }

    protected override Task<IActionResult> OnDeleteRef(string navigationProperty)
    {
      return base.OnDeleteRef(navigationProperty);
    }
  }
```