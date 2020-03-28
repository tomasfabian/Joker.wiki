# Joker.MVVM
Reactive view models for data changes

## Install:
https://www.nuget.org/packages/Joker.MVVM/

Install-Package Joker.MVVM -Version 1.0.0-alpha

Or
```Xml
<PackageReference Include="Joker.MVVM" Version="1.0.0-alpha" />
```

## Example (C#/Xaml):
```C#
using var reactiveProductsViewModel = 
   new ReactiveProductsViewModel(new SampleDbContext(connectionString), new ReactiveData<Product>(), new WpfSchedulersFactory());

reactiveProductsViewModel.SubscribeToDataChanges();
```

```Xaml
    <BusyIndicator IsBusy="{Binding IsLoading}" Content="Loading">
      <ListBox ItemsSource="{Binding Items}" SelectedItem="{Binding SelectedItem}">
        <ListBox.ItemTemplate>
          <DataTemplate>
            <TextBlock Text="{Binding Name}"></TextBlock>
          </DataTemplate>
        </ListBox.ItemTemplate>
      </ListBox>
    </BusyIndicator>
```
```C#
  public class ReactiveProductsViewModel : ReactiveListViewModel<Product, ProductViewModel>
  {
    private readonly ISampleDbContext sampleDbContext;
    private readonly IWpfSchedulersFactory schedulersFactory;

    public ReactiveProductsViewModel(
      ISampleDbContext sampleDbContext,
      IReactive<Product> reactive,
      IWpfSchedulersFactory schedulersFactory)
      : base(reactive, schedulersFactory)
    {
      this.sampleDbContext = sampleDbContext ?? throw new ArgumentNullException(nameof(sampleDbContext));
      this.schedulersFactory = schedulersFactory ?? throw new ArgumentNullException(nameof(schedulersFactory));

      Comparer = new GenericEqualityComparer<DomainEntity>((x, y) => x.Id == y.Id);
    }

    protected override IScheduler DispatcherScheduler => schedulersFactory.Dispatcher;

    protected override IEnumerable<Product> Query => sampleDbContext.Products.ToList();

    protected override IEqualityComparer<Product> Comparer { get; }

    protected override ProductViewModel CreateViewModel(Product model)
    {
      return new ProductViewModel(model);
    }
  }

```