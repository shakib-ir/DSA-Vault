# Example

153

Number of digits = 3

1³ + 5³ + 3³
= 1 + 125 + 27
= 153


```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    int copy1 = n;
    int count = 0;

    if (n == 0) {
        cout << "YES";
        return 0;
    }

    while (copy1 > 0) {
        count++;
        copy1 /= 10;
    }

    cout << "count = " << count << endl;

    int copy2 = n;
    int sum = 0;

    while (copy2 > 0) {
        int digit = copy2 % 10;
        int value = (int)pow(digit, count);

        cout << "digit = " << digit
             << " value = " << value << endl;

        sum += value;
        copy2 /= 10;
    }

    cout << "sum = " << sum << endl;

    if (n == sum)
        cout << "YES";
    else
        cout << "NO";

    return 0;
}
```