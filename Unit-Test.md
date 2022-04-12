# Pytest - Unit Testing Tool
[Pytest Unit Testing Tool](https://docs.pytest.org/en/7.1.x/)
## Overview
Pytest is a popular test framework in Python. It helps to automate the test execution process and run unit tests as frequently as possible with minimal effort. Pytest can do many things but it's basic functionality is usable right out of the box because it comes with sensible defaults. It will automatically find test files and execute the test cases. The test assertions can also be written simply by using Python `assert` keyword. Also this tool has a rich third-party plugin ecosystem. 


## Test Fixture
Test fixture is an environment used to consistently test some item, device or piece of software. At a basic level pytest, test functions request fixtures they require by declaring them as arguments. When pytest goes to run a test, it looks at the parameters in that test function's signature and then searches for fixtures that have the same names as those parameters. Once pytest finds them, it runs those fixtures, captures what they returned and passes those objects into the test function as arguments.
## Test Case
A test case is a testing procedure to test a single unit which checks for a specific response and expected output. Pytest doesn't need to import `TestCase` class like `unittest` cause pytest simplifies this workflow by using Python's `assert` keyword. 
## Test Suite
A test suite is a container of test cases intended to test a program and it often contains some detailed instructions for each collection of test cases.
## Test Runner
A test runner is a component that discovers the number of tests, arranges the execution of tests and it can capture the output to display it to user when tests pass as well as fail.
## Example
The pytest framework works in a simplifies way to run tests. This section demonstrates a sample code to test a reversed array, a string and a prime integer method:

     def test_reversed(array):
         assert list(reversed([1, 2, 3, 4])) == [4, 3, 2, 1]

     def test_uppercase():
         assert "hello world".upper() == "HELLO WORLD" 

     def test_prime_num():
         assert 15 in { 
             num 
             for num in range(1, 50)
             if num!= 1 and not any([num % div == 0 for div in range(2, num)])
         }

## Usage
* Test cases name must start with `test_`
* Need the command `$pytest -q` to run the test. Example `$pytest -q test_sample.py`.

## Testing simple arithmetic methods:

```
   def add(x, y):        
      return x + y

   def subtract(x, y):
       return x - y

   def multiply(x, y):
       return x * y

   def divide(x, y):
       if y == 0:
           raise ValueError('Can not divide by zero!')
       return x / y
```

## Test methods:

```
    def test_add():
        assert add(10, 20) == 30

    def test_subtract():
        assert subtract(50, 30) == 20

    def test_multiply():
        assert multiply(10, 20) == 200
        
    def test_divide():
        assert divide(50, 10) == 5
```

