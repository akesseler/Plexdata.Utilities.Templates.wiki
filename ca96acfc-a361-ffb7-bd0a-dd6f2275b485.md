# ArgumentRelations.Item Property (Int32)
 

Gets the object at given index.

**Namespace:**&nbsp;<a href="1552294a-baf8-13d6-515e-dbd02445c9e6">Plexdata.Utilities.Formatting.Entities</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Templates (in Plexdata.Utilities.Templates.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public Object this[
	int index
] { get; }
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The index to get an object for.</dd></dl>

#### Property Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a><br />The returned value might be `null` for two reasons; as first, the index is actually out of range and secondly, the object at index is really `null`.

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a><br />The object at index or `null`.

#### Implements
<a href="d9e7c8e4-3638-eb22-6228-b51b52099f55">IArgumentRelations.Item(Int32)</a><br />

## Remarks

This property gets the object at given index. A value of `null` is returned if the index is out of range.

It shouldn't be necessary to validate an index beforehand, because of an exception is not thrown if an index is out of range.


## See Also


#### Reference
<a href="e1858602-e094-eeaa-1019-297665f2fe0f">ArgumentRelations Class</a><br /><a href="57b378b9-f2c0-d648-18bf-1cce1b0ed680">Item Overload</a><br /><a href="1552294a-baf8-13d6-515e-dbd02445c9e6">Plexdata.Utilities.Formatting.Entities Namespace</a><br /><a href="b3065833-41f3-38b1-1d15-8da07a5148c8">ArgumentRelations.Item(String)</a><br />