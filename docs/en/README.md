<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# hashbrown

**The hash table of the standard library**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

The hash map and hash set the standard library is built on. A program takes them from `std.collections.hash`; the package is for one that wants them on their own.

## Features

- Open addressing in one flat table of buckets
- Hashing and equality given by the type, or by functions
- Needs only `core` and `alloc`

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add hashbrown
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `hashbrown.map` | `جداول_التجزئة.خريطة` | Hash map |
| `hashbrown.set` | `جداول_التجزئة.مجموعة` | Hash set |

## Notes

- Equal keys must have equal hashes, and a key must not change while it is stored.

## License

[MIT](../../LICENSE)
