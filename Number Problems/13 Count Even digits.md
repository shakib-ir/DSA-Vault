# Count Even Digits

```cpp
#include <iostream>
using namespace std;

int main() {
    long long n;
    cin >> n;

    int count = 0;

    // Extract digits one by one
    while (n > 0) {
        int digit = n % 10; // Get last digit

        // Check if digit is even
        if (digit % 2 == 0) {
            count++;
        }

        n = n / 10; // Remove last digit
    }

    cout << count << endl;

    return 0;
}
```

### Example

**Input**
```
123456
```

**Output**
```
3
```

### Explanation

Digits:

```
123456
```

Extracting digits:

```
6 → even
5 → odd
4 → even
3 → odd
2 → even
1 → odd
```

Even digits:

```
6, 4, 2
```

Count:

```
3
```

### Complexity

```
Time Complexity: O(number of digits)

Space Complexity: O(1)
```