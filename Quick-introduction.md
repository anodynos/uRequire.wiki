The hasty coder intro

### Why ?

The main drive behind uRequire is to enable you to author **boilerplate-free** *modular javascript code* once, and seamlessly execute & test it everywhere (for now **browser** & **nodejs**).

With a simple build step, uRequire converts your modules to UMD (& more) using static code analysis, a code generation template system and build/runtime path resolution along with other runtime goodies.

### How ?

Your source can be written either in the 'strict' AMD format `define([], function(){})` or the nodejs/commonjs `require('dep')`.

But, you can also use a *relaxed* or *hybrid* version, (eg. use asynch `require([], fn)`s everywhere) and extra kinky features.

uRequire converts it to suitable UMD format that can be deployed everywhere.

### Extras ? Kinky ?

 * You don't need to surround you code with any UMD-like boilerplate

 * Universal [path translations](Module-Authoring#bundleRelative-vs-fileRelative-paths), eg from `../../../PersonModel` to `data/PersonModel`

 * Never miss a `require('')` declaration on `define([],...)` that [halts your app](https://github.com/anodynos/uRequire#never-miss-a-dependency)

 * You can use **RequireJS [loader plugins](https://github.com/anodynos/uRequire#requirejs-loader-plugins)**

 * Forget hand-coding boring module features like exporting to [`root`/`global`/`window`](https://github.com/anodynos/uRequire#simplified-rootexports), or implementing [`noConflict()`](https://github.com/anodynos/uRequire#no-worries-noconflict) etc.

**`{"uDeclare": "uRequire does all this magic for you."}`**

### Moto

**if you have sensibly `define`d it, u`Require` will find it**

*if you're in hurry to code, jump to [features](https://github.com/anodynos/uRequire#features-at-a-glance) and if you wanna hit 'build' goto [Module authoring](https://github.com/anodynos/uRequire/#module-authoring).*
