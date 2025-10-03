# 📊 Algorithm Analysis using Big-O Notation in C++

## 🎯 Aim

To analyze the efficiency of algorithms in C++ using **Big-O Notation**, focusing on both **time complexity** and **space complexity**.

---

## 📚 Theory

* **Algorithm Analysis**
  The process of evaluating the efficiency of an algorithm in terms of the resources it consumes:

  * **Time Complexity** → Number of basic operations executed as input size `n` grows.
  * **Space Complexity** → Memory required by the algorithm during execution.

* **Asymptotic Notations**
  Used to describe the growth of an algorithm's runtime in relation to input size `n`.

  1. **Big-O (O)** → Worst-case upper bound.
     Example: Linear Search → `O(n)`
  2. **Big-Omega (Ω)** → Best-case lower bound.
     Example: Linear Search (element at first position) → `Ω(1)`
  3. **Big-Theta (Θ)** → Tight bound (average case).
     Example: Insertion Sort average → `Θ(n^2)`

* **Why Big-O Notation?**

  * Machine-independent way to analyze algorithms.
  * Focuses on input size growth, not exact execution time.
  * Helps compare efficiency between algorithms.

---

## 🧮 Algorithms / Examples

### 1. Constant Time – O(1)

```cpp
int getFirstElement(int arr[], int n) {
    return arr[0];   // Always takes constant time
}
```

### 2. Linear Time – O(n)

```cpp
bool searchElement(int arr[], int n, int key) {
    for(int i = 0; i < n; i++) {
        if(arr[i] == key) return true;
    }
    return false;
}
```

### 3. Quadratic Time – O(n^2)

```cpp
void printPairs(int arr[], int n) {
    for(int i = 0; i < n; i++) {
        for(int j = 0; j < n; j++) {
            cout << arr[i] << ", " << arr[j] << endl;
        }
    }
}
```

### 4. Logarithmic Time – O(log n)

```cpp
bool binarySearch(int arr[], int n, int key) {
    int low = 0, high = n - 1;
    while(low <= high) {
        int mid = (low + high) / 2;
        if(arr[mid] == key) return true;
        else if(arr[mid] < key) low = mid + 1;
        else high = mid - 1;
    }
    return false;
}
```

### 5. N log N Time – O(n log n)

```cpp
void mergeSort(vector<int>& arr) {
    if(arr.size() <= 1) return;
    // Divide
    int mid = arr.size() / 2;
    vector<int> left(arr.begin(), arr.begin() + mid);
    vector<int> right(arr.begin() + mid, arr.end());
    // Conquer
    mergeSort(left);
    mergeSort(right);
    // Combine
    merge(arr, left, right);
}
```

---

## ✅ Conclusion

* **Big-O notation** provides a language to measure algorithm efficiency as input size grows.
* Algorithms can be compared across machines without needing exact run times.
* Efficient algorithms save both **time and memory**, which is critical for real-world applications.
* Choosing the right algorithm depends on trade-offs between **time complexity**, **space complexity**, and **problem constraints**.

---

## 🧵 Topics Covered

* Introduction to Algorithm Analysis
* Time Complexity vs Space Complexity
* Asymptotic Notations: O, Ω, Θ
* Example Complexities:

  * Constant Time → O(1)
  * Linear Time → O(n)
  * Quadratic Time → O(n²)
  * Logarithmic Time → O(log n)
  * Merge Sort → O(n log n)
* Practical C++ Implementations

