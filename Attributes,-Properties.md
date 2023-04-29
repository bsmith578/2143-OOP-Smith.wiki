## Definition

-

## Code Example

```
#include <iostream>

using namespace std;

class Car
{
  private:
    string make;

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