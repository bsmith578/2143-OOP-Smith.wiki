## Definition

- Abstraction is the hiding of data and methods of a program while only providing what is essential for the user to properly operate the program. This is mostly done through the use of classes using access specifiers: [Public, Private, and Protected](https://github.com/bsmith578/2143-OOP-Smith/wiki/Public,-Private,-Protected).

## Code Example

```
#include <iostream>

using namespace std;

class Math
 {
    private:
      int a, b, total;
    public:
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
  int x, y;
  
  cin >> x >> y;

  Math doMath;

  doMath.Add(x, y);
  cout << "Total: " << doMath.getTotal() << endl;

  doMath.Sub(x, y);
  cout << "Total: " << doMath.getTotal() << endl;
}
```