`FilePathMaker` is a utility class for organizing incoming files in a predictably growing hierarchy.

# Constructor Options
| Name  | Description |
| ----  | ----------- |
|`root` | The absolute path of a directory containing all `make` results |
|`mode` | The newly created directories mode, see [fs.mkdir](https://nodejs.org/docs/latest/api/fs.html#fsmkdirpath-options-callback) |
|`format` | `Intl.DateTimeFormat` constructor [options](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#options) |
|`post` | The default value for `post` parameter |

# Properties
They all are copies of eponymous constructor options with the only exception: `format`.

The `format` property is a [Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat) instance created with the `'sv'` locale (hardcoded to ensure the parts sequence) and the `format` option provided (if any).

# Methods
## `getParts`
This method returns an array of strings to place between `pre` and `post`.

Implemented via [Intl.DateTimeFormat.prototype.formatToParts()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/formatToParts), filtering out all `'literal'`s.

## `make`
## parameters
| Name | Description | Note
| ----  | ----------- | - |
| `path` | The path to append last | Mandatory
| `prefix` | The string to place between the `root` and the date based part | Optional

### result properties
| Name  | Description | Note |
| ----  | ----------- | ---- |
|`abs`  | The absolute generated path | [path.sep](https://nodejs.org/docs/latest/api/path.html#pathsep) as delimiter
|`dir`  | The absolute directory name of the generated path | guaranteed to exist
|`rel`  | The generated path relative to `root` | `'/'` as delimiter
