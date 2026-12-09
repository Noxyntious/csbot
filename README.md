![preview of a card](preview.png)

Stats cards are rendered natively with [`@napi-rs/canvas`](https://github.com/Brooooooklyn/canvas), so no headless browser is required.

## Leetify API key

Leetify's public API requires an API key. Register an application at https://leetify.com/app/developer and put the key in `config.toml`:

```toml
[leetify]
api_key = "your-key"
```
