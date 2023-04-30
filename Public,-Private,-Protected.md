## Definition
- Public, Private, and Protected are keywords known as access specifiers. These keywords are used in classes to limit the accessibility of data and methods within the class.
    - **Public**: allows variables and methods to be accessed or used outside of the class definition
    - **Private**: variables and methods cannot be accessed or used outside of the class
    - **Protected**: variables and methods are only accessible to the class itself, friends of the class, or a sub class inheriting from the base class.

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

- This class contains private member variables: `VIN`, `make`, `model`, `color`, and `year`. These variables are only accessible to the methods in the class. It also contains a public constructor, `Vehicle`, and a public method, `getVIN`. These can be used outside of the class to create an instance of a vehicle and to get the VIN of that vehicle.