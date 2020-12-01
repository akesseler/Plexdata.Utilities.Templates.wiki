# TemplateParser.IsValidHoleMarker Method 
 

Checks the validity of provided hole *marker*.

**Namespace:**&nbsp;<a href="2437dae1-57bb-0d69-3b79-a91a3a2daf27">Plexdata.Utilities.Formatting.Helpers</a><br />**Assembly:**&nbsp;Plexdata.Utilities.Templates (in Plexdata.Utilities.Templates.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
private static bool IsValidHoleMarker(
	StringBuilder marker
)
```


#### Parameters
&nbsp;<dl><dt>marker</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.text.stringbuilder" target="_blank">System.Text.StringBuilder</a><br />The marker whose content has to be validated.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if the marker only contains valid format instructions and false otherwise. A hole token is turned into a text token in case of this method returns false.

## Remarks
According to template formatting rules, a hole marker can only consist of a few of valid characters.Task of this method is to ensure these allowed characters depending on their position within the marker.

## See Also


#### Reference
<a href="e0ddd220-5dc4-8426-02de-426ee144bef0">TemplateParser Class</a><br /><a href="2437dae1-57bb-0d69-3b79-a91a3a2daf27">Plexdata.Utilities.Formatting.Helpers Namespace</a><br />