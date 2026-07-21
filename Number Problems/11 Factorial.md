# Factorial

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;

    long long fact = 1;

    // Multiply numbers from 1 to n
    for (int i = 1; i <= n; i++) {
        fact = fact * i;
    }

    cout << fact << endl;

    return 0;
}
```

### Example

**Input**
```
5
```

**Output**
```
120
```

### Explanation

```
5! = 5 × 4 × 3 × 2 × 1
   = 120
```

For `n = 0`:

```
fact = 1
```

because:

```
0! = 1
```