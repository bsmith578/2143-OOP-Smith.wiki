## Definition
- In OOP, polymorphism means we can take something like a function or an operator and change its usage based on how we need it to run.
    - One type is `Compile-Time Polymorphism` which is used when we have function overloading and operator overloading.
    - Another is `Runtime Polymorphism` which is used with inheritance when we have function overriding or virtual functions.

## Code Examples
- **Compile-Time Polymorphism**: Function overloading example
    - Function overloading is when there are multiple functions with the same name but they take different parameters. In this example we have 2 functions named `add`: one takes two integers and one takes two doubles. The correct function will be called during compile time depending on the parameters passed in by the user.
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

- **Runtime Polymorphism**: Function overriding example
    - Function overriding is used in inheritance when a `base class` and `sub class` have a function with the same name and same parameters. In the example below we have classes `Vehicle` and `Truck`. `Truck` inherits from `Vehicle` and each class has a function named `typeOf()`. Depending on which instance of either class is made, the program will call the correct function during runtime. Also note that with the use of function overriding we have to use the keyword [`virtual`](https://github.com/bsmith578/2143-OOP-Smith/wiki/Virtual) in the base class.

```
#include <iostream>

using namespace std;

class Vehicle
{
  public:
    virtual void typeOf()
    {
      cout << "This is a basic vehicle" << endl;
    }
};

class Truck : public Vehicle
{
  public:
    void typeOf()
    {
      cout << "This is a truck" << endl;
    }
};

int main()
{
  Vehicle V;
  V.typeOf();
    //output will be "This is a basic vehicle"

  Truck T;
  T.typeOf();
    //output will be "This is a truck"
}
```