### Capture and override global functions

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

### static data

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