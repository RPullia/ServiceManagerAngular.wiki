# TypeScript Basics Documentation

This documentation page provides an overview of basic TypeScript concepts, syntax, and examples. Understanding these fundamentals is crucial for effective TypeScript development.

## Types

In TypeScript, the concept of types is fundamental to ensuring type safety and providing a structured approach to variables and data. Let's delve deeper into the basics of types, and explore the special types any and unknown.

```typescript
let message: string = 'Hello, TypeScript!';  // String
let count: number = 42;                        // Number
let isTrue: boolean = true;                     // Boolean
let values: number[] = [1, 2, 3];               // Array of numbers
```
### `any` Type

The `any` type is a powerful but less restrictive type that can represent any data type. It allows for flexibility but may lead to runtime errors if not used cautiously.

```typescript
let dynamicValue: any = 'Hello, TypeScript!';
dynamicValue = 42;  // No compilation error
```

### `unknown` Type

The `unknown` type is a safer alternative to `any`. Variables of type `unknown` require explicit type-checking before performing operations on them. It provides a level of type safety without sacrificing flexibility.

```typescript
let userInput: unknown = 'Hello, TypeScript!';

// Type-checking before using the variable
if (typeof userInput === 'string') {
  let stringLength: number = userInput.length;
}
```

### Choosing Between `any` and `unknown`

- Use `any` when you need maximum flexibility and are confident about the data type.
- Use `unknown` when you want flexibility but need to perform type-checking before certain operations for increased safety.

## Operators

Characters like `=>`, `===`, and `=` have specific meanings in TypeScript and JavaScript. Let's break down each one:

1. **Arrow Function (`=>`):**
   - The arrow function expression, denoted by `=>`, is a concise way to write anonymous functions.
   - It provides a more compact syntax compared to traditional function expressions.
   - It inherits the `this` value from its enclosing scope (lexical scoping).
   - Examples:

     ```typescript
     // Traditional function expression
     let add = function(x, y) {
       return x + y;
     };

     // Arrow function expression
     let addArrow = (x, y) => x + y;
     ```

2. **Strict Equality (`===`):**
   - The strict equality operator (`===`) compares two values for equality without performing type coercion.
   - Both the value and the type must be the same for the comparison to evaluate to `true`.
   - It is often recommended over the loose equality operator (`==`) to avoid unexpected type conversions.
   - Examples:

     ```typescript
     5 === 5;        // true
     '5' === 5;      // false (different types)
     ```

3. **Assignment Operator (`=`):**
   - The assignment operator (`=`) is used to assign a value to a variable or property.
   - It initializes or updates the value of the variable or property on the left side with the value on the right side.
   - Examples:

     ```typescript
     let x = 10;      // Assigns the value 10 to the variable x
     let y = x + 5;   // Assigns the result of the expression x + 5 to the variable y
     ```

4. **Curly Braces (`{}`):**
   - Used to define blocks of code and to create objects.

     ```typescript
     // Block of code
     if (condition) {
       // code to execute
     }

     // Object literal
     let person = { name: 'John', age: 30 };
     ```
5. **Square Brackets (`[]`):**
   - Used to define arrays and access elements by index.

     ```typescript
     // Array
     let numbers = [1, 2, 3];

     // Accessing array elements
     let firstNumber = numbers[0];
     ```

6. **Parentheses (`()`):**
   - Used for function invocation and to control the order of operations.

     ```typescript
     // Function invocation
     function greet(name: string): string {
       return `Hello, ${name}!`;
     }

     // Order of operations
     let result = (5 + 3) * 2;
     ```

7. **Semicolon (`;`):**
   - Used to terminate statements in TypeScript and JavaScript.

     ```typescript
     let x = 10;  // Statement terminated by a semicolon
     ```

8. **Comma (`,`):**
   - Used to separate items in a list, such as function arguments or array elements.

     ```typescript
     // Function arguments
     function add(x: number, y: number): number {
       return x + y;
     }

     // Array elements
     let colors = ['red', 'green', 'blue'];
     ```

