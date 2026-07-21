# GCD (Greatest Common Divisor)

```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b;
    cin >> a >> b;

    while (b != 0) {
        int rem = a % b;
        a = b;
        b = rem;
    }

    cout << a << endl;

    return 0;
}
```

### Example

**Input**
```
24 36
```

**Output**
```
12
```