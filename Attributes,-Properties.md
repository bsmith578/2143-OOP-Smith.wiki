## Definition

- Attributes and properties are items used to describe an [`object`](https://github.com/bsmith578/2143-OOP-Smith/wiki/Object) created from a class.

    - <u>**Properties**</u>: A property is a basic characteristic of an object. In the example below, a basic vehicle will have a make, model, color, and year. These values are not defined because they differ with each type of vehicle.

    - <u>**Attributes**</u>: An attribute is a specific characteristic of an object. In the example below, we create an instance of a car and give make, model, color, and year specific values. This creates a new object that is distinguishable from others that could be created.

## Code Example

```
#include <iostream>

using namespace std;

class Vehicle
{
  private:
    string make, model, color;
    int year;

  public:
    Vehicle(string mk, string ml, string c, int y)
    {
      make = mk;
      model = ml;
      color = c;
      year = y;
    }
};


int main()
{
  Vehicle F("Ford", "F-100", "green", 1969);
}
```