## INSTALLATION in API folder
```
$npm init                 - Creates: package.json, all dependencies of app are inside

$npm i express -S         - Framework for server!

$npm i mongoose -S        - Elegant mongodb object modeling for node.js; framework for database

$npm i lodash -S          - A modern JavaScript utility library delivering modularity, performance, & extras.

$npm i body-parser -S     - Node.js body parsing middleware

$npm i cors -S            - if we have two different domains (on one domain we have CMS, on other domain API), and if we     
                            want to send request from CMS on API, we need to have CORS (cross-origin request).
```

## FOLDERS & FILES

*folder: RESOURCES  (inside I'll have ARTICLES, PROJECTS, MOVIES, ....)

*initialization file:                         run.js
* for starting server:                        server.js
* for connecting database:                    database.js
* defined configuration things:               config.js       = tukaj vpisujem za celoten app pomembne variable(PORT, API     
                                                                 KEYS for google service, URL's, database link, kakšen 
                                                                  username imaš od baze, na katerem portu se nahaja  ...)


## START SERVER
```
$ node run   or
$ supervisor run
```

## In the background
```
$ mongod
```









