`file-path-maker` is a module for node.js based server applications to store steady flows of incoming files in predictably growing trees of directories.

Suppose an information system have to store about `N` files per day (hour, second etc.) in arbitrary directories under a common root. Once written, files are never modified, but their retention time is limited to `T` years (months etc.) after which all expired content should be deleted or compressed, moved to other media and so on.

The obvious solution for this is to have one directory per year, subdivided by month etc. The total number of levels (== time granularity) depends on the  flow rate, retention time and file system capabilities.

To implement such file store, one may use a `FilePathMaker` object which `make` method calculates paths like `${root}/.../${yyyy}/${mm}/${dd}/.../${file}.${ext}` while creating necessary directories on the fly.

The directory layout (time granularity etc.) is customizable via options and class inheritance.

# Installation
```
npm install file-path-maker
```
# Usage
```js
const {FilePathMaker} = require ('file-path-maker')

const fpm = new FilePathMaker ({
     root   :  '/var/filestore',
  // mode   :  0o777, 
  // format :  {year: 'numeric', month: '2-digit', day: '2-digit'},
})

const {
  rel,   //                `daily/${yyyy}/${mm}/${dd}/docs/file.ext`
  dir,   // `/var/filestore/daily/${yyyy}/${mm}/${dd}/docs`
  abs,   // `/var/filestore/daily/${yyyy}/${mm}/${dd}/docs/file.ext`
} = fpm.make ('docs/file.ext', 'daily')
```

# Constructor Options
| Name  | Description |
| ----  | ----------- |
|`root` | The absolute path of a directory containing all `make` results |
|`mode` | The newly created directories mode, see [fs.mkdir](https://nodejs.org/docs/latest/api/fs.html#fsmkdirpath-options-callback) |
|`format ` | `Intl.DateTimeFormat` constructor [options](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#options) |

# The `make` method
## parameters
| Name | Description | Note
| ----  | ----------- | - |
| `path` | The path to append last | Mandatory
| `prefix` | The string to place between the `root` and the date based part | Optional

## result properties
| Name  | Description | Note |
| ----  | ----------- | ---- |
|`abs`  | The absolute generated path | [path.sep](https://nodejs.org/docs/latest/api/path.html#pathsep) as delimiter
|`rel`  | The generated path relative to `root` | `'/'` as delimiter
|`dir`  | The absolute directory name of the generated path | guaranteed to exist
