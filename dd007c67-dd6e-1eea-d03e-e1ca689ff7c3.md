# TokenLiterals.FormatToken Field
 

The format separator character.

**Namespace:**&nbsp;<a href="10e88618-af60-d8ef-82ef-83df8dc780a1">Plexdata.Utilities.Formatting.Defines</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Templates (in Plexdata.Utilities.Templates.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public const char FormatToken = ':'
```


#### Field Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">Char</a>

## Remarks
This constant serves as start tag of the value format and separates it from the rest of the format statement.

## Examples

Here an example of how the format token is used.

**C#**<br />
``` C#
Template.Format("{0:N2}", 42);
Template.Format("{SomeName:N2}", 42);
Template.Format("{0,10:N2}", 42);
Template.Format("{SomeName,10:N2}", 42);
```

Please keep in mind, the optional value format must always be put at the end of the whole formatting statement.


## See Also


#### Reference
<a href="43b1c6d1-670f-ea61-15a4-80f88ef46fe2">TokenLiterals Class</a><br /><a href="10e88618-af60-d8ef-82ef-83df8dc780a1">Plexdata.Utilities.Formatting.Defines Namespace</a><br /><a href="b45222ec-41a1-b1aa-4092-edc68defefdd">TokenLiterals.LiningToken</a><br />