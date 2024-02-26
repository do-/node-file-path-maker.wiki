This module offers [FilePathMaker](https://github.com/do-/node-file-path-maker/wiki/FilePathMaker), a utility class to help organizing incoming files in a predictably growing hierarchy.

Suppose an information system have to store about `N` files per day (hour, second etc.) under a common root. Individual files are never modified, but the retention time is limited to `T` years (months etc.).

In essence, `FilePathMaker` calculates paths like `${root}/.../${yyyy}/${mm}/${dd}/.../${file}.${ext}` while creating necessary directories on the fly.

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
  // post   : 'docs'
})

const {
  rel,   //                `daily/${yyyy}/${mm}/${dd}/docs/file.ext`
  dir,   // `/var/filestore/daily/${yyyy}/${mm}/${dd}/docs`
  abs,   // `/var/filestore/daily/${yyyy}/${mm}/${dd}/docs/file.ext`
} = fpm.make ('file.ext', {pre: 'daily', post: 'docs'})
```

# Constructor Options
| Name  | Description |
| ----  | ----------- |
|`root` | The absolute path of a directory containing all `make` results |
|`mode` | The newly created directories mode, see [fs.mkdir](https://nodejs.org/docs/latest/api/fs.html#fsmkdirpath-options-callback) |
|`format ` | Intl.DateTimeFormat () constructor [options](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#options) |
|`post` | The default value for `post` parameter |

# The `make` method
## named parameters
| Name  | Description | 
| ----  | ----------- | 
|`pre`  |The string to place between the `root` and the date based part
|`post` |The string to place between the date based part and the file name

## result properties
| Name  | Description | Note |
| ----  | ----------- | ---- |
|`abs`  | The absolute generated path | [path.sep](https://nodejs.org/docs/latest/api/path.html#pathsep) as delimiter
|`dir`  | The absolute directory name of the generated path | guaranteed to exist
|`rel`  | The generated path relative to `root` | `'/'` as delimiter
