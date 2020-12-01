# Template.Format Method (IFormatProvider, IArgumentSerializer, IArgumentRelations, String, Object[])
 

Formats the list of *arguments* into the *format* string using given format *provider* as well as given argument *serializer*.

**Namespace:**&nbsp;<a href="a5aeff62-2da1-f17b-3024-95a560c1f71e">Plexdata.Utilities.Formatting</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Templates (in Plexdata.Utilities.Templates.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static string Format(
	IFormatProvider provider,
	IArgumentSerializer serializer,
	out IArgumentRelations relations,
	string format,
	params Object[] arguments
)
```


#### Parameters
&nbsp;<dl><dt>provider</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.iformatprovider" target="_blank">System.IFormatProvider</a><br />An instance of a <a href="https://docs.microsoft.com/dotnet/api/system.iformatprovider" target="_blank">IFormatProvider</a> derived class used the to perform culture-specific formatting.</dd><dt>serializer</dt><dd>Type: <a href="02dda5ed-5b70-e8a3-2940-6a3016994c90">Plexdata.Utilities.Formatting.Interfaces.IArgumentSerializer</a><br />An instance of a <a href="02dda5ed-5b70-e8a3-2940-6a3016994c90">IArgumentSerializer</a> derived class used the to perform any kind of serialization for custom types.</dd><dt>relations</dt><dd>Type: <a href="a6a6917c-4b33-1568-f37d-8cd922af8205">Plexdata.Utilities.Formatting.Interfaces.IArgumentRelations</a><br />When this method returns, this parameter contains a list of Label-Value relations consisting of the labels taken from *format* and the *arguments* as their values.</dd><dt>format</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />A string containing formatting instructions, either for index-based formatting, like `"{0}, {1}, ..."`, or for template-based formatting, like `"{name1}, {name2}, ..."`).</dd><dt>arguments</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a>[]<br />The optional list of arguments to be used.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />A copy of *format* with the format elements replaced by the string representation of the corresponding objects in *arguments*.

## Remarks
This method formats the list of *arguments* into the *format* string using given format *provider* as well as given argument *serializer*.

## See Also


#### Reference
<a href="ae1e028b-269c-db33-11ee-55ae634dde66">Template Class</a><br /><a href="eac5fd16-bf9d-e61e-41eb-2ee41c4cd899">Format Overload</a><br /><a href="a5aeff62-2da1-f17b-3024-95a560c1f71e">Plexdata.Utilities.Formatting Namespace</a><br /><a href="18a28d6d-3895-0f32-05bc-bbe9e28206d3">Template.Format(String, Object[])</a><br /><a href="f9216d84-17b3-2fa6-9b71-0f0f1a6f46f8">Template.Format(IFormatProvider, String, Object[])</a><br /><a href="a73812dd-b140-6b3d-fc5d-797c4e7d26c0">Template.Format(IArgumentSerializer, String, Object[])</a><br /><a href="7775ac84-1585-49f3-9626-1e34b510774b">Template.Format(Options, String, Object[])</a><br />