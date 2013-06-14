### Universal `combined` Module optimization for Web, AMD & nodejs!

The most important feature, a new `combined` template, that builds (optimizes with `r.js` & `almond`) and outputs a single .js file, thats a 3-fold build: Web/Script, Web/AMD & nodejs.

In all cases, globals/externals dont have to be inlined, but can be used either from `window`, the *AMD config* or *nodejs `require`* respectively.
The `combined` script automagically *detects at runtime where it is excuting* and chooses appropriatelly.

In more detail:

#### Web/Script </script>

Works in browser, as a simple `<script/>`, independently of AMD/RequireJS.
The script can register some global (`window`) variables when it loads, for example `$2` or `_B`, via the `rootExports` declaration.
It accesses all other (non-included) global dependencies through the global space (`window`), like all plain `<script/>` do.
So for example, you load your 'jquery.js', 'lodash.js', 'Backbone.js' and then you load your 'MyApp.js' and you're done!

#### Web/AMD

Works as an AMD dependency, loading all other (non-included) dependencies through AMD's mechanism.
In other words its using `rjs.baseUrl`, `rjs.paths`, `rjs.shim` etc.

#### nodejs

Works in nodejs, as is. Its loading all (non-included) dependencies through nodejs's 'require'.
It has no other dependencies, i.e you dont need to have *uRequire* or *RequireJs* installed locally at all.

Are you still concatenating files ? uRequire your project now!