## Definition
- A method is a function defined within a class that has access to the class member variables and can perform the necessary operations on the data within the class.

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

- This class example contains 3 methods: `Add`, `Sub`, and `getTotal`. Each method contains different coding to do the required calculations. `Add` will add two numbers and set `total` equal to the value. `Sub` will subtract two numbers and set `total` equal to the value. `getTotal` will get the total of one of the operations and return it so it can be printed or used elsewhere.