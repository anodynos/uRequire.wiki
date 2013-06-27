### Universal `combined` Module optimization for Web, AMD & nodejs!

The `combined` template builds your bundle as a single `.js` file, ready to be deployed. Its one of the most important features of uRequire, as the single `.js` file is a 3-fold build: It runs as-is on `Web/Script`, `Web/AMD` & `nodejs`, see [deployment](deployment#deployment-options-for-combined-template) for details.

The `combined` template actually uses a tweaked optimization of `r.js` using `almond` to offer an AMD runtime independent (yet AMD runtime compatible) execution.

Globals/externals are not inlined, but are used either from `window`, the *AMD config* or *nodejs `require`* : the `combined` script automagically *detects at runtime where it is executing* and chooses appropriately.