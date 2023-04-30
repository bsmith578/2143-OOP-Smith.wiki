## Definition
- Inheritance allows for another class (the sub class) to be created from the existing class (the base class).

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