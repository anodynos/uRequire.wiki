## History / Roadmap:
###v0.1.0 - Alpha/preview release
* A preview of what uRequire aims to become. Quite usefull as it is, but still a non-stable/Alpha.

###v0.1.5 - Alpha/preview release
* Working towards refactoring & loaderPlugins - node!, text! & json! are worked out (preliminary)

###v0.1.7
* support for native RequireJS plugins & native RequireJS modules on node, through RequireJS.
* Refactoring continues, documentation starting (NodeRequirer)

###v0.1.8
* Refactoring & documentation continues (on `NodeRequirer`)

###**v0.2.x (Latest/current version)**
* Refactoring, code documentation, more spec tests, plan for incorporating future functionality.

* (0.1.6) - You can use native [RequireJS loader plugins](https://github.com/anodynos/uRequire#requirejs-loader-plugins) (like text! and json!) - (alpha support).

* Mimics the behaviour of RequireJS's `require(['dep1', 'dep2'], function(){})` where if dependencies 'dep1' & 'dep2' are already loaded (i.e cached), the factory function is called synchronously (immediatelly). **UPDATE: this feature is muted, to match RequireJS 2.1.x behaviour that fixed this.**

* (0.2.2) [AMD only & nodejs only module tranlation](https://github.com/anodynos/uRequire#convert-to-pure-amd-or-pure-node), through respective (buildin) templates:
  Just give `urequire AMD ....`  or `urequire nodejs ....` instead..

* (0.2.6) [`rootExports`](https://github.com/anodynos/uRequire#simplified-rootExports) can now be an array & [`noConflict()`](https://github.com/anodynos/uRequire#no-worries-noconflict) is declarativelyoffered.

###v0.3 - 0.5

* AMD template along with *r.js* optimization of your relaxed notation modules. Also it will come with the ability to change from fileRelative to bundleRelative and vise versa. This will allow you for instance to automatically translate modules you already have written using the restrictive fileRelative paths '../../../models/PersonModel', to the more natural bundleRelative 'models/PersonModel'. From then on, you 'll use the build as your new source. You'll then simply uRequire 'em into UMD/AMD when you run/deploy. Caveat : uglify 1.x must be swaped with a better .js parser / one that at least supports comments.

* Sanity checks of existence of external libraries, webRootMap, baseUrl, paths etc.

* Watch option / build only changed files / cache bundle/module info, all aiming to quickest translation.

* Grunt plugin ? (still works fine as it is with shell:command)

###v0.6 - v0.8

* Configuration file `urequire.json` that will contain all the information regarding your bundle: your default uRequire settings (eg your nodejs webRootMap mapping, -scanPrevent), and the most important of all: a `relaxed` config used on both the web side and nodejs that knows facts like which are the bundle modules or that `underscore` is a 'global' (i.e it needs a requireJS/web {paths: {'underscore': '/libs/lodash.js'}} and on node its ususally an `npm install underscore`, but it could also use the same requireJs `paths`.) etc.

* Additionally, check jamjs & yeoman, cause they deal with deps management as well... piggyback?

* Investigate loading modules asynchronously from HTTP on node, just like RequireJS/browser (with caching).

###Other issues / unversioned
* Allow *some* functions of both AMD and Require to be used on the other side, eg nodejs's `require.resolve()`

* Build to an almond-like format where everything in bundled.

* Convert from strict-AMD to relaxed-AMD :-)