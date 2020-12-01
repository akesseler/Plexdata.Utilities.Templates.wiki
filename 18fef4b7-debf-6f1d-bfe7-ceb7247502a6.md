# DefaultSerializer.IsProcessable Method 
 

Validates whether a particular property can be processed.

**Namespace:**&nbsp;<a href="2437dae1-57bb-0d69-3b79-a91a3a2daf27">Plexdata.Utilities.Formatting.Helpers</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Templates (in Plexdata.Utilities.Templates.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
private bool IsProcessable(
	PropertyInfo property
)
```


#### Parameters
&nbsp;<dl><dt>property</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank">System.Reflection.PropertyInfo</a><br />The property to be evaluated.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if current property can be processed and false otherwise.

## Remarks

This method validates if a particular property can be processed.

Such a property must have a public and non-static value getter and should be just one of the available scalar types.


## See Also


#### Reference
<a href="cc0a0b42-bd84-3aa8-1865-36f1ab6d3fcf">DefaultSerializer Class</a><br /><a href="2437dae1-57bb-0d69-3b79-a91a3a2daf27">Plexdata.Utilities.Formatting.Helpers Namespace</a><br /><a href="434e4036-4df1-354d-4111-505692edda2a">DefaultSerializer.GetProperties(Type)</a><br />