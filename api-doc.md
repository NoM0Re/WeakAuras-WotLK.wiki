# API Documentation

This is a documentation of the public-facing API that WeakAuras supports. Functions listed here which do not behave as advertised are worthy of a bug ticket. Since WeakAuras is in fairly rapid development, the API should not be considered frozen. However, we make every reasonable effort to ensure that updates are backwards compatible.

## Import

Prepares aura data to be imported into WeakAuras.

```lua
success, message = WeakAuras.Import(inData, [target])
```

### Parameters

- `inData`
  - Payload to be imported. Must be a table, either raw or compressed and encoded using [LibDeflate](https://github.com/safeteeWoW/LibDeflate). Table must be of the following format:

  ```lua
  inData = {
    d = {...}, -- required: primary aura data
    c = { {...}, {...}, ...} -- optional: array of child aura data
  }
  ```

- `target`
  - Optional; may either be a table which exists in the database already, or a uid which exists in the database already. If `target` points to an aura which already exists, then the payload will be processed as an update for the existing aura. Otherwise, the database will be searched for a possible match.

### Return Values

`WeakAuras.Import` returns whether or not it successfully processed the payload and opened a tooltip for the user to begin the installation. If the first return value is not `true`, then the second return value will be a string explaining the problem found.