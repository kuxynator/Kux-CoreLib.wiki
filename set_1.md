*set_1* is an ingenious optimization that enhances Lua. It avoids the need for superfluous temporary variables and makes the code clearer and more efficient. Especially in Lua, where there is no direct multiple return to a global variable, this is a clean solution to process values immediately.

Instead of:

```
local result = fun(...)
if result then
    -- use result
end
```
you simply have:
```
if set_1(fun(...)) then
    -- use _1
end
```
This not only saves lines of code, but also the effort of thinking. Using set_1 shows that you have thought through your code. 💪

alias: set_2, set_3, ... set_9  
see also: [set_n](set_n)