# lua-oos (Object Oriented Scripting)
Fast and powerful OOP library for Lua. Generates simple classes without metatables. 

The code is readable and people with OOP experience will feel at home using it.

```lua
ft.class.Test() {
    -- capture global print
    {print = print};
    
    constructor = function()
        print("Hello World!")
    end;
}
local example1 = ft.class.Test();
```

## Features:
- Inheritance
- Constructors (base to top call order)
- Polymorphism via overloading (also allows access to base methods via super)
- Encapsulation (private and public access)
- Statics through upvalues
- Namespaces
- Sandboxing through customizable method environment
- Utilities such as: isclass, issubclass, issamebase, issame, isdifferent...

