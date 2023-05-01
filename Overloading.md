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
    - In the example code below, the minus sign (-) is overloaded to subtract a certain number of letters from the end of a string. In main we created an instance of a `Word` called `w` with the string value `Hello`. When it is printed the first time it displays `"Hello"`. We then subtract two from `w`, meaning remove the last two letters, and print it which then displays `"Hel"`. Operator Overloading is also an example of `compile-time polymorphism`.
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
    //displays "Hello"

  w - 2;
  w.print();
    //displays "Hel"
}
```