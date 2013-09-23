## Universal `combined` Module optimization for Web, AMD & nodejs!

The `combined` [build.template](MasterDefaultsConfig.coffee#build.template) builds your bundle as a single `.js` file, ready to be deployed anywhere! 

Its one of the most important features of uRequire, as the single `.js` file is a 3-fold build that runs as-is :

* on `Web/Script`, via a simple <script> tag on HTML.

* `Web/AMD` 

* `nodejs` 

See [combined deployment](deployment#deployment-options-for-combined-template) for details.

## How it works

The `combined` template actually uses a tweaked optimization of `r.js` using `almond` to offer an AMD runtime independent (yet AMD runtime compatible) execution.

Globals/externals (like 'lodash' or 'Backbone') are not inlined, but are used either from `window`, the *AMD config* or *nodejs `require`*, depending on where its executing. 

The `combined` script automagically *detects at runtime where it is executing* and chooses appropriately.

## Bundle exported dependencies

All dependencies/variables declared in config's [bundle.dependencies.exports.bundle](masterdefaultsconfig.coffee#bundle.dependencies.exports.bundle) are available through the bundle, and are normally injected **in every module**. 

In [combined template](combined-template) they are not injected in each module, **to save on size/speed**. Instead, they are available through the combined closure, to save from being `define`/`require` -ed in each module.

## Merging pre-define IFI* statements

(* IFI = [Immediate function invocation](http://stackoverflow.com/questions/939386/immediate-function-invocation-syntax))

When a Module is written in a *coffeescript family language* (Livescript, coco, iced etc) and is using the AMD `define()` format, all generated code like `__extends`, `__slice` or `__curry$` goes outside the `define()` when compiled. For example:

```coffeescript
define [.., ..], (.., ..)->
  class A extends B
```
 will compile to something like
```js
(function() {
    var __slice=..., __extends=..., __curry$ = ...; // these are the preDefineIFI statements
    
    define([.., ..], function(.., ..){...});    
}());
```

These generated code fragments are normally present in each module that uses them, wasting space.  

The combined template in uRequire >= v0.6 recognises any pre-define IFI statement/declaration and merges them in one place, available through the closure for the whole combined bundle. **This again saves on size/speed**.

Make sure you author in AMD & compile without `--bare` (or compile with uRequire's resource internal [Resource Converters](ResourceConverters.coffee)) to take advantage of this. Also you should never use AMD with --bare, cause without IFI the statements before `define()` are ignored.

