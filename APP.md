### INSTALLATION in APP folder

```
$ yo cg-angular                         (select: UI-router)
                                      * naloži: package.json, bower.json, pozne: npm install, bower install


$yo cg-angular:partial sidebar         *SIDEBAR, kot ločen element, brez route, brez state, samo html & ctrl

$yo cg-angular:partial home
$yo cg-angular:partial projects
$yo cg-angular:partial articles
$yo cg-angular:partial account
$yo cg-angular:partial new-project
$yo cg-angular:partial edit-project


```
```
yo cg-angular:service project-service

```



* Seznam frontend dependencies, vse kar app potrebuje za browser: v bower.json
* Vse kar potrebuje node app: v package.json


### START
```
$ grunt serve
```