# Define a class and create an instance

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
# Method environment
You might have noticed, *in the above example*, a strange table like this: `{print = print;}`. This is the method environment *extension* table. By default all the methods have very limited access. For a simple class, that does not extend any other class, the environment table looks like this `{this={<the class instance>}, <upvalue name1>=<upvalue1>...}` 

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
* `this` table,
* `super` table (we will talk in more details later when we will discuss inheritance),
* method environment extension table (the first table in the class definition, or the table with index `[1]`,
* upvalues;

Also we have to understand that the method environment is shared across all the methods in the class (but it is different for methods that belong in different levels of the class hierarchy, but more on this later when we'll discuss the class inheritance)

## `this` table
It is a reference to the class instance itself. Simple as that, or as `this` :). Whatever field we define under this table is accessible to all other methods of the class as well as from outside. Whenever you type `this.x = 5;` think of it as you have defined a public field `x` with value `5`.

***Example***
```lua
ft.class.Test() {
    constructor = function()
        this.x = "Hello World!"
    end;
}
local instance = ft.class.Test();
print(instance.x);
```
***Output***
```
Hello World!
```

## Method environment extension table

* Capture and override global functions

This table is mostly used to capture functions defined in the global `_G` table so they can be accessed inside the methods of the class. This provide a very useful and convenient mechanism for sandboxing.

***Lets override the print function for the instances of this class only***
```lua
ft.class.Test() {
    {
        print = function(x) print "Hello " ... x; end;
    };
    foo = function(msg)
        print(msg);
    end;
}
local instance = ft.class.Test();
instance.print("World!");
print("World!");
```
***Output***
```
Hello World!
World!
```
you can see that the `print` function behavior is modified if accessed from inside the class methods, but it stays the same old `print` function when used from any other place in the code.
* static data

In the method extension table, if you add a table field, each instance will have the reference to the same table which means that the fields inside will be the same for each instance of the class. 

***Best shown with example***
```lua
ft.class.Test() {
    {
        print = print,
        staticData = {
            message = "Hello";
        }
    };
    constructor = function()
        print(staticData.message);
    end;
    modifyMessage = function(x)
        staticData.message = x;
    end;
}
local instance1 = ft.class.Test();
instance1.modifyMessage("World!");
local instance2 = ft.class.Test();
```
***Output***
```
Hello
World!
```
