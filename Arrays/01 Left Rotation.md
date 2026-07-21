
## Approach:

1. Store the first element in a temporary variable.
2. Traverse the vector from index 1.
3. Move each element one position to the left.
4. Place the stored element at the last index.

## Code:

```cpp
#include<bits/stdc++.h>
using namespace std;

int main(){

    vector<int> v = {1, 2, 3, 4, 5};

    int temp = v[0];

    for(int i = 1; i < v.size(); i++){
        v[i-1] = v[i];
    }

    v[v.size()-1] = temp;

    for(int i = 0; i < v.size(); i++){
        cout << v[i] << " ";
    }

    return 0;
}