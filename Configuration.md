The configuration file is located at `./config/skinrestorer/config.json` and is generated automatically after the first launch.

# `language`

- **Description**: Specifies the language used on the server and displayed for players who do not have the mod installed.
- **Default**: `"en_us"`
- **Possible values**: Refer to the [supported languages](https://github.com/Suiranoil/SkinRestorer/tree/1.21-multiloader/common/src/main/resources/assets/skinrestorer/lang).

# `refreshSkinOnJoin`

- **Description**: Determines whether the player's skin should be refetched every time they join the server.
- **Default**: `true`
- **Possible values**: `true` (enabled), `false` (disabled).

# `fetchSkinOnFirstJoin`

- **Description**: Determines whether to fetch the player’s skin upon their first join or after a skin reset based on their username.
- **Default**: `true`
- **Possible values**: `true` (enabled), `false` (disabled).
- **Note**: This option is only applicable on offline or insecure servers.

# `firstJoinSkinProvider`

- **Description**: Specifies which skin provider to use when [`fetchSkinOnFirstJoin`](https://github.com/Suiranoil/SkinRestorer/wiki/Configuration#fetchskinonfirstjoin) is set to `true`.
- **Default**: `MOJANG`
- **Possible values**:
  - `MOJANG` (or `mojang`)
  - `ELY.BY` (or `ely.by`, `ELY_BY`, `ely_by`)
- **Note**: This option is case-sensitive.

# `proxy`

- **Description**: Specifies an address for a proxy server that will be used to make HTTP requests.
- **Possible values**: Any string formatted as `hostname:port`.
- **Default**: `""`
- **Example**: `"proxy.example.com:8080"`

# `requestTimeout`

- **Description**: Sets the maximum duration (in seconds) that a request for a skin can take before timing out.
- **Default**: `10`
- **Possible values**: Any positive integer.

# `providers`

**Provider Fields**:

- `enabled`
  - **Description**:  Determines whether the skin provider is active. If a provider is disabled (`false`), it will not appear as an option in the [`/skin set`](https://github.com/Suiranoil/SkinRestorer/wiki/Commands#skin-set) command.
  - **Possible Values**: `true` (enabled), `false` (disabled).
  - **Note**: This option cannot be updated without restarting the server.
- `name`
  - **Description**: Specifies how the provider is displayed in the [`/skin set`](https://github.com/Suiranoil/SkinRestorer/wiki/Commands#skin-set) command.
  - **Possible Values**: Any non-empty string, except `"empty"`, `"mojang"`, `"ely.by"`, `"web"`.
  - **Note**: This option cannot be updated without restarting the server.
- `cache`
  - **Description**: Specifies the cache settings for the skin provider.
  - **Fields**
    - `enabled`
      - **Description**: Enables or disables caching for skins fetched from this provider.
      - **Possible Values**: `true` (enabled), `false` (disabled).
    - `duration`
      - **Description**: Specifies how long the skin should be cached (in seconds).
      - **Possible Values**: Any positive integer.

## `providers.mojang`

- **Description**: Configuration for the Mojang skin provider.
- **Default**:
  - `enabled`: `true`
  - `name`: `"mojang"`
  - `cache.enabled`: `true`
  - `cache.duration`: `60`

## `providers.ely_by`

- **Description**: Configuration for the Ely.by skin provider.
- **Default**:
  - `enabled`: `true`
  - `name`: `"ely.by"`
  - `cache.enabled`: `true`
  - `cache.duration`: `60`

## `providers.mineskin`

- **Additional fields**
  - `apiKey`
    - **Description**: Specifies the API key for requests to the Mineskin API.
    - **Default**: `""`
    - **Possible Values**: Any string.

- **Description**: Configuration for the Mineskin skin provider.
- **Default**:
  - `enabled`: `true`
  - `name`: `"web"`
  - `cache.enabled`: `true`
  - `cache.duration`: `300`
