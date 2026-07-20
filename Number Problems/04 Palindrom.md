



| Number | Reverse | Palindrome? |
| -----: | ------: | :---------: |
|    121 |     121 |    ✅ Yes    |
|   1331 |    1331 |    ✅ Yes    |
|      7 |       7 |    ✅ Yes    |
|   1001 |    1001 |    ✅ Yes    |
|   1221 |    1221 |    ✅ Yes    |

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    int x = n;
    int rev = 0;

    while (x > 0) {
        int digit = x % 10;
        rev = rev * 10 + digit;
        x /= 10;
    }

    if (rev == n)
        cout << "YES";
    else
        cout << "NO";

    return 0;
}
```