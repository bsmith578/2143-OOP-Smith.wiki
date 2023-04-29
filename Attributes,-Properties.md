## Definition

-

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