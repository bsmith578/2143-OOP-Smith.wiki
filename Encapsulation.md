## Definition
- Encapsulation is the grouping of data and methods together that are necessary to perform the desired task on certain data. Classes are the most common example of encapsulation.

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
  cout << F.getVIN() << endl;

  Vehicle C("Chevy", "Cruze", "white", 2011);
  cout << C.getVIN() << endl;
}
```

- Here we have the class `Vehicle`. Within the class there are member variables and member functions that are specific only to `Vehicle`. All variables and members are grouped together so they can only perform their designated tasks on instances of a vehicle and they cannot be used to perform tasks on other objects outside of the class.