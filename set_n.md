*set_n* is the extension of [set_1](set_1)  
it stores all return values in the variables _1 to _9. This allows multiple return values to be processed efficiently without temporary local variables.

```
if set_n(fun(...)) and _1=="foo" and _2=="bar" then
    -- use _1 ... _9
end
```
This stores all return values of fun() in _1 to _9 and allows direct conditional checks or usage.

## Advantages of set_1 and set_n

- Avoids unnecessary variables  
_1 to _9 are directly available, eliminating the need for local variables.
- More compact and readable code  
No extra assignments, just direct access to return values.
- Immediate availability  
_1 to _9 are accessible right after calling set_n().
- Ideal for functions with multiple return values  
set_n makes it easy to handle functions returning multiple values.

## Best Practices
- Use set_1(expression) when dealing with a single return value.
- Use set_n(expression) when dealing with multiple return values.
- _1 to _9 should be used immediately after calling set_1 or set_n.
- Avoid checking set_n() twice, as values are already stored.

## Conclusion
set_1 and set_n significantly improve code clarity and efficiency by reducing unnecessary variables and providing direct access to function return values. This makes Lua scripting more streamlined and readable.