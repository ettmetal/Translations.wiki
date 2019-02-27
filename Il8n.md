# Il8n Class

## Decription
The main public interface for controlling [Translations].

[Translations]: https://github.com/ettmetal/Translations/

## Events
### [System.Action] OnLocaleChanged
Notifies subscribers when the currently loaded locale has changed.

[System.Action]: https://docs.microsoft.com/en-us/dotnet/api/system.action?view=netframework-4.7.2

## Methods
### string __(string key)
Retrieves translation of `key` for the currently loaded locale.

### void ChangeLocale(string newLocale)