9. **Dot (`.`):**
   - Used to access properties and methods of objects.

     ```typescript
     // Accessing object properties
     let person = { name: 'Alice', age: 25 };
     let personName = person.name;
     ```

10. **Colon (`:`):**
   - Used in type annotations and object literals.

     ```typescript
     // Type annotation
     let age: number = 30;

     // Object literal with types
     let person: { name: string, age: number } = { name: 'Bob', age: 40 };
     ```

11. **Question Mark (`?`):**
   - Used in TypeScript to indicate optional properties in types and function parameters.

     ```typescript
     // Optional property
     interface Person {
       name: string;
       age?: number;
     }
     ```


## Variables

Variables in TypeScript can be declared using `let`, `const`, or `var`:

```typescript
let variable1: string = 'TypeScript';
const constantValue: number = 100;
var oldVariable: boolean = false;
```
In TypeScript (and JavaScript), `var`, `let`, and `const` are used to declare variables, but they have different behaviors and use cases. Here's a breakdown of when to use each:

1. **`var`:**
   - **Scope:** `var` has function scope, meaning it is only scoped to the function it is declared in. If declared outside any function, it has global scope.
   - **Reassignment:** Can be reassigned and redeclared within the same scope.
   - **Hoisting:** Gets hoisted to the top of its scope during compilation.

   ```typescript
   function exampleVar() {
     if (true) {
       var x = 10;
     }

     console.log(x); // 10 (accessible outside the block)
   }
   ```

   **When to use:** Generally, it's recommended to avoid using `var` in modern TypeScript/JavaScript due to its quirks. Use `let` or `const` instead.

2. **`let`:**
   - **Scope:** `let` has block scope, meaning it is limited to the block (enclosed in curly braces) where it is declared.
   - **Reassignment:** Can be reassigned within the same scope, but not redeclared.
   - **Hoisting:** Gets hoisted to the top of its block during compilation.

   ```typescript
   function exampleLet() {
     if (true) {
       let y = 20;
     }

     // console.log(y); // Error: 'y' is not defined (out of scope)
   }
   ```

   **When to use:** Use `let` when you need to reassign the variable, and its scope is limited to a block.

3. **`const`:**
   - **Scope:** `const` also has block scope.
   - **Reassignment:** Cannot be reassigned after initialization. It must be assigned a value when declared, and that value cannot be changed.
   - **Hoisting:** Behaves similarly to `let` regarding hoisting.

   ```typescript
   function exampleConst() {
     const z = 30;
     // z = 40; // Error: Cannot assign to 'z' because it is a constant.
   }
   ```

   **When to use:** Use `const` when you want to declare a constant value that shouldn't be reassigned. This is particularly useful for declaring constants, such as configuration values or fixed values in your code.

**Best Practice:**
- Prefer using `const` by default unless you know the variable will be reassigned.
- If you need to reassign a variable, use `let`.
- Avoid using `var` in modern TypeScript/JavaScript.

Adhering to these guidelines helps in writing more predictable and maintainable code.
## Arrays

Arrays can be defined using square brackets, and you can use various array methods:

```typescript
let numbers: number[] = [1, 2, 3, 4, 5];
let fruits: Array<string> = ['apple', 'banana', 'orange'];
```
Arrays in TypeScript (and JavaScript) come with a variety of built-in methods that allow you to manipulate and work with array elements. Here are some common methods:

### Iteration Methods

1. **`forEach`:**
   - Iterates over each element in the array and executes a callback function.

   ```typescript
   let numbers: number[] = [1, 2, 3, 4];
   numbers.forEach((num) => console.log(num));
   ```

2. **`map`:**
   - Creates a new array by applying a function to each element of the original array.

   ```typescript
   let doubledNumbers = numbers.map((num) => num * 2);
   ```

