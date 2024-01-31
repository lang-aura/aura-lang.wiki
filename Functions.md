## Declaration
Functions can be declared with the `fn` keyword, like so:
```
fn f() { ... }
```
In this case, the function `f` is declared with no parameters, and it does not return a value. Parameters are specified with the parameter's name and type separated by a `:`, and they can be declared inside the parentheses after the function's name:
```
fn f(i: int, s: string) { ... }
```
Return types are declared with an `->` and the return type following the function's parameter list:
```
fn f(i: int) -> string { ... }
```
Return types are not required to be just a single value. Instead, functions can return tuples containing multiple values. It is important to note that tuples in Aura are not first-class data structures. Function return values are the only context in which tuples may be used.
```
fn f(i: int) -> (string, error) { ... }
```

When declaring a return type, all code paths of the function's body must return a value matching the type of the function's signature. Values are returned from a function via the `return` keyword, like so:
```
fn f() -> int {
    return 5
}
```
## Default Values
Parameters in a function declarations can include default values like so:
```
fn f(i: int = 5) { ... }
```
In this case, the function `f` can be called one of two ways:
```
f(6)
```
will set the value of the parameter `i` to `6`, and
```
f()
```
will set the value of the parameter `i` to its default value of `5`. Default values must be literal values (i.e. `1` or `"Hello world"`). Supplying, for example, a variable as a default value will result in a parsing error.
## Anonymous Functions
Functions are not required to have a name, in which case they are called anonymous functions, and they are declared in the same way as named functions, just without a name.
```
fn(i: int) -> string { ... }
```
Because they don't have a name, anonymous functions must be assigned to a variable to be called later:
```
f := fn(i: int) -> string { ... }

f(5)
```
## Call
Functions can be called by appending a set of parentheses after the function's name. If the function requires any parameters, they are passed in between the parentheses.
```
fn f(i: int, s: string) { ... }

f(5, "Hello world")
```
The function's arguments can be passed in either via position, as above, or via name, like so:
```
f(s: "Hello world", i: 5)
```
When passing in arguments via name, the arguments can be supplied in a different order than they were originally declared. Positional arguments cannot be mixed with named arguments -- they all must be one or the other.