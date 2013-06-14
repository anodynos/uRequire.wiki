## Deployment options

### Web

 * There is no additional dependency when UMDs are running on Web (AMD/RequireJS) - use them as you would use strict AMD modules. Naturally your UMDs can work seamlessly with other 'native' AMD modules.

 * If you want to optimize your modules and bundle them using r.js or almond etc, you can [convert your modules to AMD](https://github.com/anodynos/uRequire#convert-to-pure-amd-or-pure-node) instead of UMD, and pass them through r.js as you would normally do. uRequire will do this in one step in future versions (>=0.3).

### nodejs

 * On nodejs, as long as 'urequire' package is installed via npm, your UMD generated modules can be used as-is by any UMD or native nodejs module via the bare `require('')` call. Although your source modules were written in AMD and perhaps use asynchronous require calls, plugins etc they work seamlessly on nodejs.

 * Additionally your ex-AMD, now UMDfied modules, can `require('module')` any *node-native module* installed via npm or residing on your file system. Its *MAD*, but RequireJS AMD modules wont let you do that (@version 2.1.1). * **Note: you have to conditionally make sure the node-natives aren't called/executing on browser; or better replace them with some client counterpart lib!** If you want to `require('')` a node-only module, that shouldn't be [added to the deps array](https://github.com/anodynos/uRequire#never-miss-a-dependency), use the `node!moduleName` pseudo-plugin, that signals node-only execution. *

 * You can use *native RequireJS loader plugins* (eg `text!mytext.txt`), through RequireJS it self. Your nodejs-looking modules can actually use RequireJS plugins.

 * Finally you can run *native AMD modules* on node (ones that aren't converted to UMD, i.e start with `define()`). If uRequire fails to load a module,
 it passes it to RequireJS/node it self - this needs more testing, but it does the trick for now.
