### Implicit global variables

    function test(){
        var a = b = 0;
    }

This creates a global variable `b`, assigns the value 0 and then creates a local variable `a` and assigns the value of `b` to it.
```
 b = 0;
 var a = b;
```

### IIFE (iffy)

An immediately-invoked function expression (or IIFE, pronounced "iffy") is a JavaScript programming language idiom which produces a lexical scope using JavaScript's function scoping.

It executes immediately after it’s created.

IIFE can be used to avoid variable hoisting from within blocks, protect against polluting the global environment and simultaneously allow public access to methods while retaining privacy for variables defined within the function.

    (function () {
	    // iffy body
    })();

### Function Expression

    var myFunction = function [name]([param1[, ...]]) {  
       statements;  
    };

A function expression is very similar to and has almost the same syntax as a function statement. The main difference between a function expression and a function statement is the function name, which can be omitted in function expressions to create anonymous functions. A function expression can be used as a IIFE (Immediately Invoked Function Expression) which runs as soon as it is defined. 
  - Function objects are first class
  - Name is optional
  - Produces an instance of a function object
  - Inherits from Function.prototype