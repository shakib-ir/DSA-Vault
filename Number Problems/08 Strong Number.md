### Example

```text
Input:
145

Digits:
1, 4, 5

Factorials:
1! = 1
4! = 24
5! = 120

Sum:
1 + 24 + 120 = 145

145 == 145

Output:
YES
```

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    int temp = n;
    int sum = 0;
    int multiply = 1;

    while (n > 0) {
        int digit = n % 10;

        for (int i = 1; i <= digit; i++) {
            multiply *= i;
        }

        sum += multiply;
        n /= 10;
        multiply = 1;
    }

    if (sum == temp)
        cout << "YES";
    else
        cout << "NO";

    return 0;
}
```

