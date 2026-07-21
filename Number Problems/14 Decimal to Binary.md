# Decimal to Binary (Using Vector)

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    int n;
    cin >> n;

    vector<int> binary;

    // Convert decimal to binary
    while (n > 0) {
        binary.push_back(n % 2); // Store remainder
        n = n / 2;
    }

    // Print binary in reverse order
    for (int i = binary.size() - 1; i >= 0; i--) {
        cout << binary[i];
    }

    return 0;
}
```

### Example

**Input**
```
10
```

**Output**
```
1010
```

### Explanation

Conversion:

```
10 % 2 = 0
5  % 2 = 1
2  % 2 = 0
1  % 2 = 1
```

Vector stores:

```
binary = [0, 1, 0, 1]
```

Printing from back to front:

```
1 0 1 0
```

Result:

```
1010
```

### Complexity

```
Time Complexity: O(log n)

Space Complexity: O(log n)
```