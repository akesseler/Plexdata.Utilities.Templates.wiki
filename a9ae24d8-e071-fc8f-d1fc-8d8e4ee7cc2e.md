# BaseToken.ToLabel Method 
 

Converts the symbol into a label, if possible, and returns it.

**Namespace:**&nbsp;<a href="1552294a-baf8-13d6-515e-dbd02445c9e6">Plexdata.Utilities.Formatting.Entities</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Templates (in Plexdata.Utilities.Templates.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public abstract string ToLabel()
```


#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />The label to be used for the corresponding value (but without the stringify tag as well as without the spreading tag), or `empty` if a conversion was impossible.

## Remarks
The conversion may fail, for example, in case of the symbol represents an index.

## See Also


#### Reference
<a href="de232555-6a00-4563-60e9-1ad804ea72b2">BaseToken Class</a><br /><a href="1552294a-baf8-13d6-515e-dbd02445c9e6">Plexdata.Utilities.Formatting.Entities Namespace</a><br /><a href="7eec31e3-0502-5a35-d177-d6ec9164ddc8">BaseToken.Symbol</a><br /><a href="06a60596-d909-854f-6dd2-dd76801a0bbf">BaseToken.IsNumbering</a><br /><a href="b17eceec-a78f-2d8c-1601-8820f13f86fe">BaseToken.IsStringify</a><br /><a href="7ad33d1b-ccf2-9197-3368-680df7667b24">BaseToken.IsSpreading</a><br /><a href="17bee87d-d7a7-e45e-905c-69f4e41ae039">BaseToken.ToIndex()</a><br />