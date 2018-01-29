You might have noticed, *when we first defined a class*, a strange table like this: `{print = print;}`. This is the method environment *extension* table. By default all the methods have very limited access. For a simple class, that does not extend any other class, the environment table looks like this `{this={<the class instance>}, <upvalue name1>=<upvalue1>...}` 

And yes `this` points to the class itself. This means that you can only access other fields defined in the class as well as upvalues. 

***Consequentially, this will fail:***
```lua
local ft = require "lib.oop"
ft.class.Test() {
    constructor = function()
        print("Hello World!")
    end;
}
local instance = ft.class.Test();
```
***Output***
```
[Error]  ?:-1: attempt to call a nil value (field 'print')
```
Method environment table can be extended, *as seen in the first example*, with the table with index `[1]`. You can extend it only with functions and tables (and classes, since they are basically tables). In the first example, by extending the method environment with the `print` function we got access to the global `print` function.

**Lets discuss a bit more about the method environment**

The method environment is consisted of 4 different things or concepts:
* [`this` table](../%60this%60-table)
* `super` table (we will talk in more details later when we will discuss inheritance),
* method environment extension table (the first table in the class definition, or the table with index `[1]`,
* upvalues;

Also we have to understand that the method environment is shared across all the methods in the class (but it is different for methods that belong in different levels of the class hierarchy, but more on this later when we'll discuss the class inheritance)
