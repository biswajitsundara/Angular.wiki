> Please note I recommend to use Angular Material Instead of BootStrap

* npm install bootstrap
* npm install jquery popper.js
* Update angular.json

<pre>
"styles": [
              "../node_modules/bootstrap/dist/css/bootstrap.min.css",
              "src/styles.css"
            ],
            "scripts": [
              "../node_modules/jquery/dist/jquery.min.js",
              "../node_modules/popper.js/dist/umd/popper.min.js",
              "../node_modules/bootstrap/dist/js/bootstrap.min.js"
            ]
</pre>