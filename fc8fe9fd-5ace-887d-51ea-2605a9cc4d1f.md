# ArgumentExtension.ExpandArguments Method 
 

Tries to expand every sub-array contained in *arguments*.

**Namespace:**&nbsp;<a href="2e69b9da-405f-bbe2-438e-7c798997d4c1">Plexdata.Utilities.Formatting.Extensions</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Templates (in Plexdata.Utilities.Templates.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static Object[] ExpandArguments(
	this Object[] arguments
)
```


#### Parameters
&nbsp;<dl><dt>arguments</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a>[]<br />The source array to be expanded.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">Object</a>[]<br />An expanded array of objects or an empty array if parameter *arguments* does not contain any item.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Remarks
This method tries to expand every sub-array contained in *arguments*.

## Examples

Here are some examples of what kind of input will be expanded to <em>results</em>.
&nbsp;<ul><li>Something like <em>empty</em> is expanded to `[]`.</li><li>Something like `null` is expanded to `[null]`.</li><li>Something like `null, null` is expanded to `[null, null]`.</li><li>Something like `1, "arg", false` is expanded to `[1, "arg", false]`.</li><li>Something like `new[] { 1, 2, 3 }` is expanded to `[1, 2, 3]`.</li><li>Something like `new[] { "arg1", "arg2" }` is expanded to `["arg1", "arg2"]`.</li><li>Something like `true, new[] { "arg1", "arg2" }` is expanded to `[true, arg1", "arg2]`.</li><li>Something like `42, new[] { "arg1", "arg2" }, true, new[] { 1, 2 }, "arg3"` is expanded to `[42, "arg1", "arg2", true, 1, 2, "arg3"]`.</li></ul>

## See Also


#### Reference
<a href="c7b0aebe-cccf-3a31-4438-cc33ab4eb60c">ArgumentExtension Class</a><br /><a href="2e69b9da-405f-bbe2-438e-7c798997d4c1">Plexdata.Utilities.Formatting.Extensions Namespace</a><br /><a href="131b768f-b8e9-c156-fd11-40025655a2bb">ArgumentExtension.CanExpand(Object)</a><br />