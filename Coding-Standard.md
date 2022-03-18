# Python Coding Standards
**1. The Code layout:**

This consists of Indentation, the maximum line length to be used, line breaks and blank lines, imports in python, and dunder names. Let’s discuss them with examples.

**a. Imports, Blank Lines, and the Indentations**

The import should be in a particular sequence. At first, the standard libraries, then the third party, and at the last, the local libraries should be imported. If you only need a single function/class from the import, do an absolute import. It makes your code much cleaner, more accurate, and easy to identify. Don’t forget to add a space between different types of imports.

There should be two blank lines surrounding classes and top-level functions. The methods inside of the class should be surrounded by a single blank line only. The preferred method of indentation is spaces, the 4 spaces indentation is accepted and accurate, but still, most people prefer tab indentation. Please keep in mind not to mix both spaces and tabs for indentation.

**For Example:**

![](https://user-images.githubusercontent.com/94125079/159072402-ffc40314-e35c-4c6a-8c71-f272f240366b.png)




**b. The length of the Line and the Line Breaks**

The length of the line should not be greater than 79 characters. In the case of docstrings and comments where a block of text is large, it is limited to 72 characters. For long multiple case statements, the backslashes are permissible. For using log statements with binary operators, python suggests breaking the formula line before the binary operator for better readability.

**For Example:**

![](https://user-images.githubusercontent.com/94125079/159069799-50bcefdd-1276-48b4-bad9-b8c384372955.png)

**2. Whitespaces, Trailing Commas, and String Quotes:**

One should avoid extra white spaces, there must be a single white space around both sides of an operator, one after the comma and none inside opening or closing of parenthesis. Both single quotes and double quotes are acceptable in python, you should use both if you need quotes inside quotes to avoid syntax error and extra backslash.

**For Example:**

![](https://user-images.githubusercontent.com/94125079/159070172-0d5b085e-90c3-4add-9b15-acda7d56dff1.png)



**3. Naming Conventions:**

Use grammatically correct variable names, the class name should start with an uppercase and must follow camelCase convention If more than two words are to be used. In the same way, a function name should be joined with an underscore, and it must be lowercase. In method arguments, always use self as the first argument to declare an instance variable. In the same way, use ‘cls’ for the first argument for the class method. If the function name clashes with a reserved argument, use an underscore instead of a wrong spelling. Constants are declared in all capital letters.

**For Example:**

![](https://user-images.githubusercontent.com/94125079/159071281-a71100ba-07d7-4f73-847a-d9b0fc9f8218.png)

