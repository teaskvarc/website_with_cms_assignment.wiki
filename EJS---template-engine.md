### API

* ustvarim mapo za ejs templates:           VIEWS
* ustvarim mapo za mapi CSS in JS           STATIC

```
$ npm install ejs -S

```

#### server.js

```javascript

server.set('view engine', 'ejs');
server.use('/static', express.static('static'));
```