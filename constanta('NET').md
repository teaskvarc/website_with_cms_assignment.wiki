### app.js

```javascript
angular.module('app').constant('NET',{API_URL:'http://localhost:3010'});
```

### V article-service.js, ...-service

```javascript
angular.module('app').factory('articleService',function(
    $http,
    **NET**
)

```

```javascript
create: function (data) {

            var promise = $http.post(**NET.API_URL**+'/api/article', data);

            return promise;

        },

```
