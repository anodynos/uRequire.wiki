The cautious Architect's intro

### A Universal Module Converter

Right now uRequire converts only from *AMD and/or nodejs* **to UMD**  and **to pure AMD/nodejs**.

The aim is to provide conversion TO and FROM *ANY* JavaScript module systems. Many are obvious (eg Harmony) but it should also convert (and/or provide transparent runtimes) for plain old html `<script/>` (eg. to help authors of generic .js libs).

uRequire is using a [flexible template](https://github.com/anodynos/uRequire/tree/master/source/code/templates/ModuleGeneratorTemplates.coffee) written in pure Coffeescript, that can do wonders, albeit simple. An average CS coder would need <30 minutes for a 10 liner template like ['nodejs'](https://github.com/anodynos/uRequire/tree/6d04decd63e/source/code/templates/ModuleGeneratorTemplates.coffee#L146-161).

### Boilerplate no more!

uRequire removes the *mud* from **UMD**, which is currently the *only true option* for cross-platform modular javascript development, but its *ugly*.

U will no longer add UMD around your **non-modular code** to AMDdify the *deployment*.
U are empowered to use modules to **better structure your code** during *development*.

Keep it DRY!

### Fix pains, Relax, 'Just do it'

The aim is to cater for (m)any format intricacies and fix (m)any common pains, problems and omissions from module definition formats.

uRequire provides the *simplest possible* authoring of **modular javascript code** with a *relaxed* dependencies structure for modules, using the 'good parts' from AMD and nodejs. It brings browser-side best practices (that appear to be [AMD/requirejs](http://requirejs.org/)) closer to nodejs. And vise versa.

It helps you have natural & flexible structuring and refactoring of javascript code.

### Unlock and 'Do it just'

uRequire empowers code reuse & modularity without one-side locking.

The lost **Java** dream of cross-platform execution (that flopped on browser) is becoming true with JavaScript *(the [10day toy language](http://en.wikipedia.org/wiki/Brendan_Eich)!, that won the browser and now nodejs takes Jobol to the server race. And then you have WinJS, appcelerator/mobile and who knows what in a few years!)*

The aim is that when no browser/DOM or nodejs specifics are present, the same source code runs & tests on both *browser* and *nodejs* (and go on for WinJS, Titanium and whatever:-).

### Functionality injection

uRequire can generate code and inject it on modules. With flexible templates (& parsers), it can also convert *code structure*.

Hence popular *standardized* functionalities and structures (like [`noConflict()`](https://github.com/anodynos/uRequire/tree/6d04decd63e/source/code/templates/ModuleGeneratorTemplates.coffee#L74-92)), no longer have to be *hand-crafted*. The less code u write, the less errors and barriers!

uRequire empowers a form of *declarative feature injection* for modules.
