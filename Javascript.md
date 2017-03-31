### Implicit global variables

    function test(){
        var a = b = 0;
    }

This creates a global variable `b`, assigns the value 0 and then creates a local variable `a` and assigns the value of `b` to it.

 `b = 0;`  
 `var a = b;`