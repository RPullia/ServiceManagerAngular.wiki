# Observables in TypeScript

## Introduction

Observables play a crucial role in modern web development, providing a powerful way to handle asynchronous operations, such as handling events, making HTTP requests, and managing data streams. In TypeScript, observables are commonly used with libraries like RxJS. This wiki page aims to provide an introduction to observables, how to declare them, and how to use them effectively in TypeScript.

## What are Observables?

An observable is a representation of a stream that can emit a sequence of values over time. Observables are a part of the reactive programming paradigm, allowing you to work with asynchronous data and events in a more declarative and composable way.

## Declaration of Observables

### Creating Observables

1. **Using `Observable` Constructor:**
   ```typescript
   import { Observable } from 'rxjs';

   const myObservable = new Observable((observer) => {
     observer.next('Hello');
     observer.next('World');
     observer.complete();
   });
   ```

2. **From an Array or Iterable:**
   ```typescript
   import { from } from 'rxjs';

   const arrayObservable = from([1, 2, 3, 4, 5]);
   ```

3. **From an Event:**
   ```typescript
   import { fromEvent } from 'rxjs';

   const button = document.getElementById('myButton');
   const clickObservable = fromEvent(button, 'click');
   ```

## Subscribing to Observables

To receive and handle the values emitted by an observable, you need to subscribe to it.

```typescript
myObservable.subscribe({
  next: (value) => console.log(value),
  error: (error) => console.error(error),
  complete: () => console.log('Observable completed'),
});
```

## Operators

RxJS provides a wide range of operators that allow you to transform, filter, and combine observables. Some common operators include `map`, `filter`, `mergeMap`, and `combineLatest`.

```typescript
import { of } from 'rxjs';
import { map, filter } from 'rxjs/operators';

const source = of(1, 2, 3, 4, 5);

source.pipe(
  filter((value) => value % 2 === 0),
  map((value) => value * 2)
).subscribe((result) => console.log(result));
```

## Handling Errors

Observables provide an elegant way to handle errors using the `error` callback in the subscription or the `catchError` operator.

```typescript
myObservable.subscribe({
  next: (value) => console.log(value),
  error: (error) => console.error(error),
  complete: () => console.log('Observable completed'),
});
```
In TypeScript and many other programming languages, the `$` character in variable names is often used as a convention to indicate that the variable is of type Observable or that it holds asynchronous data. This convention is commonly associated with reactive programming patterns and frameworks like RxJS.

In your specific example:

```typescript
appState$: Observable<AppState<CustomResponse>>;
```

- `appState$`: This variable is of type `Observable`. The `$` at the end suggests that it's an observable, following the convention used in many reactive programming libraries like RxJS.

- `Observable<AppState<CustomResponse>>`: This denotes the type of data that the observable (`appState$`) emits. It's an observable of `AppState` instances, where `AppState` is a generic type parameterized with `CustomResponse`.

The `$` character doesn't have a special meaning in the TypeScript language itself; it's more of a naming convention to make it clear that a variable is an observable. This convention helps developers quickly identify which variables are observables and promotes consistency in codebases that use reactive programming principles.

It's important to note that using `$` is just a convention, and you can choose other naming conventions that make sense in your context. The primary goal is to have clear and understandable code, and naming conventions play a significant role in achieving that goal.

## Conclusion

Observables are a powerful tool for handling asynchronous operations in TypeScript. By understanding how to declare and subscribe to observables, as well as leverage operators and error handling, you can build more scalable and maintainable applications that handle asynchronous events and data streams effectively. Refer to the [RxJS documentation](https://rxjs.dev/) for a comprehensive guide to working with observables and reactive programming.