3. **`filter`:**
   - Creates a new array with elements that pass a certain condition.

   ```typescript
   let evenNumbers = numbers.filter((num) => num % 2 === 0);
   ```

### Aggregation Methods

4. **`reduce`:**
   - Applies a function to each element of the array to reduce it to a single value.

   ```typescript
   let sum = numbers.reduce((acc, num) => acc + num, 0);
   ```

5. **`some`:**
   - Checks if at least one element in the array satisfies a condition.

   ```typescript
   let hasEven = numbers.some((num) => num % 2 === 0);
   ```

6. **`every`:**
   - Checks if all elements in the array satisfy a condition.

   ```typescript
   let allPositive = numbers.every((num) => num > 0);
   ```

### Transformation Methods

7. **`slice`:**
   - Returns a shallow copy of a portion of an array.

   ```typescript
   let subset = numbers.slice(1, 3);
   ```

8. **`splice`:**
   - Changes the contents of an array by removing or replacing existing elements and/or adding new elements.

   ```typescript
   numbers.splice(2, 1, 10, 11); // Removes 1 element at index 2 and adds 10 and 11
   ```

### Searching and Sorting Methods

9. **`indexOf` and `lastIndexOf`:**
   - Returns the index of the first (or last) occurrence of a specified value in an array.

   ```typescript
   let index = numbers.indexOf(3);
   let lastIndex = numbers.lastIndexOf(3);
   ```

10. **`find` and `findIndex`:**
    - Returns the first element (or index) in an array that satisfies a provided testing function.

    ```typescript
    let found = numbers.find((num) => num > 2);
    let foundIndex = numbers.findIndex((num) => num > 2);
    ```

11. **`sort`:**
    - Sorts the elements of an array in place.

    ```typescript
    numbers.sort((a, b) => a - b); // Sort in ascending order
    ```

### Additional Methods

12. **`concat`:**
    - Joins two or more arrays and returns a new array.

    ```typescript
    let combined = numbers.concat([5, 6]);
    ```

13. **`includes`:**
    - Determines whether an array includes a certain value.

    ```typescript
    let includesThree = numbers.includes(3);
    ```

14. **`reverse`:**
    - Reverses the elements of an array in place.

    ```typescript
    numbers.reverse();
    ```

These are just some of the many methods available for working with arrays in TypeScript. Depending on your specific use case, you might find other array methods that suit your needs. Refer to the [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) for a comprehensive list and detailed documentation on array methods.

## Tuples

Tuples allow you to express an array where the type of a fixed number of elements is known:

```typescript
let person: [string, number] = ['John Doe', 30];
```

## Functions

Functions can have typed parameters and return values:

```typescript
function add(x: number, y: number): number {
  return x + y;
}

let result: number = add(5, 10);
```

## Classes

Classes provide a way to create objects with properties and methods:

```typescript
class Animal {
  name: string;

  constructor(name: string) {
    this.name = name;
  }

  makeSound(): void {
    console.log('Some generic sound.');
  }
}

let cat: Animal = new Animal('Fluffy');
cat.makeSound();
```

## Interfaces

Interfaces define contracts for objects, specifying the structure and types of their members:

```typescript
interface Person {
  name: string;
  age: number;
}

let student: Person = { name: 'Alice', age: 25 };
```

## Enum

Enums provide a way to create named constant values:

```typescript
enum Color {
  Red,
  Green,
  Blue
}

let selectedColor: Color = Color.Green;
```

## Type Casting

Type casting allows you to convert a variable from one type to another:

```typescript
let userInput: any = 'Hello, TypeScript!';
let stringLength: number = (<string>userInput).length;
```

## Conclusion

This documentation covers the basic TypeScript concepts, including types, variables, arrays, tuples, functions, classes, interfaces, enums, and type casting. These fundamentals provide a solid foundation for building scalable and maintainable TypeScript applications. For more detailed information, refer to the [official TypeScript documentation](https://www.typescriptlang.org/docs/).