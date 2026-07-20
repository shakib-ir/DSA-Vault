```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    if (n == 0) {
        cout << 0;
        return 0;
    }

    int result = 0;

    while (n > 0) {
        int x = n % 10;
        result = result * 10 + x;
        n = n / 10;
    }

    cout << result;

    return 0;
}
```