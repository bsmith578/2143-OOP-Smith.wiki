## Definition
- Inheritance allows for another class (the sub class) to be created from the existing class (the base class). The sub class will inherit the member variables and methods from the base class and it can add extra functionality for other specific types.

## Code Example

```
#include <iostream>

using namespace std;

class Vehicle
{
  public:
    virtual void typeOf() = 0;
};

class Truck : public Vehicle
{
  public:
    void typeOf() override
    {
      cout << "This is a truck" << endl;
    }

class SUV: public Vehicle
{
  public:
    void typeOf() override
    {
      cout << "This is an SUV" << endl;
    }
};
```

- In the example provided here we have a class called `Vehicle` that serves as the base class. We also have two other classes `Truck` and `SUV` that inherit from `Vehicle`. Inheritance is used here because a Truck and an SUV are specialty types of Vehicles. The two sub classes have access to any members of the `Vehicle` class since they inherit from it.