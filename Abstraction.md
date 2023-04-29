## Definition

- Abstraction is the hiding of data and methods of a program while only providing what is essential for the user to properly operate the program. This is most commonly done through the use of [classes](https://github.com/bsmith578/2143-OOP-Smith/wiki/Class) and access specifiers: [Public, Private, and Protected](https://github.com/bsmith578/2143-OOP-Smith/wiki/Public,-Private,-Protected).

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
        //output would be "Total: 30"

  doMath.Sub(50, 35);
  cout << "Total: " << doMath.getTotal() << endl;
        //output would be "Total: 15"
}
```

- In this example we have a class called Math that does simple mathematical operations Add and Subtract. The class contains the private variable `total`, a [`constructor`](https://github.com/bsmith578/2143-OOP-Smith/wiki/Constructor), and [`methods`](https://github.com/bsmith578/2143-OOP-Smith/wiki/Method) to add numbers, subtract numbers, and return the total. The user does not need to know how the data and methods are handled within the class, they just need to know how to call the class and methods in main to use the program. This is where abstraction comes from. The user is provided how to call the methods without needing to know how the methods work in the background.