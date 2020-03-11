## .NET
For .NET, the standard coding conventions as defined by Microsoft in this document will be followed.
Coding Convention Document link: (For more details)[https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions]

### Naming Conventions 
* Use this table as a guide:
* Where **PascalCase** = `VariableName`, **camelCase** = `variableName`.

| Object Name               | Notation   | Length | Plural | Prefix | Suffix | Abbreviation | Char Mask          | Underscores |
|:--------------------------|:-----------|-------:|:-------|:-------|:-------|:-------------|:-------------------|:------------|
| Class name                | PascalCase |    128 | No     | No     | Yes    | No           | [A-z][0-9]         | No          |
| Constructor name          | PascalCase |    128 | No     | No     | Yes    | No           | [A-z][0-9]         | No          |
| Method name               | PascalCase |    128 | Yes    | No     | No     | No           | [A-z][0-9]         | No          |
| Method arguments          | camelCase  |    128 | Yes    | No     | No     | Yes          | [A-z][0-9]         | No          |
| Local variables           | camelCase  |     50 | Yes    | No     | No     | Yes          | [A-z][0-9]         | No          |
| Constants name            | PascalCase |     50 | No     | No     | No     | No           | [A-z][0-9]         | No          |
| Field name                | camelCase  |     50 | Yes    | No     | No     | Yes          | [A-z][0-9]         | Yes         |
| Properties name           | PascalCase |     50 | Yes    | No     | No     | Yes          | [A-z][0-9]         | No          |
| Delegate name             | PascalCase |    128 | No     | No     | Yes    | Yes          | [A-z]              | No          |
| Enum type name            | PascalCase |    128 | Yes    | No     | No     | No           | [A-z]              | No          |


### Commenting Conventions
* Comments should only be written as necessary - this [article](https://medium.com/@navdeepsingh_2336/good-code-vs-bad-code-35624b4e91bc) does a good job of explaining when to / not use comments - "Good code comments explain why things are done, not what is done".
* Place the comment on a separate line, not at the end of a line of code.
* Begin comment text with an uppercase letter. End comment text with a period. 
* Insert one space between the comment delimiter (//) and the comment text, as shown in the following example: 

``// I will write good comments`` 👍 

``//i am bad at comments`` 👎   


### Layout Conventions
* Use default code editor (with smart indenting) 
* Write only one statement per line
* Add at least one blank line between method definitions and property definitions.
* Use parentheses to make clauses in an expression apparent, as shown in the following code.

## React

For React development, coding conventions defined by [Airbnb's styling guide](https://github.com/airbnb/javascript) will be followed.

### Components
Functional components will be used with an arrow function. 

```
 class Component extends React.Component {} 👎 
``` 

```
 function Component() {} 👎 
```

```
 const Component = () => {} 👍 
```

### Functions
Functions will be defined using arrows
```
 function DoSomething() {} 👎 
```

```
 const DoSomething = () => {} 👍
```

### Naming Conventions

#### Pascal Case
Custom Components:

`` const MyComponent = () => {} ``

Component/CSS Files: 

`` MyComponent.js ``

#### Camel Case

Fields:

 ``let isEmpty = true``

Functions: 

``const onClick = () => {}``

Normal JavaScript files:

 ``helperFunctions.js``

### Comments
`` /** **/ Higher level comments``

`` // In line comments ``

### Strings
Double quotes, not single: 

``import React from "react"``

