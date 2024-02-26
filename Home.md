This module offers [FilePathMaker](https://github.com/do-/node-file-path-maker/wiki/FilePathMaker), a utility class to help organizing incoming files in a predictably growing hierarchy.

Suppose an information system have to store about `N` files per day (hour, second etc.) under the root `/var/filestore/section`. Individual files are never modified, but the retention time is limited to `T` years (months etc.).

In essence, `FilePathMaker` lets the application to store each `file.ext` as `/var/filestore/section/${yyyy}/${mm}/${dd}/file.ext` creating necessary directories on the fly.

Directory layout is customizable via options and class inheritance.

`FilePathMaker` does nothing with files' content, only calculate paths and creates directories.

# Installation
```
npm install file-path-maker
```

# Usage
```js
const {FilePathMaker} = require ('file-path-maker')

const fpm = new FilePathMaker ({
  // mode   :  0o777, // as in fs.mkdir        
  // locale : 'sv',   // for Intl.DateTimeFormat
  // format :  {year: 'numeric',  month: '2-digit', day: '2-digit'},
})

const {abs, rel} = fpm.make ('/var/filestore/section', 'file.ext')
// rel will be `${yyyy}/${mm}/${dd}/file.ext`
// abs will be `/var/filestore/section/${yyyy}/${mm}/${dd}/file.ext`
// `/var/filestore/section/${yyyy}/${mm}/${dd}`, unless existing, will be created

```