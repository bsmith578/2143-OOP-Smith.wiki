## Definition
- In OOP, there are two types of overloading: `function overloading` and `operator overloading`
    - **Function Overloading**: the ability to have multiple functions of the same name where each takes a different set of parameters and can have either the same functionality as the others or it can have different functionality.

    - **Operator Overloading**: the ability to change how an operator works.

## Code Example
- Function Overloading:
    - 
```
int add(int a, int b)
{
  return a + b;
}

double add(double a, double b)
{
  return a + b;
}
```