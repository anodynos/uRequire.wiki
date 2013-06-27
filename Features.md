## Features at a glance

* Based on a 'familiar' standardized [*UMD template*](https://github.com/umdjs/umd/blob/master/returnExports.js) with optional global exports based on [returnExportsGlobal.js](https://github.com/umdjs/umd/blob/master/returnExportsGlobal.js). Also it converts to [native nodejs](nodejs-template) or [AMD](AMD-template) - the latter usefull for r.js optimization & bundling.

* **Accomodates both `define()` and `require()` to work the same way in both browser & node.**

    * Specifically, the browser AMD-style `require([..], function(..){})` works on nodejs, just as it does on the browser: [asynchronously](asynchronous-require).

    * And vise versa, the node-style `var a = require('a')` also works on browser (at least seemingly) [synchronously](synchronous-require).

    * Finally, `define` is 'worked' inside UMD to behave as expected on both web & nodejs.

* Automatically fills missing `require('')` dependencies from [], that would otherwise [halt your app @ runtime, since *requirejs scan* is off](synchronous-require#never-miss-a-dependency).

* Resolves paths dependencies between formats, allowing modules to transparently have a *bundle-root* as a reference point (eg `models\PersonModel`) that [works in both Web/AMD and nodejs](flexible-path-conventions).

* Declaratively generates the boilerplate for [`rootExports`](exporting-modules#simplified-rootexports) (global variables to export, eg '_', '$' etc), from a simple declarative setting, on any module. Additionally [`noConflict()`](exporting-modules#generated-noconflict-functionality.) boilerplate code can be produced on any module, again declarativelly.

* Checks your dependencies are valid at build time. It identifies dependencies within bundle boundaries and whether those exist. It also identifies and works with ['globals', 'externals', 'webRootMap', 'requireJS baseUrl/paths'](mappings) etc. In future versions uRequire will check their validity/existence, before deploying.

* Use [requireJs loader plugins](requirejs-loader-plugins) everywhere, Web or nodejs.

* Requires no additional dependency on Web AMD/RequireJs. On nodejs you 'll need `npm install urequire` to execute UMD modules, which gives you extra [deployment functionality](deployment).

* [Watch](urequireconfigmasterdefaults.coffee#build.watch) your building process, automatically building only changed files.

* Easily build a [combined `.js`](combined-template) file of your bundle that runs on Web/Script, Web/AMD and nodejs.