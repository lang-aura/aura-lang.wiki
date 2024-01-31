## The `result` type

A `result` type is a compound type that can contain either a success value or a failure value. It cannot contain both a success value and a failure value at the same time; instead, it will contain one or the other. The `result` type is notated like so:
```
result[string]
```
This represents a `result` type whose success value will be a string. When notating a `result` type, you do not need to specify the failure type because, at least for now, Aura only contains one error type, so the failure type is inferred to be Aura's built-in `error` type.

When returning a success value, we can return a "raw" value matching the type of the result's success type. As an example:
```
fn f() -> result[string] {
    return "Hello world"
}
```
We can also return an error as the result's failure type:
```
fn f() -> result[string] {
    return err("Helpful error message")
}
```
In this case, we can return an error value with the `err` function because the `result` type can contain either a success value (in this case,  a string) or an error value.

## The `error` type

Aura provides a first-class `error` type. A new error can be instantiated calling the built-in function `err`, like so:
```
err("Helpful error message")
```
The `err` function is included in Aura's prelude, meaning it can be called as if it had been declared in the local scope, without a module name preceding it.

## The `check` keyword
Functions can return an error as a first-class value, and function return types in Aura can be tuples (i.e. `(string, error)`). Instead of manually checking the value of a returned error type, the `check` keyword can help streamline error handling in Aura. The `check` keyword can be used in situations where a user-defined function has a return type of `error` and a function call inside the user-defined function also has a return type of `error`. An example might look like this:
```
fn f() error {
    ...
    check maybe_returns_error()
    ...
}
```
In this case, if `maybe_returns_error` does, in fact, return an error, the `check` keyword will ensure that the error returned by `maybe_returns_error` is automatically returned from `f`. Otherwise, `f`'s execution will continue to the next line.