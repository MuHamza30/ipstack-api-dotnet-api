
# Time Zone

## Structure

`TimeZone`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The timezone ID |
| `CurrentTime` | `string` | Optional | The current time in the timezone |
| `GmtOffset` | `int?` | Optional | The GMT offset in seconds |
| `Code` | `string` | Optional | The timezone code |
| `IsDaylightSaving` | `bool?` | Optional | Whether daylight saving is active |

## Example (as JSON)

```json
{
  "id": "America/Los_Angeles",
  "current_time": "02/15/2024 13:07:34",
  "gmt_offset": -28800,
  "code": "PST",
  "is_daylight_saving": false
}
```

