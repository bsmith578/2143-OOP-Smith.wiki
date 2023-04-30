## Definition
- In OOP, friend is used in two different ways. There is a friend class and a friend function. The use of both require the keyword `friend`.
    - **Friend Class**: A friend class is a class that has access to the private and protected members of another class.
    - **Friend Function**: A friend function is a function defined outside of a class that has access to the private and protected members of the class that it is made a friend in.

## Code Example

```
#include <iostream>

using namespace std;

class Dealership;    <----Lets the compiler know the class will be defined later

class Vehicle
{
  friend class Dealership;    <----Dealership is friend of Vehicle and has access to Vehicle's private data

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

    friend void printInfo(Vehicle);    <-------Function Made Friend
};                                        ^
                                          |
int Vehicle::VIN = 0;                     |
                                          |
void printInfo(Vehicle v)    <--------Function Definition
{
  cout << "Year: " << v.year << endl;
  cout << "Make: " << v.make << endl;
  cout << "Model: " << v.model << endl;
  cout << "Color: " << v.color << endl;
  cout << "VIN: " << v.VIN << endl << endl;
}

class Dealership    <----Dealership class is defined and implemented
{
  private:
    int price;

  public:
    void set_price(Vehicle v)
    {
      if(v.year > 2010)
        price = 25000;

      else
        price = 10000;
    }
};


int main()
{
  Vehicle F("Ford", "F-100", "green", 1969);
  D.set_price(F);
  cout << D.get_price() << endl;
  printInfo(F);

  Vehicle C("Chevy", "Cruze", "white", 2011);
  D.set_price(C);
  cout << D.get_price() << endl;
  printInfo(C);
}
```

- In this code we have we have a class `Vehicle` that contains private data members `make`, `model`, `color`, `year`, and `VIN`. Once outside of the class, these data members are not accessible. To make these available to show, a `printInfo` function is defined below the class and the function is made a friend within the class allowing us to print values stored in these data members.

- We also have a friend class `Dealership`. Above the `Vehicle` class we tell the compiler that there will be a class called `Dealership` that will be defined and implemented at a later time. Inside the `Vehicle` class we friend the `Dealership` class which grants it access to `Vehicle's` private data. We later define `Dealership` where it uses `Vehicle's` private year variable to determine the price of a vehicle.