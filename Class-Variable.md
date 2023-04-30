## Definition
- A class variable, also called a [static](https://github.com/bsmith578/2143-OOP-Smith/wiki/Static) member variable, is a variable that is shared with each object in a class. This means that each object created from a class has access to that variable instead of each each object having its own copy of the variable.

## Code Example

#include <iostream>

using namespace std;

```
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
        //output would be 1

  Vehicle C("Chevy", "Cruze", "white", 2011);
  cout << C.getVIN() << endl;
        //output would be 2
}
```

- In this code block, in private, we have the class variable `static int VIN` that is initialized to 0 under the Vehicle class definition. Each object made using the Vehicle class has access to VIN and each object has a new VIN because it is incremented with each new instantiation of the class.