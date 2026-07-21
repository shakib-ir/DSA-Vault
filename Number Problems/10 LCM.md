# LCM (Least Common Multiple)

```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b;
    cin >> a >> b;

    int x = a;
    int y = b;

    // Finding GCD using Euclidean Algorithm
    while (y != 0) {
        int rem = x % y;
        x = y;
        y = rem;
    }

    // x contains the GCD after the loop
    int lcm = (a * b) / x;

    cout << lcm << endl;

    return 0;
}
```

### Example

**Input**
```
12 18
```

**Output**
```
36
```

### Explanation

First find GCD:

```
GCD(12,18) = 6
```

Then apply formula:

```
LCM = (a × b) / GCD

LCM = (12 × 18) / 6

LCM = 36
```