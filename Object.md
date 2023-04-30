## Definition
- An object is a defined instance of a class that is in memory and has state.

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
};

int Vehicle::VIN = 0;


int main()
{
  Vehicle F("Ford", "F-100", "green", 1969);

  Vehicle C("Chevy", "Cruze", "white", 2011);
}
```

- In this code block we have a class `Vehicle` that is used to make an instance of a vehicle with different properties. In main we declare two `Vehicle` objects `F` and `C`. These objects now have state, meaning that we declare the values for each of their variables, and the objects will remain in memory with the given values until the program is terminated.