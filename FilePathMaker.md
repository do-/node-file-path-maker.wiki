`FilePathMaker` is a class...

# Constructor Options
| Name  | Description |
| ----  | ----------- |
|`root` | The absolute path of a directory containing all `make` results |
|`mode` | The newly created directories mode, see [fs.mkdir](https://nodejs.org/docs/latest/api/fs.html#fsmkdirpath-options-callback) |
|`format ` | `Intl.DateTimeFormat` constructor [options](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#options) |
|`post` | The default value for `post` parameter |

# Methods
## `getParts`
This method returns an array of strings to place between `pre` and `post`.

## `make`
### named parameters
| Name  | Description | 
| ----  | ----------- | 
|`pre`  |The string to place between the `root` and the date based part
|`post` |The string to place between the date based part and the file name

### result properties
| Name  | Description | Note |
| ----  | ----------- | ---- |
|`abs`  | The absolute generated path | [path.sep](https://nodejs.org/docs/latest/api/path.html#pathsep) as delimiter
|`dir`  | The absolute directory name of the generated path | guaranteed to exist
|`rel`  | The generated path relative to `root` | `'/'` as delimiter
