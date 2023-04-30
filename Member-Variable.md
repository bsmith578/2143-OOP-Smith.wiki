# Definition
- A member variable is a variable defined within a class that is accessible only to the methods within that class. 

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
      VIN +=1;
    }
};


int main()
{
  Vehicle F("Ford", "F-100", "green", 1969);

  Vehicle C("Chevy", "Cruze", "white", 2011);
}
```

- This class contains member variables `make`, `model`, `color`, and `year`. These are only accessible within the `Vehicle` class and can only be used or modified by the methods defined within this class.