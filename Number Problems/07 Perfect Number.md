```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    int flag = 0;
    int sum = 0;

    for (int i = 1; i < n; i++) {
        if (n % i == 0) {
            sum = sum + i;
        }
    }

    if (sum == n)
        cout << "YES";
    else
        cout << "NO";

    return 0;
}
```


#Input:
28

Proper divisors:
1, 2, 4, 7, 14

Sum:
1 + 2 + 4 + 7 + 14 = 28

28 == 28

Output:
YES
```