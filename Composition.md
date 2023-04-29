## Definition
- Composition is the idea where one class has a member variable that is an instance of an object from another class. 

## Code Example

```
#include <iostream>

using namespace std;

class Engine
{
  public:
    Engine()
    {}
};


class Vehicle
{
  private:
    static int VIN;
    string make, model, color;
    int year;
    Engine* engine;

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

    void add_engine(Engine* engine_)
    {
      engine = engine_;
    }
};

int Vehicle::VIN = 0;


int main()
{
  Vehicle F("Ford", "F-100", "green", 1969);
  Engine* F1;
  F.add_engine(F1);
  cout << F.getVIN() << endl;

  Vehicle C("Chevy", "Cruze", "white", 2011);
  Engine* C1;
  C.add_engine(C1);
  cout << C.getVIN() << endl;
}
```

- In the code block above we have two classes `Vehicle` and `Engine`. Within the `Vehicle` class it has a member variable called `engine` which is a pointer to an instance of the `Engine` class. Composition is used here because an `Engine` is not a type of `Vehicle`, instead it shows that a vehicle may or may not have an engine.