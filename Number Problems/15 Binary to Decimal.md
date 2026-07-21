# Binary to Decimal

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    int sum = 0;
    int power = 0;

    // Convert binary to decimal
    while (n > 0) {
        int digit = n % 10; // Get last binary digit

        // Add digit * 2^position
        sum += digit * pow(2, power);

        power++;

        // Remove last digit
        n /= 10;
    }

    cout << sum << endl;

    return 0;
}
```

### Example

**Input**
```
1010
```

**Output**
```
10
```

### Explanation

Binary number:

```
1010
```

Calculation:

```
= 1 × 2³ + 0 × 2² + 1 × 2¹ + 0 × 2⁰

= 8 + 0 + 2 + 0

= 10
```

### Complexity

```
Time Complexity: O(number of digits)

Space Complexity: O(1)
```