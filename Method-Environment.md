***Let examine the code from the first example***
```lua
local ft = require "lib.oop"
ft.class.Test() {
    {print = print;};
    constructor = function()
        print("Hello World!")
    end;
}
local instance = ft.class.Test();
```
You might have noticed the strange table at the beginning of the class definition: `{print = print;}`. This is the method environment *extension* table. By default all the methods have very limited access and do not directly see the global `_G` table.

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
So by adding the method extension table at the beginning of the class (must be with index / or key '[1]') we can extend the method environment. There is a limitation on what can be in this table, only functions and tables (and classes, since they are basically tables). In the first example, by extending the method environment with the `print` function we got access to the global `print` function.

**Lets discuss a bit more about the method environment and how it is created**

The method environment is consisted of 4 different things or concepts:
* [`this`](../%60this%60-table) table,
* `super` table,
* [method environment extension table](../Method-environment-extension-table),
* upvalues;