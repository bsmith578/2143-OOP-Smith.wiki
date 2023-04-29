## Definition

- Abstraction is the hiding of data and methods of a program while only providing what is essential for the user to properly operate the program. This is mostly done through the use of classes using access specifiers: [Public, Private, and Protected](https://github.com/bsmith578/2143-OOP-Smith/wiki/Public,-Private,-Protected).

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