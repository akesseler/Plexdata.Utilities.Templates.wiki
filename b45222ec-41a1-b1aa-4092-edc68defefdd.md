# TokenLiterals.LiningToken Field
 

The lining separator character.

**Namespace:**&nbsp;<a href="10e88618-af60-d8ef-82ef-83df8dc780a1">Plexdata.Utilities.Formatting.Defines</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Templates (in Plexdata.Utilities.Templates.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public const char LiningToken = ','
```


#### Field Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">Char</a>

## Remarks
This constant serves as start tag of the value alignment and separates it from the rest of the format statement.

## Examples

Here an example of how the lining token is used.

**C#**<br />
``` C#
Template.Format("{0,10}", 42);
Template.Format("{SomeName,10}", 42);
Template.Format("{0,10:N2}", 42);
Template.Format("{SomeName,10:N2}", 42);
```

Please keep in mind, the optional value alignment must always be put in front of the optional value formatting.


## See Also


#### Reference
<a href="43b1c6d1-670f-ea61-15a4-80f88ef46fe2">TokenLiterals Class</a><br /><a href="10e88618-af60-d8ef-82ef-83df8dc780a1">Plexdata.Utilities.Formatting.Defines Namespace</a><br /><a href="dd007c67-dd6e-1eea-d03e-e1ca689ff7c3">TokenLiterals.FormatToken</a><br />