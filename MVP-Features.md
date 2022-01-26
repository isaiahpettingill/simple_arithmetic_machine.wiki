# MVP Features

The initial release of this project contains some core functionality. It is documented here and will be split out into other sections later.

## Repl

When you launch the program from the terminal, using `./sam` on linux and `./sam.exe` on Windows, it should instantiate a REPL. You should be able to input any valid expression and see the result displayed in the standard output.

## Basic Operations

SAM supports addition, subtraction, multiplication, division, parentheses, exponents, and modulus operators.

Operator precedence is implemented using a [shunting-yard algorithm](https://en.wikipedia.org/wiki/Shunting-yard_algorithm).

Operator precedence is as follows:
1. Anything in parentheses 
2. Exponents (`**` operator. e.g., `2 ** 4` is two to the power of four)
3. Multiplication (`*`), Division (`/`), Modulus (`%`)
4. Addition (`+`), Subtraction (`-`)

Additionally, the negation operator ( `-`, as in `-1`), takes top precedence in nearly any scenario.

e.g., 
```
1 + 2 * 2 
```
>> `5`

```
1 + -2 * 2
```
>> `-3`

```
3 * (2 + 2) / 2 ** 2
```
>> `3`

Modulus takes the remainder of a division. e.g., `14 % 10` = `4`

## Variables

Variables are declared with the following syntax
`name = value`
e.g., `x = 10`

Variables may be re-declared in any scope. Names are resolved from the current scope backwards. The default value for any variable is `0`. Undefined references are not reported. This may change in the future.

A number of built-in values exist. They cannot be overwritten. They are as follows
`pi` = 3.1415...
`e` = 2.71828...
`G` = 6.674×10−11 m3⋅kg−1⋅s−2
`tau` = 2 * pi
`true` = 1
`false` = 0

## Functions
There are a number of built-in functions. This set will expand over time. 
You can call any of them like this `f(input)` or with more parameters `f(input1, input1)`
Function calls have top priority over other operators.

`cos(pi/3)` = 0.5
`log_base(100, 10) * 2` = 4 

The current set of predefined functions is as follows:
- sin(x) / asin(x)
- cos(x) / acos(x)
- tan(x) / atan(x)
- ln(x)
- log(x) -- log base 10
- log_base(x, base)
- sqrt(x) -- square root

### Defining Functions
Users can define functions. In the MVP release, functions must be on a single line.
The syntax is as follows

`f(param, param, params...) = Expression`
e.g.,

`add(x, y) = x + y`
`Y(x) = x**2 + 2*x + 3`

Graphing functions is a planned feature.

## Boolean Operations

In order to compose logic checks and branching code, the following boolean operations are supported.

`true` is an alias for `1`
`false` is an alias for `0`
Therefore boolean operations rely only on checks that things are not equal to zero. In other words, any non-zero value is resolved to true in a branching case.

The following operators are supported, in this order of precedence
1. Boolean Unary Not (`!`). e.g., `!0` = `1`; `!213` = `0`.
2. Greater Than `>`, Less Than `<`, Less Than/Equal `<=`, Greater Than/Equal `>=`, Equal `==`, Not Equal `<>`
3. Boolean And `&&` (both sides are not zero), Boolean Or `||` (at least one side is not zero)

The c-like ternary conditional operator is also supported
Syntax is `term ? term : term`
e.g., `1 == 2 ? 1 : 0` returns `0`
Ternary operators have 100% precedence.

## Bitwise Operations

Along with basic and boolean operations, SAM supports bitwise operations for computer science computation scenarios.

They have the following syntax and precedence
1. Unary Bitwise Compliment. Reverses all bits. `~` (`~1` = `-2`).
2. Bitwise Left Shift (`<<`) and Right Shift (`>>`) 
3. Bitwise And (`&`)
4. Bitwise Xor (`^`)
5. Bitwise Or (`|`)

Binary, Octal, and Hexadecimal inputs are allowed in the following forms
`0b01010101` -- binary
`0o07143` -- octal
`0xFa123` -- hex
