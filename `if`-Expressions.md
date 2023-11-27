`if` expressions in Aura are expressions capable of returning a value. They can be specified like so:
```
if true {
    ...
} else {
    ...
}
```
The condition does not need to be surrounded with parentheses. To return a value from an `if` expression, you can use the `yield` keyword. When returning a value, all branches must return a value of the same type.
```
result := if true {
    yield 0
} else {
   yield 1
}
```