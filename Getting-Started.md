## Installing

1. Download the latest release from the releases page: https://github.com/kruthar/symbol/releases
2. Unpack the release anywhere on your machine
    ```
    tar -xf symbol-[version].tar.gz
    ```

## Hello Symbol!
Let's write your first Symbol script. What better first script then the classic Hello World! Symbol scripts can have any file extension but the convention is to use `.symb`. So, create a new file called `hello.symb` and write this single line to it:

```
println string Hello World! string
```

Hello World! in a single line, how cool is that? The `println` instruction does just just what it sounds like, it prints the following content followed by a newline. `Hello World!` is a string so it must be delimited before and after by the `string` keyword.

And that's it! Run your Symbol script from the location you unpack the Symbol release to.

```
bin/symbol hello.symb
> Hello World!
```

## The very basics
### Instructions
Symbol has no line delimiters, which means that each line in your Symbol scripts represents a single instruction. Instructions can perform actions such as `println` to print things to the console, `variable` to set variables, or `execute` to execute functions.

Check out the Instructions<TODO> page to see a more complete list of available instructions.

### SymbolObjects
SymbolObjects are the main objects you perform actions against with instructions. Today the list of object types is small but this will grow as Symbol matures.

#### Literal Types

* SymbolNumber - An all purpose number type that can represent integers as well as decimals.
* SymbolString - A general string representation.
* SymbolBoolean - True, False, and nothing in between.
* SymbolNull - For when you want to represent literally nothing.

#### Structure Types

* SymbolList - A general list type that can be an arbitrary size.

### Control Flow
What would you be able to accomplish without some control flow? Symbol provides several options for looping as well conditional routing... if statements. Today the list of control flow options is small but it will grow as Symbol matures.

* if - `if` blocks that support `else` as well as `if else`
* for - Traditional Java for loops with a slightly different syntax
* foreach - loop over Symbol Structure types
* while - conditional looping
