# Basic of Programming.

Topics - 

1. Compiler
2. Interpreter
3. Sample Cpp Program
4. How data is stored on memory ?
5. Type conversion and Type Casting



## 1. Compiler

A compiler is a special program that translates code written in a programming language (like C, C++, or Java) into machine code (binary) that a computer can understand and execute.

## 2. Interpreter

An interpreter is a program that reads and executes code line by line, instead of compiling it all at once like a compiler does.


### Interpreter vs Compiler
| Feature | Interpreter | Compiler | 
|---------|-------------|----------|
| Execution | Executes code line by line | Translates entire code at once before execution |
| Speed (at runtime) | Slower (translates during execution) | Faster (already translated) |
| Error Handling | Stops immediately at the first error | Shows all errors after compiling |
| Output | No separate file generated | Creates an executable file (e.g., .exe, .class) |
| Development | Easier to debug and test | Better for large-scale, performance-critical apps |
| Examples of Languages | Python, JavaScript, Ruby, PHP | C, C++, Go, Rust |
| Translation | Done every time the program runs | Done once, then can run many times |


## 3. Sample Cpp Program

```
#include <iostream>

using namespace std ;

int main () {
    
    cout << " Working Fine " << endl ; 
}
```

**iostream** - Library where keywoards were defined like - cout , cin etc.

**using namespace std** - We wants to use the standard namespaces.

**endl** - New Line.


### DataType

A data type is a classification that tells a program or computer what kind of data is being used.

![Datatype](/screenshots/1_Datatype.png)


#### For Cpp - 

| Data Type | Size (in bits) | Size (in bytes) |
| --------- | -------------- | --------------- |
| `bool`    | 8              | 1               |
| `byte`    | 8              | 1               |
| `char`    | 8              | 1               |
| `short`   | 16             | 2               |
| `int`     | 32             | 4               |
| `long`    | 64             | 8               |
| `float`   | 32             | 4               |
| `double`  | 64             | 8               |


We can identify the size using sizeof method.

```
cout << sizeof(int) ;
```


## 4. How data is stored on memory ?

### For Char

Suppose we have - 

```
char ch = 'a' ;
```

![Binary of Char](./screenshots/binaryOfChar.png)



### For Int
Suppose we have - 

```
int a = 4 ;
```

![Binary Representation](./screenshots/binaryRepresentation.png)


### For Negative Numbers

First digit of Binary Representation defines whether number is positive or negative.

if 1st digit is 0 → Positive.

if 1st digit is 1 → Negative.

```
int a = -5 ;
```

![Negative No](./screenshots/negativeNo.png)

To Display the Negative Number stored in memory - 

![Display Negative No](./screenshots/displayNegative.png)


## 5. Type Conversion

### Type Conversion (Implicit)

The compiler automatically converts a smaller data type to a larger one.

```
int a = 10;
double b = a;  // int to double automatically
```


### Type Casting (Explicit)

You explicitly tell the compiler to convert a data type.

```
double x = 9.78;
int y = (int) x;  // double to int manually
```