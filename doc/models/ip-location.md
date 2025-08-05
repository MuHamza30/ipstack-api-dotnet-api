
# IP Location

## Structure

`IPLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Ip` | `string` | Optional | The IP address |
| `Type` | `string` | Optional | The type of IP address (ipv4 or ipv6) |
| `ContinentCode` | `string` | Optional | The continent code |
| `ContinentName` | `string` | Optional | The continent name |
| `CountryCode` | `string` | Optional | The country code |
| `CountryName` | `string` | Optional | The country name |
| `RegionCode` | `string` | Optional | The region code |
| `RegionName` | `string` | Optional | The region name |
| `City` | `string` | Optional | The city name |
| `Zip` | `string` | Optional | The ZIP code |
| `Latitude` | `double?` | Optional | The latitude |
| `Longitude` | `double?` | Optional | The longitude |
| `Location` | [`Location`](../../doc/models/location.md) | Optional | - |
| `TimeZone` | [`TimeZone`](../../doc/models/time-zone.md) | Optional | - |
| `Currency` | [`Currency`](../../doc/models/currency.md) | Optional | - |
| `Connection` | [`Connection`](../../doc/models/connection.md) | Optional | - |
| `Hostname` | `string` | Optional | The hostname (when hostname=1 parameter is used) |

## Example (as JSON)

```json
{
  "ip": "134.201.250.155",
  "type": "ipv4",
  "continent_code": "NA",
  "continent_name": "North America",
  "country_code": "US",
  "country_name": "United States",
  "region_code": "CA",
  "region_name": "California",
  "city": "Los Angeles",
  "zip": "90012",
  "latitude": 34.0655517578125,
  "longitude": -118.240539550781,
  "hostname": "160.39.144.19"
}
```

