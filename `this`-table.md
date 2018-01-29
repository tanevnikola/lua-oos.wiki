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