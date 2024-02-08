**Angular Directives**

Angular directives are powerful components of Angular framework that allow you to extend the HTML vocabulary in your web application. They are special markers on DOM elements (such as attributes, elements, CSS classes, and comments) that tell Angular to attach a specified behavior to that DOM element or transform it into a new HTML template snippet. Directives can be categorized into three types: 

1. **Component Directives**: Components are the most common type of directive in Angular. They are directives with a template. A component directive defines a class that contains application data and logic, and an associated HTML template that determines how the data should be presented in the UI. Components encapsulate all the logic and HTML required for a specific part of the application, making them reusable and easy to manage.

2. **Attribute Directives**: Attribute directives are used to change the appearance or behavior of a DOM element. They are applied as attributes within HTML elements and typically modify the element's behavior or appearance based on certain conditions. Examples of attribute directives include `ngModel`, `ngStyle`, and `ngClass`. Attribute directives can also be created to provide custom functionality.

3. **Structural Directives**: Structural directives are responsible for HTML layout by manipulating the DOM elements. They shape or reshape the DOM's structure, typically by adding, removing, or manipulating elements based on certain conditions. Common examples of structural directives include `ngIf`, `ngFor`, and `ngSwitch`. These directives help in conditionally rendering elements or repeating them based on data.

**Key Features of Angular Directives:**

1. **Reusability**: Directives promote code reusability by encapsulating specific behaviors or functionalities into standalone components that can be reused across the application.

2. **Encapsulation**: Components encapsulate the presentation and behavior of a UI component into a single, self-contained unit, making it easier to manage and maintain.

3. **Extendibility**: Angular allows you to create custom directives to extend the framework's functionality according to your application's specific requirements.

4. **Declarative Syntax**: Directives are applied using a declarative syntax within HTML templates, making it easy to understand and maintain the code.

5. **Data Binding**: Directives facilitate data binding, allowing you to bind data from your component's class to the HTML template and vice versa.

**Example:**

```html
<!-- Component Directive -->
<app-custom-component></app-custom-component>

<!-- Attribute Directive -->
<input type="text" [(ngModel)]="name" appCustomDirective>

<!-- Structural Directive -->
<div *ngIf="isLoggedIn">
    Welcome, {{ username }}!
</div>
```

In the example above, `app-custom-component` represents a component directive, `appCustomDirective` represents an attribute directive, and `*ngIf` represents a structural directive.

Creating a directive in Angular involves creating a TypeScript class that implements the `Directive` decorator provided by Angular. Directives allow you to attach behavior to elements in the DOM or to create reusable components. Here's a step-by-step guide on how to create a directive in Angular:

### 1. Create a New Directive

First, use the Angular CLI to generate a new directive:

```bash
ng generate directive my-directive
```

This command will create a new TypeScript file (`my-directive.directive.ts`) in the `src/app` directory and update the `app.module.ts` file to declare the directive.

### 2. Implement the Directive

Open the generated `my-directive.directive.ts` file and implement your directive logic. The directive class should be decorated with `@Directive`, and you should define the selector to specify where the directive will be used in the HTML.

```typescript
import { Directive, ElementRef } from '@angular/core';

@Directive({
  selector: '[appMyDirective]'
})
export class MyDirectiveDirective {

  constructor(private elementRef: ElementRef) {
    // Access and manipulate the DOM element here if needed
    this.elementRef.nativeElement.style.backgroundColor = 'yellow';
  }

}
```

### 3. Add the Directive to a Module

Next, you need to declare the directive in an Angular module. Open the `app.module.ts` file and import the directive class. Then, add it to the `declarations` array in the `@NgModule` decorator.

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { MyDirectiveDirective } from './my-directive.directive'; // Import the directive

import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent,
    MyDirectiveDirective // Add the directive to the declarations array
  ],
  imports: [
    BrowserModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

### 4. Use the Directive in HTML

Finally, you can use the directive in your HTML templates by adding the selector attribute to the desired element.

```html
<div appMyDirective>
  This div will have the directive behavior applied.
</div>
```

### Conclusion

By following these steps, you can create custom directives in Angular to extend the behavior of your application. Directives are powerful tools for encapsulating DOM manipulation logic and creating reusable components that enhance the functionality and maintainability of your Angular application.

**Conclusion:**

Angular directives play a crucial role in extending HTML's capabilities and enhancing the functionality and maintainability of Angular applications. By leveraging the power of directives, developers can create dynamic, interactive, and reusable components that enhance the user experience and streamline development workflows.