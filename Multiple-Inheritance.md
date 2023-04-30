## Definition
- Multiple inheritance is when there is one sub class that inherits from multiple base classes.

## Code Example

```
#include <iostream>

using namespace std;

class Vehicle
{
  public:
    virtual void typeOf() = 0;
};

class Engine
{
  public:
    virtual void parts() = 0;
};

class Truck : public Vehicle, public Engine
{
  public:
    void typeOf() override
    {
      cout << "This is a truck" << endl;
    }

    void parts() override
    {
      cout << "These are parts of a truck" << endl;
    }
};
```

- Here we have the sub class `Truck` that inherits from both `Vehicle` and `Engine` allowing it access to data members and methods from both base classes.