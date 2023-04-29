# Definition
- A class is a user defined data structure that contains data members and methods that are used to create objects. Classes can help to reduce the amount of code needed in a program by increasing code reuse. A class usually contains different variables, constructors, and methods which are used to manipulate the variables to get correct output from the object that the user wants.

# Code Example

```
#include <iostream>

using namespace std;

class Math
{
  private:
    int total;

  public:
    Math(int x = 0)
    {
      total = x;
    }

    void Add(int a, int b)
    {
      total = a + b;
    }

    void Sub(int a, int b)
    {
      total = a - b;
    }

    int getTotal()
    {
      return total;
    }
};

int main()
{
  Math doMath;

  doMath.Add(10, 20);
  cout << "Total: " << doMath.getTotal() << endl;
        //output would be "Total: 30"

  doMath.Sub(50, 35);
  cout << "Total: " << doMath.getTotal() << endl;
        //output would be "Total: 15"
}
```

- In this code block we have created a class `Math`. Within the class there is a constructor also called `Math` that creates an instance of the object and initializes the `total` variable to 0. It also contains a method `Add` which takes two integer values as parameters, adds the two numbers, and places the value in `total`; a method `Sub` that takes two integer values as parameters, subtracts the numbers, and places the value in `total`; and also a method `getTotal` which returns the value of one the other methods.