# Definition
- A class is a user defined data structure that contains data members and methods that are used to create objects. Classes can help to reduce the amount of code needed in a program by increasing code reuse. A class usually contains different variables and 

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

  doMath.Sub(50, 35);
  cout << "Total: " << doMath.getTotal() << endl;
}
```