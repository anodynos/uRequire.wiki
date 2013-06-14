# uRequire v0.4.0

**Write *modular Javascript code* once, run everywhere** using [UMD](https://github.com/umdjs/umd) based module translation/conversion that targets Web [(AMD/RequireJS)](http://requirejs.org/) & nodejs/commonjs module systems.

___________________________________________________________________________
## Breaking news for v0.3.0 beta

This documentation is from older versions v0.1.x / 0.2.x.

_Skip below, if you're after general information._

Everything mentioned here works the same, but current version 0.3 (currently in beta) brings many great features, NOT yet documented :




### Other features
- `.coffee` files are valid source modules (.iced, .coco, .ls & .ts are coming). All modules are compiled and parsed only as javascript; module generation is again just javascript (currently - see #14).
- Improved debugging / warning / informational handling and output.
- Huge code revamp, can easily be used by other libraries (check `urequireCMD.coffee` & [grunt-urequire](https://github.com/aearly/grunt-urequire)).

### Documentation/development is still WIP

For details/glimpse check [github.com/anodynos/uBerscore](https://github.com/anodynos/uBerscore) project :

* Just have a glance at the code structure 'uberscore.coffee', u dont have know what each sub-module does.
* See `examples/uBerscoreExample_XXX.html` and `spec/specRunnerXXX.html` for how each build is used.
* Check `source/code/uRequireConfig.coffee` & `source/code/uRequireConfig_UMDBuild.json` to see how easilt you can define `bundle`s and `build`s.
* In `Gruntfile.coffee` check the `urequire:xxx` tasks to see some documented examples
* For more config documentation (still not-stable & incomplete!) check `source/code/config/uRequireConfigMasterDefaults.coffee`.
_________________________________________________________________________











### Further information & articles

* [Writing Modular JavaScript With AMD, CommonJS & ES Harmony](http://addyosmani.com/writing-modular-js/) by [Addy Osmani](http://twitter.com/addyosmani)
* [Patterns For Large-Scale JavaScript Application Architecture](http://addyosmani.com/largescalejavascript/) by [Addy Osmani](http://twitter.com/addyosmani)



*PS: Excuse my typo errors, I need to get a solid dictionary for ** WebStorm ** (which otherwise rocks!)*

# License
The MIT License

Copyright (c) 2012 Agelos Pikoulas (agelos.pikoulas@gmail.com)

Permission is hereby granted, free of charge, to any person
obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without
restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.
