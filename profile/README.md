# yc-sdk

Evergreen SDKs for [Yandex Cloud](https://yandex.cloud), generated from the public API definitions
in [yandex-cloud/cloudapi](https://github.com/yandex-cloud/cloudapi).

- **Fully generated.** A new service in cloudapi becomes a new package with no manual changes.
- **One package per service area.** Install only what you use: `compute`, `iam`, `vpc`, `mdb`, ...
- **Always current.** A weekly pipeline picks up cloudapi changes and releases them automatically.
- **Lean runtime.** Few dependencies, no background timers, credentials and endpoint discovery
  built in.

| Repository | Language | Packages | Status |
| --- | --- | --- | --- |
| [rust](https://github.com/yc-sdk/rust) | Rust | [`yc-sdk`](https://crates.io/crates/yc-sdk), `yc-sdk-*` | 0.x, released weekly |
| [js](https://github.com/yc-sdk/js) | Node.js (TypeScript) | `@yc-sdk/*` | in progress |
| [php](https://github.com/yc-sdk/php) | PHP | `yc-sdk/yc-sdk` | in progress |

Each SDK is a clean-room implementation, MIT licensed. This is an independent project, not an
official Yandex Cloud product.
