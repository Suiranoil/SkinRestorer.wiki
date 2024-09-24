The configuration file is located at `./config/skinrestorer/config.json` and is generated automatically after the first launch.

It has following format:
```json
{
  "language": "en_us",
  "fetchSkinOnFirstJoin": true,
  "firstJoinSkinProvider": "MOJANG",
  "proxy": "",
  "requestTimeout": 10
}
```

# Configuration Options

## `language`
- **Description**: Specifies the language used on the server and displayed for players who do not have the mod installed.
- **Default**: `en_us`
- **Possible values**: Refer to the [supported languages](https://github.com/Suiranoil/SkinRestorer/tree/1.21-multiloader/common/src/main/resources/assets/skinrestorer/lang)

## `fetchSkinOnFirstJoin`
- **Description**: Determines whether to fetch the player’s skin upon their first join or after a skin reset based on their username. This option is only applicable on offline or insecure servers.
- **Default**: `true`
- **Possible values**: `true`, `false`

## `firstJoinSkinProvider`
- **Description**: Specifies which skin provider to use when [`fetchSkinOnFirstJoin`](https://github.com/Suiranoil/SkinRestorer/wiki/Config#fetchskinonfirstjoin) is set to `true`. This setting is case-sensitive.
- **Default**: `MOJANG`
- **Possible values**:
    - `MOJANG` (or `mojang`)
    - `ELY.BY` (or `ely.by`, `ELY_BY`, `ely_by`)

## `proxy`
- **Description**: Specifies an address for a proxy server that will be used to make HTTP requests.
- **Possible values**: Any string formatted as `hostname:port`
- **Example**: `"proxy.example.com:8080"`

## `requestTimeout`
- **Description**: Sets the maximum duration (in seconds) that a request for a skin can take before timing out.
- **Default**: `10`
- **Possible values**: Any positive integer (e.g. `>0`)