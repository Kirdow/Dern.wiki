If Statement are a crucial role in making branches in your code.<br>

## Syntax
The current basic syntax is like this
1\)
```dern
if (<expression>) {
    <code>
}
```
2\)
```dern
if (<expression>) {
    <code>
} else {
    <code>
}
```
Take note that the way the if statement is run, is if `<expression>` evaluates to a non-zero number, the `if` clause runs, otherwise the `else` clause runs (if it exists).
## Examples
```dern
var age = 24;
if (age >= 18) {
    print("You can drive cars!");
} else {
    print("You cannot drive cars!");
}
```
This would yield this output.
```
You can drive cars!
```

There is currently no `elseif` implemented, but it will come later as `elif`.