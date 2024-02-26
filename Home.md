This module offers [FilePathMaker](https://github.com/do-/node-file-path-maker/wiki/FilePathMaker), a utility class to help organizing incoming files in a predictably growing hierarchy.

Suppose an information system have to store about `N` files per day (hour, second etc.) under the root `/var/filestore/section`. Individual files are never modified, but the retention time is limited to `T` years (months etc.).

In essence, `FilePathMaker` calculates paths like `${yyyy}/${mm}/${dd}/${file}.${ext}` while creating necessary directories on the fly.

The directory layout (time granularity etc.) is customizable via options and class inheritance.

# Installation
```
npm install file-path-maker
```

# Usage
```js
const {FilePathMaker} = require ('file-path-maker')

const fpm = new FilePathMaker ({
  // mode   :  0o777, // as in fs.mkdir        
  // format :  {year: 'numeric', month: '2-digit', day: '2-digit'},
})

const {
  rel,   //                        `${yyyy}/${mm}/${dd}/file.ext`
  dir,   // `/var/filestore/section/${yyyy}/${mm}/${dd}`, guaranteed to exist
  abs,   // `/var/filestore/section/${yyyy}/${mm}/${dd}/file.ext`
} = fpm.make (
  'file.ext',              // base file name
  '/var/filestore/section' // root directory
)
```