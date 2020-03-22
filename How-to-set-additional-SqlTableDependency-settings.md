You can set the following additional settings by overriding SqlTableDependencyProvider<T>.OnCreateSettings:

```C#
    protected override SqlTableDependencySettings<TEntity> OnCreateSettings()
    {
      var settings =  base.OnCreateSettings();

      settings.SchemaName = "dbo";
      settings.UpdateOf = null;
      settings.Filter = null;
      settings.NotifyOn = DmlTriggerType.All;
      settings.ExecuteUserPermissionCheck = true;
      settings.IncludeOldValues = false;

      return settings;
    }
```