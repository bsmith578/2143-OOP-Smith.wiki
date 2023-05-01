## Definition
- In OOP, there are two types of overloading: `function overloading` and `operator overloading`
    - **Function Overloading**: the ability to have multiple functions of the same name where each takes a different set of parameters and can have either the same functionality as the others or it can have different functionality.

    - **Operator Overloading**: the ability to change how an operator works.

## Code Example
- Function Overloading:
    - In this example we have 2 functions named `add`: one takes two integers and one takes two doubles. Depending on the parameters passed in by the user, the correct function will be called during compile time which is known as [`compile-time polymorphism`](https://github.com/bsmith578/2143-OOP-Smith/wiki/Polymorphism).
```
int add(int a, int b)
{
  return a + b;
}

double add(double a, double b)
{
  return a + b;
}
```

- Operator Overloading:
    -
```
#include <iostream>
#include <string>

using namespace std;

class Word
{
  private:
    string word;

  public:
    Word(string w)
    {
      word = w;
    }

    void operator-(int x)
    {
      word = word.substr(0, (word.length() - x));
    }

    void print()
    {
      cout << word << endl;
    }
};

int main()
{
  Word w("Hello");

  w.print();

  w - 2;

  w.print();
}
```