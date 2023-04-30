## Definition
- An instance variable is a variable name given to an object when an `instance` of a class is created.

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

- In this code we have created `Instance Variables` named `F` and `C`. These are objects created using the `Vehicle` class that now have state and can be used within the program for whatever functionality is needed.