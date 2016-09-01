```
http://momentjs.com/ 
```

* To knjiznico sem uporabila, da se mi datum lepse prikazuje na spletni strani.
* vstavila v ejs template


### server.js
```
server.locals.moment = require('moment');
```

#### primer:
```
<div class="article-published"> <%-  moment(articles[i].published).format('DD:MM:YYYY')  %> </div>
```