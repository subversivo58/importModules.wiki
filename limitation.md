## TL;DR:

Okay, get the kids out of the room!
If everything was wonderful, you wouldn't be here 😝


-----


## Scope limits

ES6 modules have their own scope, and reside in an intermediate layer between the `global` scope and the rest of the lower scopes.

Imagine the following module:


```javascript
// module-duck.js
export default function duck() {
    console.log('quack')
}

export let its = 'coll'
```

When making the following call:


```javascript
import DefaultModule, * as RestModuleProperties from 'path/to/module-duck.js'
```

You will not find them in any global scope, when trying to do the example below:


```javascript
console.log(window.DefaultModule)
console.log(self.DefaultModule)
console.log(globalThis.DefaultModule)
```

You will see that the output on the console is `undefined`


```console
undefined
undefined
undefined
```


Basically modules are objects and their names (import by assignment) behave as const and are mapped by `Symbol()` obects identifiers.

As it is not possible to reproduce this in the same scope hierarchy, this library uses a dollar sign (**$**) as a scope identifier. Basically an object that will receive all adjacent imports.

At this point the library behaves very close to dynamic imports with the difference of having a referrer at the top level scope ($)

Any call to the module in question passes through the object ($) since now the reference to the module or its properties are at this point the property identifiers of the anchor object ($)


```javascript
$.DefaultModule() // output to console: quack
```


The anchor object is actually a `Proxy()` with `getter` and `setter` properties that throws errors if a called property does not exist or if there is an attempt to modify an existing property.

```javascript
/**
 * Mapping exportable ES6 module functions whith "$" (dollar sign) `Object`
 * Note: there is no way to "hoisting" these objects to scope without polluting global variables
 */
const $ = new Proxy({}, {
    get: function(obj, prop) {
        if ( prop in obj ) {
            return obj[prop]
        }
        throw new ReferenceError(`${prop} is not defined`)
    },
    set: function(obj, prop, val) {
        if ( prop in obj ) {
            throw new TypeError('Assignment to constant variable.')
        }
        return Reflect.set(...arguments);
    }
})
```

At the end of loading the modules, after adding them to the anchor, it will be marked to not receive extensions:

```javascript
Object.preventExtensions($)
```


-----



## Nested dependencies:

Dependencies or nested dependencies are not supported (yet)

If the script contains an `import` expression, a generic syntax error will be thrown, teh snippet bellow describle this:


```javascript
throw new SyntaxError("Unexpected expression 'import' ... nested dependencies are not supported (yet) - @see: https://github.com/subversivo58/importModules/wiki/limitation#nested-dependencies'")
```


Get involved in this [issue](https://github.com/subversivo58/importModules/issues/1) question to find a solution ... all help is welcome