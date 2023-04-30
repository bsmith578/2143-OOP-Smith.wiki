## Definition
- 

## Code Example

```
#include <iostream>

using namespace std;

class Vehicle
{
  private:
    static int VIN;
    string make, model, color;
    int year;

  public:
    Vehicle(string mk, string ml, string c, int y)
    {
      make = mk;
      model = ml;
      color = c;
      year = y;
      VIN +=1;
    }

    int getVIN()
    {
      return VIN;
    }
};

int Vehicle::VIN = 0;


int main()
{
  Vehicle F("Ford", "F-100", "green", 1969);

  Vehicle C("Chevy", "Cruze", "white", 2011);
}
```