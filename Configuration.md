The configuration file is located at `./config/skinrestorer/config.json` and is automatically created after the first launch.

A complete configuration example is provided [below](#full-configuration-example).

# `language`

- **Description**: Sets the language used on the server and displayed for players who do not have the mod installed.
- **Default**: `"en_us"`
- **Possible values**: Refer to the [supported languages](https://github.com/Suiranoil/SkinRestorer/tree/1.21.11-multiloader/common/src/main/resources/assets/skinrestorer/lang).

# `command`

Controls who is allowed to change skins with the [`/skin` command](https://github.com/Suiranoil/SkinRestorer/wiki/Commands). These options never affect `/skin config reload`, which always stays available to server owners, and they never affect automatic skin restoring or [automatic skin fetching](#joinautofetchenabled) on join.

Changes to this section apply immediately after `/skin config reload` - no server restart or reconnect is required.

## `command.enabled`

- **Description**: Determines if the skin-changing subcommands (`set`, `clear`, `reset`, `refresh`) are available at all. When disabled, they are hidden from everyone, including the server console and command blocks, and skins can only be set automatically on join.
- **Default**: `true`
- **Possible values**: `true` (enabled), `false` (disabled).

## `command.permissionLevel`

- **Description**: Sets the minimum permission level required to use the skin-changing subcommands. Use `2` to allow only operators (and command blocks) to change skins, while players cannot.
- **Default**: `0`
- **Possible values**: `0` (everyone), `1` (moderators), `2` (gamemasters, also used by command blocks), `3` (admins), `4` (owners).
- **Note**: Permission-managing mods such as LuckPerms can override these checks.

## `command.targetsPermissionLevel`

- **Description**: Sets the minimum permission level required to use the optional `[<targets>]` argument, which changes the skins of other players instead of your own.
- **Default**: `2`
- **Possible values**: Same as [`command.permissionLevel`](#commandpermissionlevel).
- **Note**: This is checked in addition to [`command.permissionLevel`](#commandpermissionlevel), so setting it lower than that option has no effect.

# `storage`

## `storage.location`

- **Description**: Determines where the skins set by players are stored. With `"world"`, skins are stored inside each world save, so every world has its own skins. With `"global"`, skins are stored in `./config/skinrestorer/saved_skins/` and are shared across all worlds, so skins persist when a singleplayer/LAN host switches worlds.
- **Default**: `"world"`
- **Possible values**: `"world"`, `"global"`.
- **Note**: Requires a server restart to apply changes. Existing skins are not migrated when switching locations.

# `join`

## `join.refreshSkin`

- **Description**: Determines if the player's skin should be refetched every time they join the server.
- **Default**: `true`
- **Possible values**: `true` (enabled), `false` (disabled).

## `join.skipRefreshProviders`

- **Description**: A list of provider IDs whose skins should not be refetched when a player joins the server. If a player's current skin was set by a provider in this list, the skin refresh is skipped on join. Only applies when [`join.refreshSkin`](#joinrefreshskin) is `true`.
- **Default**: `[]`
- **Possible values**: A list of provider ID strings (e.g., `"mojang"`, `"ely.by"`, `"web"`, `"collection"`, or any custom provider name).

## `join.applyDelay`

- **Description**: Sets a delay (**in server ticks**) before applying a saved skin after a player joins. This may help with compatibility with other mods by waiting until the player is fully loaded.
- **Default**: `0`
- **Possible values**: Any non-negative number.

## `join.autoFetch`

### `join.autoFetch.enabled`

- **Description**: Determines if the server fetches a skin for a player the first time they join (or after a skin reset) based on their username. Only works if no skin is saved yet.
- **Default**: `true`
- **Possible values**: `true` (enabled), `false` (disabled).
- **Note**: This option is relevant only for offline or insecure servers.

### `join.autoFetch.overrideExisting`

- **Description**: Forces the server to fetch a skin using [`join.autoFetch.providers`](https://github.com/Suiranoil/SkinRestorer/wiki/Configuration#joinautofetchproviders) even when the server is in online mode (when the player already has an official skin).
- **Default**: `false`
- **Possible values**: `true` (enabled), `false` (disabled).

### `join.autoFetch.providers`

- **Description**: Specifies the list of skin providers to try when [`join.autoFetch.enabled`](https://github.com/Suiranoil/SkinRestorer/wiki/Configuration#joinautofetchenabled) is set to `true`. Providers are tried in order - if one fails to return a skin, the next one is attempted as a fallback. The first successful fetch wins.
- **Default**: `["mojang"]`
- **Possible values**: A list of provider ID strings. Each entry can be:
  - `"mojang"` (or `MOJANG`)
  - `"ely.by"` (or `ely_by`, `ELY.BY`, `ELY_BY`)
  - `"collection"` (or `COLLECTION`)
  - Any [custom provider](#providerscustom) name.
- **Note**: Built-in provider names (`mojang`, `ely.by`, `collection`) are case-insensitive. Custom provider names are case-sensitive. Only providers that accept a username are supported; others are skipped.

# `request`

## `request.proxy`

- **Description**: Specifies a proxy server address for making HTTP requests.
- **Possible values**: Any string formatted as `hostname:port`.
- **Default**: `""`

## `request.timeout`

- **Description**: Sets the maximum duration (**in seconds**) that a request for a skin can take before timing out.
- **Default**: `10`
- **Possible values**: Any positive integer.

## `request.userAgent`

- **Description**: Sets a custom User-Agent header for outgoing HTTP requests.
- **Default**: `""`
- **Possible values**: Any string.

# `providers`

**Provider Fields**:

- `enabled`
  - **Description**: Determines whether the skin provider is active. If a provider is disabled (`false`), it will not appear as an option in the [`/skin set`](https://github.com/Suiranoil/SkinRestorer/wiki/Commands#skin-set) command.
  - **Possible Values**: `true` (enabled), `false` (disabled).
  - **Note**: Requires a server restart to apply changes.
- `name`
  - **Description**: Specifies how the provider is displayed in the [`/skin set`](https://github.com/Suiranoil/SkinRestorer/wiki/Commands#skin-set) command.
  - **Possible Values**: Any non-empty string, except `"empty"`, `"mojang"`, `"ely.by"`, `"web"`, `"collection"`, `"skinshuffle"`.
  - **Note**: Requires a server restart to apply changes.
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

- **Description**: Configuration for the Mojang skin provider. Fetches skins from Mojang's official API by resolving a username to UUID and retrieving the player's profile.
- **Default**:
  - `enabled`: `true`
  - `name`: `"mojang"`
  - `cache.enabled`: `true`
  - `cache.duration`: `60`

## `providers.ely_by`

- **Description**: Configuration for the Ely.by skin provider. Fetches skins from the Ely.by skin system API by username.
- **Default**:
  - `enabled`: `true`
  - `name`: `"ely.by"`
  - `cache.enabled`: `true`
  - `cache.duration`: `60`

## `providers.mineskin`

- **Description**: Configuration for the Mineskin skin provider. Converts skin image URLs into game skin data using the Mineskin API. Supports both URLs and variant selection (classic/slim).
- **Additional fields**
  - `apiKey`
    - **Description**: Specifies the API key for requests to the Mineskin API.
    - **Possible Values**: Any string.
  - `proxyUrlUpload`
    - **Description**: When enabled, the server downloads the skin image first and uploads it to the Mineskin API, instead of having Mineskin fetch the URL directly. The download will use the configured [`request.proxy`](https://github.com/Suiranoil/SkinRestorer/wiki/Configuration#requestproxy) if set.
    - **Possible Values**: `true` (enabled), `false` (disabled).
  - `allowedDomains`
    - **Description**: Restricts which domains players can use with this provider. When the list is empty, all URLs are allowed. When it has at least one entry, only `http(s)` URLs whose domain matches an entry are accepted. An entry matches the domain exactly; prefix an entry with `*.` to match all subdomains instead (e.g. `*.imgur.com` matches `i.imgur.com` but not `imgur.com` itself, so list both if needed). Matching is case-insensitive.
    - **Possible Values**: A list of domain names, e.g. `["minecraft.wiki", "imgur.com", "*.imgur.com"]`.
- **Default**:
  - `enabled`: `true`
  - `name`: `"web"`
  - `cache.enabled`: `true`
  - `cache.duration`: `300`
  - `apiKey`: `""`
  - `proxyUrlUpload`: `false`
  - `allowedDomains`: `[]`

## `providers.collection`

- **Description**: Configuration for the Collection skin provider. Allows serving skins from local files or URLs. Uses the Mineskin API under the hood to convert skin files/URLs into game skin data.
- **Additional fields**
  - `sources`
    - **Description**: List of skin sources to use as the collection pool. Skins are randomly selected from this list, or picked directly by name if the source has one.
    - **Possible Values**:
      - **File source** (local file):
        - `path`: Path to the skin image file relative to the config directory.
        - `variant`: Skin variant type. `classic` (standard) or `slim` (slim arms).
        - `name`: (Optional) A unique name for this skin. Players can select it directly with `/skin set collection <name>`; named skins appear in the command's tab-completion. Names are case-sensitive.
      - **URL source** (remote):
        - `url`: URL to the skin image.
        - `variant`: Skin variant type. `classic` (standard) or `slim` (slim arms).
        - `name`: (Optional) A unique name for this skin. Players can select it directly with `/skin set collection <name>`; named skins appear in the command's tab-completion. Names are case-sensitive.
- **Default**:
  - `enabled`: `false`
  - `name`: `"collection"`
  - `cache.enabled`: `true`
  - `cache.duration`: `604800`
  - `sources`: `[]`

## `providers.custom`

- **Description**: A list of custom skin providers. Each entry defines a provider with a specific type. Multiple custom providers can be configured simultaneously.
- **Default**: `[]`
- **Note**: Requires a server restart to apply changes.

**Common custom provider fields**:

- `type`
  - **Description**: Specifies the type of the custom provider.
  - **Possible Values**: `"yggdrasil"`, `"authlib-injector"`, `"username-url"`.
- `enabled`
    - **Description**: Determines whether the custom provider is active.
    - **Possible Values**: `true` (enabled), `false` (disabled).
    - **Default**: `true`
- `name`
    - **Description**: Specifies how the provider is displayed in the [`/skin set`](https://github.com/Suiranoil/SkinRestorer/wiki/Commands#skin-set) command. Must be unique across all providers.
    - **Possible Values**: Any non-empty string, except built-in provider names.
    - **Note**: Custom providers with empty or duplicate names are skipped.
- `useProviderSignature`
  - **Description**: When enabled, the skin signature from the custom provider is used instead of being re-signed using MineSkin.
  - **Possible Values**: `true` (enabled), `false` (disabled).
  - **Default**: `false`
- `cache`
  - **Description**: Specifies the cache settings for the custom provider.
  - **Default**: `enabled`: `true`, `duration`: `300`

### `yggdrasil`

- **Description**: Fetches skins from a Yggdrasil-compatible authentication server by resolving a username to UUID and retrieving the player's profile.
- **Additional fields**:
  - `baseUrl`
    - **Description**: Base URL of the Yggdrasil server. Used as a fallback for `servicesUrl` and `sessionUrl` if they are not specified.
    - **Possible Values**: Any valid URL.
    - **Default**: `""`
  - `servicesUrl`
    - **Description**: The services endpoint URL of the Yggdrasil server. If empty, falls back to `baseUrl`.
    - **Possible Values**: Any valid URL.
    - **Default**: `""`
  - `sessionUrl`
    - **Description**: The session endpoint URL of the Yggdrasil server. If empty, falls back to `baseUrl`.
    - **Possible Values**: Any valid URL.
    - **Default**: `""`
- **Note**: Both `servicesUrl` and `sessionUrl` must be configured (either directly or through `baseUrl`) for the provider to work.

### `authlib-injector`

- **Description**: Fetches skins from an authlib-injector-compatible server. The server's API endpoints are automatically resolved from the base URL.
- **Additional fields**:
  - `baseUrl`
    - **Description**: Base URL of the authlib-injector server.
    - **Possible Values**: Any valid URL.
    - **Default**: `""`
- **Note**: `baseUrl` must be configured for the provider to work.

### `username-url`

- **Description**: Fetches skins from a URL constructed by substituting the player's username into a URL template. The resulting URL should point to a skin image.
- **Additional fields**:
  - `urlTemplate`
    - **Description**: URL template with a `{username}` placeholder that gets replaced with the player's username.
    - **Possible Values**: Any valid absolute URL containing `{username}`.
    - **Default**: `""`
- **Note**: `urlTemplate` must contain `{username}` and be a valid absolute URI for the provider to work.

# Full Configuration Example

```json
{
  "language": "en_us",
  "command": {
    "enabled": true,
    "permissionLevel": 0,
    "targetsPermissionLevel": 2
  },
  "storage": {
    "location": "world"
  },
  "join": {
    "refreshSkin": true,
    "skipRefreshProviders": ["web", "collection"],
    "applyDelay": 0,
    "autoFetch": {
      "enabled": true,
      "overrideExisting": false,
      "providers": ["mojang", "ely.by"]
    }
  },
  "request": {
    "proxy": "proxy.example.com:8080",
    "timeout": 10,
    "userAgent": "SkinRestorer/1.0"
  },
  "providers": {
    "mojang": {
      "enabled": true,
      "name": "mojang",
      "cache": {"enabled": true, "duration": 60}
    },
    "ely_by": {
      "enabled": true,
      "name": "ely.by",
      "cache": {"enabled": true, "duration": 60}
    },
    "mineskin": {
      "enabled": true,
      "name": "web",
      "apiKey": "your_mineskin_api_key_here",
      "proxyUrlUpload": false,
      "allowedDomains": [],
      "cache": {"enabled": true, "duration": 300}
    },
    "collection": {
      "enabled": false,
      "name": "collection",
      "sources": [
        {"path": "skins/steve.png", "variant": "classic"},
        {"path": "skins/alex.png", "variant": "slim"},
        {"url": "https://example.com/custom_skin.png", "variant": "classic"}
      ],
      "cache": {"enabled": true, "duration": 604800}
    },
    "custom": [
      {
        "type": "yggdrasil",
        "enabled": true,
        "name": "my-yggdrasil",
        "baseUrl": "https://yggdrasil.example.com",
        "servicesUrl": "https://yggdrasil.example.com/api/services",
        "sessionUrl": "https://yggdrasil.example.com/api/session",
        "useProviderSignature": false,
        "cache": {"enabled": true, "duration": 60}
      },
      {
        "type": "authlib-injector",
        "enabled": true,
        "name": "my-authlib",
        "baseUrl": "https://authlib.example.com",
        "useProviderSignature": false,
        "cache": {"enabled": true, "duration": 60}
      },
      {
        "type": "username-url",
        "enabled": true,
        "name": "my-skin-server",
        "urlTemplate": "https://skins.example.com/skin/{username}.png",
        "useProviderSignature": false,
        "cache": {"enabled": true, "duration": 300}
      }
    ]
  }
}
```
