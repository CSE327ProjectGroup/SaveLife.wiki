# Python Coding Standards
**1. The Code layout:**

This consists of Indentation, the maximum line length to be used, line breaks and blank lines, imports in python, and dunder names. Let’s discuss them with examples.

**a. Imports, Blank Lines, and the Indentations**

The import should be in a particular sequence. At first, the standard libraries, then the third party, and at the last, the local libraries should be imported. If you only need a single function/class from the import, do an absolute import. It makes your code much cleaner, more accurate, and easy to identify. Don’t forget to add a space between different types of imports.

There should be two blank lines surrounding classes and top-level functions. The methods inside of the class should be surrounded by a single blank line only. The preferred method of indentation is spaces, the 4 spaces indentation is accepted and accurate, but still, most people prefer tab indentation. Please keep in mind not to mix both spaces and tabs for indentation.

**For Example:**

<img width="491" alt="Example1" src="https://user-images.githubusercontent.com/94125079/164046687-07144100-d537-43af-95b5-b53f348e28c8.png">





**b. The length of the Line and the Line Breaks**

The length of the line should not be greater than 79 characters. In the case of docstrings and comments where a block of text is large, it is limited to 72 characters. For long multiple case statements, the backslashes are permissible. For using log statements with binary operators, python suggests breaking the formula line before the binary operator for better readability.

**For Example:**

<img width="543" alt="Example2" src="https://user-images.githubusercontent.com/94125079/164046765-156fe9d7-d457-47d1-b058-cd041bfdc867.png">


**2. Whitespaces, Trailing Commas, and String Quotes:**

One should avoid extra white spaces, there must be a single white space around both sides of an operator, one after the comma and none inside opening or closing of parenthesis. Both single quotes and double quotes are acceptable in python, you should use both if you need quotes inside quotes to avoid syntax error and extra backslash.

**For Example:**

<img width="514" alt="Example3" src="https://user-images.githubusercontent.com/94125079/164046831-f1e66d19-3af2-4c00-96d6-0f88440a514a.png">




**3. Naming Conventions:**

Use grammatically correct variable names, the class name should start with an uppercase and must follow camelCase convention If more than two words are to be used. In the same way, a function name should be joined with an underscore, and it must be lowercase. In method arguments, always use self as the first argument to declare an instance variable. In the same way, use ‘cls’ for the first argument for the class method. If the function name clashes with a reserved argument, use an underscore instead of a wrong spelling. Constants are declared in all capital letters.

**For Example:**

<img width="554" alt="Example4" src="https://user-images.githubusercontent.com/94125079/164047004-52240ccb-257c-4e11-9fb9-f1846df05c62.png">


