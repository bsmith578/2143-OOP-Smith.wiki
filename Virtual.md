## Definition
- Virtual is a keyword used in a base class function. It shows that there will be a sub class that will have a function with the same name, but we want to override the base class function and use the version defined in the sub class.

## Code Example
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
  Truck T1;

  Vehicle* V1 = &T1;

  V1->typeOf();    //output will be "This is a truck"
}
```

- In this example we have a class `Vehicle` and class `Truck`. `Vehicle` has a virtual method called `typeOf` and `Truck` inherits from `Vehicle` and also has a method called `typeOf`. Using the virtual keyword in `Vehicle` gives us the ability to override the function in `Truck` so we get the correct output we need. In main we create an instance of a truck, `T1`, and an instance of a vehicle, `V1`, that is a pointer. We set the pointer to `T1` and when we call `V1->typeOf()` we get the function call from `Truck`. In this case, using virtual allowed us to make sure we got the correct output from `Truck` and not `Vehicle`.