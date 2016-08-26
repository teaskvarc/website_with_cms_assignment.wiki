### Source

https://github.com/expressjs/multer 

#### Instalation API:
 
```
$ npm install --save multer
$ npm install serve-index 
$ npm install crypto
$ npm install mime
```

* need to add new folder:                UPLOADS
* in server.js add:                      
                             const serveIndex        = require('serve-index');

                                       server.use('/uploads', serveIndex('./uploads', { 'icons':true}));
                                       server.use('/uploads', express.static('./uploads'));

* in project/routes.js add:
```
const multer    = require('multer');
const upload      = multer({ dest: 'uploads/' });

```


### Source

https://github.com/danialfarid/ng-file-upload

#### Instalation APP:
```
$bower install ng-file-upload --save
```
* in index.html add:
```
 <script src="bower_components/ng-file-upload/ng-file-upload-all.min.js"></script>
```
* in edit-project add button:
```
<div class="button" ngf-select="upload($file)">Upload on file select</div>
```