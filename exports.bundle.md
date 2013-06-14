###  **exports.bundle**, a dependencies-injection mechanism:

A sexy new feature, `dependencies.exports.bundle` allows you to declare bundle-wide *global* dependencies. These are implicitely available in all your modules, without repeating the `require`s.

For example, if you use ['lodash', 'backbone', 'myLib', ...] in all your bundle modules, just use a `dependencies.exports.bundle: ['lodash', 'backbone', 'myLib']` and its saving you from having to require 'em in **every module of your bundle**.

If you want to have precise control over the variables that hold you modules, use this format:

    dependencies.exports.bundle: {
        'lodash': '_',
        'backbone': 'Backbone',
        'myLib': ['myLib', 'myLibOtherName']
       }

Most times, uRequire can discover the variable names, if its 'define'd even once in an AMD module!