
# Location

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GeonameId` | `int?` | Optional | The geoname ID |
| `Capital` | `string` | Optional | The capital city |
| `Languages` | [`List<Language>`](../../doc/models/language.md) | Optional | - |
| `CountryFlag` | `string` | Optional | URL to the country flag |
| `CountryFlagEmoji` | `string` | Optional | The country flag emoji |
| `CountryFlagEmojiUnicode` | `string` | Optional | The country flag emoji unicode |
| `CallingCode` | `string` | Optional | The calling code |
| `IsEu` | `bool?` | Optional | Whether the country is in the EU |

## Example (as JSON)

```json
{
  "geoname_id": 5368361,
  "capital": "Washington D.C.",
  "country_flag": "https://assets.ipstack.com/flags/us.svg",
  "country_flag_emoji": "🇺🇸",
  "country_flag_emoji_unicode": "U+1F1FA U+1F1F8",
  "calling_code": "1",
  "is_eu": false,
  "languages": [
    {
      "code": "code0",
      "name": "name2",
      "native": "native6"
    },
    {
      "code": "code0",
      "name": "name2",
      "native": "native6"
    },
    {
      "code": "code0",
      "name": "name2",
      "native": "native6"
    }
  ]
}
```

