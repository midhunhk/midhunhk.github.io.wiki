### Implicit global variables

    function test(){
        var a = b = 0;
    }

This creates a global variable `b`, assigns the value 0 and then creates a local variable `a` and assigns the value of `b` to it.

 `b = 0;`  
 `var a = b;`

### IIFE (iffy)

An immediately-invoked function expression (or IIFE, pronounced "iffy") is a JavaScript programming language idiom which produces a lexical scope using JavaScript's function scoping.

It executes immediately after it’s created.

IIFE can be used to avoid variable hoisting from within blocks, protect against polluting the global environment and simultaneously allow public access to methods while retaining privacy for variables defined within the function.

    (function () {
	    // iffy body
    })();