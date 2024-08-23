Config is stored at `./config/skinrestorer/config.json` and is generated after first launch.

It has following format:
```json
{
  "language": "en_us",
  "fetchSkinOnFirstJoin": true,
  "proxy": "",
  "requestTimeout": 10
}
```

## `language`
Description: language that is user on server and displayed for players that dont have the mod installed.\
Default: `en_us`\
Possible values: [supported languages](https://github.com/Suiranoil/SkinRestorer/tree/1.21-multiloader/common/src/main/resources/assets/skinrestorer/lang)

## `fetchSkinOnFirstJoin`
Description: whether to fetch skin on first player join or after skin reset based on their username. Only works on offline/insecure servers.\
Default: `true`\
Possible values: `true`, `false`

## `firstJoinSkinProvider`
Description: defines which skin provider to use when option [`fetchSkinOnFirstJoin`](https://github.com/Suiranoil/SkinRestorer/wiki/Config#fetchskinonfirstjoin) is set to `true`.\
Default: `MOJANG`\
Possible values: `MOJANG`, `ELY.BY` (`mojang`, `ely.by`, `ELY_BY`, `ely_by`)

## `proxy`
Description: an address to a proxy server used to make http requests.\
Possible values: any string in format `hostname:port`

## `requestTimeout`
Description: maximum time that a request for skin can take in **seconds**.\
Default: `10`\
Possible values: any positive integer (e.g. > 0)