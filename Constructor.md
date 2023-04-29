## Definition
- A constructor is a class method that initializes an instance of the class so the data and methods can be used to perform the necessary steps needed for the program to run. A constructor always has the same name as the class.

## Code Example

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

  doMath.Sub(50, 35);
  cout << "Total: " << doMath.getTotal() << endl;
}
```

- Here we have class `Math` and within we have the constructor called `Math`. The constructor creates an instance of the class and sets the `total` variable to 0. Once the instance is created, the user can then call the other methods within the class to change the object as needed for the program to run correctly.