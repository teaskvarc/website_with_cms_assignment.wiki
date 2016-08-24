### Source

https://github.com/expressjs/multer 

#### Instalation API:
 
```
$npm install --save multer 
```

in: project/routes.js

```
const multer    = require('multer');
const upload      = multer({ dest: 'uploads/' });
```

#### Instalation APP:

'''
$bower install ng-file-upload --save
'''
* in index.html add:

 <script src="bower_components/ng-file-upload/ng-file-upload-all.min.js"></script>
