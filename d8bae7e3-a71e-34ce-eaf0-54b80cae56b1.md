# TemplateWeaver.WeaveByLabel Method 
 

Creates the formatted output by label.

**Namespace:**&nbsp;<a href="2437dae1-57bb-0d69-3b79-a91a3a2daf27">Plexdata.Utilities.Formatting.Helpers</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Templates (in Plexdata.Utilities.Templates.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
private static void WeaveByLabel(
	this IEnumerable<BaseToken> tokens,
	Options options,
	StringBuilder output,
	Object[] arguments
)
```


#### Parameters
&nbsp;<dl><dt>tokens</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="de232555-6a00-4563-60e9-1ad804ea72b2">BaseToken</a>)<br />The tokens to be assembled.</dd><dt>options</dt><dd>Type: <a href="efc2bc7c-cacc-6410-46d5-78e7d31f0cae">Plexdata.Utilities.Formatting.Options</a><br />The options to be used.</dd><dt>output</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.text.stringbuilder" target="_blank">System.Text.StringBuilder</a><br />The output where to put the results.</dd><dt>arguments</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a>[]<br />The list of arguments to be processed.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">IEnumerable</a>(<a href="de232555-6a00-4563-60e9-1ad804ea72b2">BaseToken</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Remarks
This method reassembles all *tokens* and inserts all arguments by left-to-right order.

## See Also


#### Reference
<a href="b00c9114-871b-d886-bb87-b84e0ed158e9">TemplateWeaver Class</a><br /><a href="2437dae1-57bb-0d69-3b79-a91a3a2daf27">Plexdata.Utilities.Formatting.Helpers Namespace</a><br />