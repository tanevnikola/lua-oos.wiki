To define a class use the `ft.class` functor. It provides a mechanism for chaining as much namespaces as needed without a limit. The name of the class is the whole name `ex: ft.class.example1.Test`. This will define the class under the `ft` framework. To make an instance simply invoke the class definition from any place that has access to the `ft` table.

***Lets define a class and then make a single instance***
```lua
local ft = require "lib.oop"

-- define the class ft.class.example1.Test
ft.class.example1.Test() {
    -- capture global print
    {print = print};
    
    constructor = function()
        print("Hello World!")
    end;
}
-- make an instance of the class
local instance = ft.class.example1.Test();
-- print the type of the instance (the utilities will be explained in more details in a separate section)
print(ft.type(instance));
```
***Output***
```
Hello World!
[class ft.class.example1.Test]
```

Unlike other OOP frameworks for Lua, this one is built with an idea that the `:` syntactic sugar creates more problems than solutions. For example, if the only way to have access to the class instance is by passing `this` (or `self`), then you have a problem if you accidentally omit to pass it or to use ':'. Of-course `:` is still valid and will pass the caller as the first argument to the method, so if you like it then freely use it. 
