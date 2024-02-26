This module offers [FilePathMaker](FilePathMaker), a utility class to help organizing incoming files in a predictably growing hierarchy.

Suppose an information system have to store `N` files per day under the root `/var/filestore/section`. Individual files are never modified, but the retention time is limited to `T` years.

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

const {abs, rel} = fpm.make ('/var/filestore/section', '1.doc')
// rel will be `${yyyy}/${mm}/${dd}/1.doc`
// abs will be `/var/filestore/section/${yyyy}/${mm}/${dd}/1.doc`
// `/var/filestore/section/${yyyy}/${mm}/${dd}`, unless existing, will be created

```