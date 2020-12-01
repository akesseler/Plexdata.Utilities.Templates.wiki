# TokenLiterals.SpreadToken Field
 

The expanding prefix character.

**Namespace:**&nbsp;<a href="10e88618-af60-d8ef-82ef-83df8dc780a1">Plexdata.Utilities.Formatting.Defines</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Templates (in Plexdata.Utilities.Templates.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public const char SpreadToken = '@'
```


#### Field Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">Char</a>

## Remarks
This constant tells the template parser to expand the belonging value.

## Examples

Here an example of how the spread token is used.

**C#**<br />
``` C#
Template.Format("{@SomeName}", 42);
```


## See Also


#### Reference
<a href="43b1c6d1-670f-ea61-15a4-80f88ef46fe2">TokenLiterals Class</a><br /><a href="10e88618-af60-d8ef-82ef-83df8dc780a1">Plexdata.Utilities.Formatting.Defines Namespace</a><br /><a href="781f7f7b-d777-b96d-bf30-105d21c7030d">TokenLiterals.StringToken</a><br />