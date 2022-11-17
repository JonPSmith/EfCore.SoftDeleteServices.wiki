One of the important features of the Soft Delete services is they can handle Query Filters that have multiple filters. For instance, if you wanted to add soft delete to a application which was using a multi-tenant system too. One of my client’s application needed BOTH of these at the same time, which is doable but was a bit complex. While the soft delete filter is very important its also critical that at the multi-tenant part isn’t forgotten when using `IgnoreQueryFilters` method to access the soft deleted entities.    

One of the reasons for building this library was to handle applications where you want soft delete and multi-tenancy filtering. And the solution only needs you to add one line to the Soft Delete configuration – see lines 9 and 10 in the code below

One of the reasons for building this library was to handle applications where you want soft delete and multi-tenancy filtering. And the solution only needs you to add one line to the Soft Delete configuration – see lines 9 and 10 in the code below

```c#
public class ConfigSoftDeleteWithUserId : 
    SingleSoftDeleteConfiguration<ISingleSoftDelete>
{
    public ConfigSoftDeleteWithUserId(SingleSoftDelDbContext context)
        : base(context)
    {
        GetSoftDeleteValue = entity => entity.SoftDeleted;
        SetSoftDeleteValue = (entity, value) => { entity.SoftDeleted = value; };
        OtherFilters.Add(typeof(IUserId), 
            entity => ((IUserId)entity).UserId == context.UserId);
    }
}
```

The `OtherFilters.Add` method allows you to define one or more extra filter parts, and when it filters for the `GetSoftDeletedEntrie`s method, or the Reset/HardDelete methods it makes sure these ‘Other Filters’ are applied.

## Important extra features

I have tried to design this to be as useful as possible, and here are some things to be aware of

- The `OtherFilters.Add` is only added if the entity has that interface. This allows you to use this soft delete configuration/service on every entity that has the `ISingleSoftDelete` interface, even if it doesn't have the `IUserId`.  
*NOTE: that's important as one limitation is you can't have multiple configurations with the same interface.*
- You can add multiple `OtherFilters.Add` extra filters. Not likely that you would need that, but its there.

