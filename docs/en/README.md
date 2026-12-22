<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# mime

**Media types for file names**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Finds the media type, such as `text/html`, that belongs to a file name or extension, for serving files and labelling uploads.

## Features

- Text, web, image, font, audio, video and archive types
- Lookup by extension or by whole path; letter case does not matter
- A safe default, `application/octet-stream`, for unknown files

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add mime
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `mime` | `أنواع_وسائط` | Media types and their lookup |

## Notes

- The answer comes from the name only; file contents are not examined.

## License

[MIT](../../LICENSE)
