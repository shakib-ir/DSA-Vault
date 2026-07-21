# Fibonacci Series (First n Terms)

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;

    int a = 0, b = 1;

    // Print first n Fibonacci numbers
    for (int i = 0; i < n; i++) {
        cout << a << " ";

        // Calculate next Fibonacci number
        int next = a + b;
        a = b;
        b = next;
    }

    return 0;
}
```

### Example

**Input**
```
7
```

**Output**
```
0 1 1 2 3 5 8
```

### Explanation

Initial values:

```
a = 0
b = 1
```

Each loop:
```
print a
next = a + b
move forward:
a = b
b = next
```

Sequence generated:

```
0 → 1 → 1 → 2 → 3 → 5 → 8
```