```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    int flag = 0;

    if (n == 0 || n == 1) {
        cout << "NO";
        return 0;
    }

    for (int i = 2; i < n - 1; i++) {
        if (n % i == 0) {
            flag = 1;
            break;
        }
    }

    if (flag == 1)
        cout << "NO";
    else
        cout << "YES";

    return 0;
}
```