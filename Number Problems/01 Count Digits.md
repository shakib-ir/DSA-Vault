# Count Digits

## Idea
Remove the last digit until the number becomes 0.

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    if (n == 0) {
        cout << 1;
        return 0;
    }

    int count = 0;
    while (n > 0) {
        count++;
        n /= 10;
    }

    cout << count;
}
```