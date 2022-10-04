Dern currently does not support loops, but you can use [Functions](Functions) with recursion to get a similar effect. <br>
In the future when Dern supports Lambdas you could use function callbacks as an effective replacement for standard loops when using recursion.

## Examples (Recursion)
*Example taken from [Functions#other-examples](Functions#other-examples).*
```dern
func printNumLoop($number: n) -> $void {
    if (n < 0) {
        return;
    }

    printNumLoop(n - 1);
    print(n);
}

printNumLoop(9);
```
### Bi-Directional Loop
If you want a bi-directional loop, you may use this loop, which has `start` (inclusive) and `end` (exclusive) as a parameters.<br>
Of course, you'd adapt to use these in a way more suitable to your use case
```dern
func loop($number: index, $number: end) -> $void {
    if (index == end) {
        return;
    }

    var step = 1;
    if (index > end) {
        step = -step;
    }

    print(index);
    loop(index + step, end);
}
```
Using this code, running `loop(2, 6)` and `loop(7, 3)` would give these 2 outputs:<br>
1\)
```
2
3
4
5
```
2\)
```
7
6
5
4
```