## Features at a glance

* Based on a 'familiar' standardized [*UMD template*](https://github.com/umdjs/umd/blob/master/returnExports.js) with optional global exports based on [returnExportsGlobal.js](https://github.com/umdjs/umd/blob/master/returnExportsGlobal.js). Also it converts to [native nodejs or AMD](https://github.com/anodynos/uRequire#convert-to-pure-amd-or-pure-node) - the latter usefull for r.js optimization & bundling.

* **Accomodates both `define()` and `require()` to work the same way in both browser & node.**

    * Specifically, the browser AMD-style `require([..], function(..){})` works on nodejs, just as it does on the browser: [asynchronously](https://github.com/anodynos/uRequire#asynchronous-require).

    * And vise versa, the node-style `var a = require('a')` also works on browser (at least seemingly) [synchronously](https://github.com/anodynos/uRequire#synchronous-require).

    * Finally, `define` is 'worked' inside UMD to behave as expected on both web & nodejs.


* Automatically fills missing `require('')` dependencies from [], that would otherwise [halt your app @ runtime, since *requirejs scan* is off](https://github.com/anodynos/uRequire#never-miss-a-dependency).

* Resolves paths dependencies between formats, allowing modules to transparently have a *bundle-root* as a reference point (eg `models\PersonModel`) that [works in both Web/AMD and nodejs](https://github.com/anodynos/uRequire#bundleRelative-vs-fileRelative-paths).

* Declaratively generates the boilerplate for [`rootExports`](https://github.com/anodynos/uRequire#simplified-rootExports) (global variables to export, eg '_', '$' etc), from a simple declarative setting, on any module. Additionally [`noConflict()`](https://github.com/anodynos/uRequire#no-worries-noconflict) boilerplate code can be produced on any module, again declarativelly.

* Checks your dependencies are valid at build time. It identifies dependencies within bundle boundaries and whether those exist.
It also identifies and works with 'globals', 'externals', ['webRootMap',  'requireJS baseUrl/paths'](https://github.com/anodynos/uRequire#mappings) etc. In future versions uRequire will check their validity, before deploying.

* Use [loader plugins](https://github.com/anodynos/uRequire#requirejs-loader-plugins) everywhere, web or nodejs.

* Requires no additional dependency on Web AMD/RequireJs. On nodejs you 'll need `npm install urequire` to execute UMD modules, which gives you extra [deployment functionality](https://github.com/anodynos/uRequire#deployment-options).