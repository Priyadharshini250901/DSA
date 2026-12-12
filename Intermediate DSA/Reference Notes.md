# Intermediate DSA Reference Notes

Extracted from the supplied `Intermediate_DSA.docx`. Problem-specific Java solutions are organized in the neighboring topic folders.

Intermediate DSA

Find the factors count of a given number N

Factors -> If A is a factor of B then A is completely divisible by B. i.e., B % A = 0

Approach:

Iterate until Math.Sqrt(N) instead of iterating till N.

If i is a factor and i != N/i (i * i != N), increase the count by 2

If i is a factor and i * i = N, increase the count by 1

Prime Numbers

A number having exactly two factors. i.e., 1 and same number.

Approach:

Find the count of factors of n

If factors count is 2 then the number is prime number

Range

[a,b) -> b – a + 1 – 1=> b – a

(a,b] -> b – a

(a,b) -> b – a – 1

[a,b] -> Include both a and b

(a,b) -> Exclude both a and b

Sum of first N natural numbers

S = N * (N + 1) / 2

Sum of Natural Numbers

Sum of the squares of first N natural numbers

S = N * (N + 1) * (2N + 1) / 6

Sum of the cubes of first N natural numbers

S = (N * (N + 1) / 2)2

Iteration

No. of times the same set of statements executed

Arithmetic Progression (AP)

A series where the difference between two consecutive terms is a constant

Nth term of AP

an = a + (n-1) d     a – first term, d – common difference

Eg: 1, 5, 9, 13, 17, 21, ….

a7 = 1 + (7 – 1) *4 = 1 + 6*4 = 1+ 24 = 25

Sum of first N terms

S = n * (2a + (n-1) d) / 2     a – first term, d – common difference

Eg: 1,5,9,13,17,21

S6 = 6 * (2*1 + (6-1) * 4) / 2 = 6 * (2 + 20) / 2 = 3* 22 = 66

Geometric Progression (GP)

Series where the ratio of two consecutive terms are same

Nth term of GP

an = a r(n-1)     a – first term, r – common ratio

Eg: 5, 10, 20, 40, 80, …    a = 5, r = 10 / 5 = 2

a7 = 5 * 2(7-1) = 5 * 64 = 320

Sum of first N terms

S = a*(rn – 1) / (r – 1)     a – first term, r – common ratio

Eg: 5, 10, 20, 40, 80, …    a = 5, r = 10 / 5 = 2

S6 = (5 * (27-1)) / 2 – 1 = 5 * 127 = 635

Comparison Order

Log(N) < Sqrt(N) < N < N*Log(N) < N*Sqrt(N) < N2 < N3 < 2N < N! < NN

**********************************************************************************

First n Fibonacci

Nth Fibonacci Number

--------------------------------------------------------------------------------------------------------------

Value equal to index value

--------------------------------------------------------------------------------------------------------------

Factorial

**********************************************************************************

Arrays

A collection of elements of same data type stored in continuous memory allocation.

Maximum size of an array is 109

Primary Advantage: Accessing array elements using index

Reverse the array

A = {5, 2, 3, 6, 1, 4}, N = 6

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Original Array | 5 | 2 | 3 | 6 | 1 | 4 |
| Reverse Array | 4 | 1 | 6 | 3 | 2 | 5 |

After reversing the array, the element at index i is getting swapped with element at index (N-i-1)

| i | N-i-1 |
| --- | --- |
| 0 | 5 |
| 1 | 4 |
| 2 | 3 |

Reversing a subarray of an array

To reverse a subarray, we need to specify the starting index and the ending index that define the range to be reversed.

Rotate Array K times – Clock wise direction

If K % N == 0 or N <= 1 then return the original array

Approach:

Reverse the entire array    N times

Reverse the subarray with starting index as 0 and ending index k-1   K/2 times

Reverse the remaining elements (N-k elements) with starting index as k and ending index as N-1   k/2(N-1) times

Time Complexity: O(N)

In Python:

Rotate Array by One

Rotate array K times – Counter clockwise direction

If K % N == 0 or N <= 1 then return the original array

Approach:

Reverse the subarray with starting index as 0 and ending index k-1   K/2 times

Reverse the remaining elements (N-k elements) with starting index as k and ending index as N-1   k/2(N-1) times

Reverse the entire array    N times

Time Complexity: O(N)

Quick Left Rotation

Rotating an Array

Largest Element in Array

--------------------------------------------------------------------------------------------------------------

Array Subset

✅ Problem Statement:

Given two arrays A[] and B[], check if B[] is a subset of A[].

Subset means: All elements of B[] are present in A[].

If duplicates are allowed, frequency must be considered.

🔧 Variants:

Distinct elements only (no duplicates)

With frequency (e.g., if B has two 5s, A must have at least two 5s)

✅ Variant 1: No Duplicates (Simple Check)

🔹 Use a HashSet for O(1) lookup

✅ Variant 2: With Frequency (Multiset Subset)

🔹 Use a Dictionary<int, int> (like HashMap) to track frequency

--------------------------------------------------------------------------------------------------------------

Min and Max in Array

**********************************************************************************

Dynamic Arrays

Constant time access is maintained through direct indexing.

Internally, the structure uses an array of fixed size.

When inserting an element into a full array (i.e. at capacity), the array is resized—typically doubled in size.

All existing elements are copied to the new, larger array.

The new element is then added to the end.

The garbage collector will eventually clean up the old array once it's no longer referenced.

**********************************************************************************

Time Limit Exceeded (TLE)

Approaching a problem:

Read the questions and constraints carefully

Formulate an idea or logic

Verify the correctness of logic

Mentally develop a pseudocode or rough ideas of loops

Determine the time complexity of pseudocode

Assess if the time complexity is feasible and won’t result in TLE errors

Re-evaluate the idea or logic if the time constraints are not met; Otherwise proceed.

Code the idea if it is deemed feasibility

**********************************************************************************

Types

| Type | Example |
| --- | --- |
| Constant | O(1) |
| Logarithmic | O(log2 n) or O(log n) |
| Polynomial -Linear | O(n) |
| Polynomial - Quadratic | O(n2) |
| Exponential | O(2n), O(n!) |

Assignment Question:

Explanation:

Step 1: Outer loop complexity

The outer for loop runs from i = 0 to i < 2^N.

So, it executes 2^N times.

Step 2: Inner loop complexity

For each iteration of i, inner while loop runs:

while (j > 0) {

j = j - 1;

}

Since j is initialized to i, the inner loop runs i times in the worst case.

When i = 0, inner loop runs 0 times;
when i = 1, runs 1 time;
when i = 2, runs 2 times; and so on...

Step 3: Total time complexity

The total time is the sum of inner loop counts for each i from 0 to 2^N - 1:

Final answer:

The time complexity is O(4^N).

Explanation:

T(N) = i * i * i <= n  i3 <= n   i <= n1/3 = O(n1/3)

**********************************************************************************

Prefix Sum

A prefix sum (also known as a cumulative sum) is a technique used to quickly compute the sum of elements in a subarray.

It's widely used in problems involving range queries and subarray calculations.

Prefix sum is a powerful technique in algorithm design, used to optimize range queries and perform efficient cumulative calculations.

It can be extended to 1D, 2D, or even higher dimensions, and is commonly used in both coding interviews and competitive programming.

Approach:

prefixSum[0] = Arr[0]           If index is 0

prefixSum[index] = prefixSum[i-1] + Arr[i]     If index greater than 0

Time Complexity: O(N)    Space Complexity: O(N)

Instead of creating new array to calculate prefixSum, we can use the same array:

arr[i] = arr[i-1] + arr[i]           Loop starts from 1 to n

Common Scenarios where prefix sum can be applied:

✅ 1. Range Sum Queries (1D)

Problem: Given an array A[], efficiently compute the sum of elements between indices L and R multiple times.

Prefix Sum Usage:
Precompute prefix[i] = A[0] + A[1] + ... + A[i], then:
sum(L, R) = prefix[R] - prefix[L - 1] (with boundary check)

✅ 2. Range Update + Point Query

Problem: You want to apply increments over ranges multiple times, and query individual values efficiently.

Prefix Sum Usage:
Use a difference array diff[] and apply prefix sum to restore final values.

Example:

diff[L] += val

diff[R+1] -= val

Then apply prefix sum to get the final array.

Range Sum

A Range Sum Query (RSQ) is a common problem in computer science and competitive programming where you're given an array and asked to efficiently compute the sum of elements between two indices multiple times.

Time Complexity: O(N+Q)      Space Complexity: O(1)

Even numbers in a range

✅ 3. 2D Prefix Sum (Matrix Subrectangle Queries)

A 2D prefix sum (also called a 2D cumulative sum or integral image) is a useful technique in computer science, particularly in grid/matrix problems, to efficiently calculate the sum of elements in a submatrix.

✅ Definition

Given a 2D grid (matrix) A of size n × m, the 2D prefix sum array P is defined such that:

P[i][j] - sum of all elements in the rectangle from (0, 0) to (i, j) (inclusive).

Problem: Given a 2D grid/matrix, quickly find the sum of a submatrix.

To implement a 2D prefix sum (also known as a 2D cumulative sum) in C#, including both:

Building the prefix sum matrix, and

Querying the sum of a submatrix in constant time.

✅ 1. Build 2D Prefix Sum in C#

✅ 2. Query Sum of Submatrix in O(1)

To get the sum of a submatrix from (r1, c1) to (r2, c2):

✅ 3. Example Usage

🧠 Step 1: Compute the prefix sum matrix

We will build a (6 x 6) matrix prefix, initialized with zeros.

➤ Formula used:

🧠 Step 2: Query sum from (2,1) to (4,3)

That's the submatrix:

[2,1] = matrix[2][1] = 2

[2,2] = 0

[2,3] = 1

[3,1] = 1

[3,2] = 0

[3,3] = 1

[4,1] = 0

[4,2] = 3

[4,3] = 0

That gives: 2 + 0 + 1 + 1 + 0 + 1 + 0 + 3 + 0 = 8

Let’s check it using prefix sum formula:

int sum = prefix[4+1, 3+1] - prefix[2, 3+1] - prefix[4+1, 1] + prefix[2, 1];

Numerically:

sum = prefix[5,4] - prefix[2,4] - prefix[5,1] + prefix[2,1] = 38 - 24 - 14 + 8 = 8

✅ 4. Binary Array with Count of 1s in Range

Problem: Count number of 1s in a binary array between L and R.

int[] binaryArray = {1, 0, 1, 1, 0, 0, 1, 1};

Prefix Sum Usage:
Same as range sum. Prefix count of 1s.

✅ 5. Count of Elements Greater/Less Than X in Range

Transform the array into binary values (e.g., 1 if element > X), then apply prefix sum.

✅ 6. Detecting Subarrays with Target Sum

Prefix sum can be used with hash maps to check for subarrays with a given sum in O(n).

Example:

for i in range(n):

current_sum += arr[i]

if (current_sum - target) in prefix_map:

# subarray found

--------------------------------------------------------------------------------------------------------------

Longest Subarray with Sum K

✅ Approach-1: HashMap + Prefix Sum (Optimal, O(n))

Idea:
We use a prefix sum and store the first occurrence of each prefix sum in a dictionary. Then for each index, we check if there exists a previous prefix such that:

🧪 Dry Run Example

int[] nums = {1, 2, 3, -2, 5};      int K = 5;

We want the longest subarray whose sum is 5.

🔁 Loop-by-loop Trace

| i | nums[i] | currentSum | Check currentSum == K | prefixMap.Contains (currentSum - K) | Action |
| --- | --- | --- | --- | --- | --- |
| 0 | 1 | 1 | No | No | Store 1 → 0 |
| 1 | 2 | 3 | No | No | Store 3 → 1 |
| 2 | 3 | 6 | No | Yes (6 - 5 = 1) | Update maxLength = 2 - 0 = 2 |
| 3 | -2 | 4 | No | Yes (4 - 5 = -1)? No | Store 4 → 3 |
| 4 | 5 | 9 | No | Yes (9 - 5 = 4) | Update maxLength = max(2, 4 - 3 = 1) → stays 2 |

Subarrays with sum K

Method-1:

Method-2:

Explanation:

arr[] = [10, 2, -2, -20, 10]        k = -10

Initially count = 0, Sum = 0, prefixSumFreq[0] = 1

When num = 10:

Sum = 0 + 10 = 10

prefixSumFreq[10-(-10)]      prefixSumFreq[20]  check 20 is available

prefixSumFreq[10] not exists    Add this to dictionary with frequency as 0

prefixSumFreq[10] = 1

When num = 2:

Sum = 10 + 2 = 12

prefixSumFreq[12-(-10)]      prefixSumFreq[22]  check 22 is available

prefixSumFreq[12] not exists    Add this to dictionary with frequency as 0

prefixSumFreq[12] = 1

When num = -2:

Sum = 12 - 2 = 10

prefixSumFreq[10-(-10)]    prefixSumFreq[20]  check 20 is available

prefixSumFreq[10] = 2    Increase the frequency count by 1

When num = -20:

Sum = 10 - 20 = -10

prefixSumFreq[-10-(-10)]    prefixSumFreq[0]  check 20 is available

prefixSumFreq[0] = 2     Increase the frequency count by 1

When num = 10:

Sum = -10 + 10 = 0

prefixSumFreq[0-(-10)]      prefixSumFreq[10]  check 10 is available

count = 1 + prefixSumFreq[10]   count = 1 + 2 = 3

prefixSumFreq[10] = 3     Increase the frequency count by 1

Finally return the count

--------------------------------------------------------------------------------------------------------------

Find the length of the longest subarray where the sum of the elements is less than a given value x.

✅ 7. Number of Subarrays with Equal Number of 0s and 1s

Convert 0 to -1, compute prefix sums, then use a map to count occurrences.

🔍 Problem:

Given a binary array, find the number of contiguous subarrays where the number of 0s equals the number of 1s.

✅ Key Insight:

If we convert all 0s to -1s, then finding subarrays with equal 0s and 1s becomes equivalent to finding subarrays with sum = 0.

Example:

Original: [0, 1, 0, 1]
Converted: [-1, 1, -1, 1]
Now find all subarrays with sum = 0.

Code Link: Number of Subarrays with Equal Number of 0s and 1s

🧠 Explanation:

0 → -1 transformation: This turns the problem into finding subarrays whose sum is 0.

prefixSumMap keeps track of how many times each prefix sum has occurred.

If a prefixSum repeats, it means the subarray between those indices has a sum of 0 (i.e., equal 0s and 1s).

We initialize the map with {0: 1} to handle the case when the prefix sum is 0 from the start.

✅ Output for [0, 1, 0, 1]:

Number of subarrays with equal 0s and 1s: 4

(The valid subarrays are: [0,1], [1,2], [2,3], and [0,3])

💡 Approach:

Convert 0 → -1 in the array.

Maintain a prefix_sum while iterating.

Use a hashmap (count_map) to store the number of times each prefix_sum has occurred.

If a prefix sum repeats, it means the subarray between those two points has sum = 0.

Count such occurrences.

✅ 8. Sliding Window Optimization (when range is dynamic but elements accessed linearly)

In cases where a window shifts but doesn’t need full recomputation.

✅ 9. Histogram or Frequency Array Prefix Sums

Used in frequency counting (like counting how many elements <= X in a range).

✅ 10. Range XOR / Range Product

Although regular prefix sum doesn’t apply directly, prefix XOR or prefix product arrays can be created and queried similarly.

✅ 11. Cumulative Sum of Characters in Strings

Useful for problems like checking number of a specific character in substrings of a string.

✅ 12. Difference between Even and Odd Indexed Sums

Compute prefix sums for even and odd indexed positions separately.

Sum of odd indexed elements in a range

Sum of even indexed elements in a range

--------------------------------------------------------------------------------------------------------------

Math

Optimized:

--------------------------------------------------------------------------------------------------------------

Positive in Range

Maximum Prime Difference

**********************************************************************************

Pick from both sides

Efficient Approach (O(B) Time):

We consider all combinations of taking i elements from the front and B - i from the back, for i in the range 0 to B, and find the maximum possible sum.

🧠 Algorithm Steps:

Start with taking the first B elements from the front. Compute their sum.

Gradually replace front elements with back elements, one at a time, and update the sum.

Track the maximum sum across all combinations.

| Index | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Array - A | 5 | -2 | 3 | 1 | 2 |

Explanation:

| Left Indices | Left Side Elements | Right Indices | Right Side Elements | Sum |
| --- | --- | --- | --- | --- |
| 0, 1, 2 | 5, -2, 3 |  |  | 5-2+3 = 6 |
| 0, 1 | 5, -2 | 4 | 2 | 5-2+2 = 5 |
| 0 | 5 | 3, 4 | 1, 2 | 5+1+2=8 |
|  |  | 2, 3, 4 | 3, 1, 2 | 3+1+2 = 6 |

Observation:

| Count of left side elements | Count of right-side elements |
| --- | --- |
| 0 | B |
| 1 | B - 1 |
| 2 | B - 2 |
| … | … |
| B - 2 | 2 |
| B - 1 | 1 |
| B | 0 |

| Index | 0 | 1 | 2 | 3 | 4 |  |
| --- | --- | --- | --- | --- | --- | --- |
| Array - A | 5 | -2 | 3 | 1 | 2 |  |
| Prefix Sum | 5 | 3 | 6 | 7 | 9 | Sum Value from index 0 to 4 |
| Suffix Sum | 9 | 4 | 6 | 3 | 2 | Sum Value from index 4 to 0 |

Prefix Sum:

prefixSum[0] = Arr[0]           If index is 0

prefixSum[index] = prefixSum[i-1] + Arr[i]     If index greater than 0

Suffix Sum:

suffixSum[n-1] = Arr[n-1]           If index is n-1

suffixSum[index] = suffixSum[i+1] + Arr[i]       If index lesser than n-1

| left | right |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| 0 | B |  |  |  |  |
| 1 | B-1 |  | sum | Calculation | Condition |
| 2 | B-2 |  | leftSum | prefixSum[i-1] | i > 0 |
| 3 | B-3 |  | rightSum | suffixSum[n-(B-i)] | (B - i) > 0 |
| … | … |  | leftSum | 0 | !(i > 0) |
| B-3 | 3 |  | rightSum | 0 | !((B - i) > 0) |
| B-2 | 2 |  |  |  |  |
| B-1 | 1 |  |  |  |  |
| B | 0 |  |  |  |  |

**********************************************************************************

Leaders in an array

Unique elements

Including Duplicate elements

**********************************************************************************

Equilibrium index

An equilibrium index of an array is an index such that the sum of elements at lower indexes is equal to the sum of elements at higher indexes.

Formal Definition:

For a given array A[] of size n, an index i is called an equilibrium index if:

A[0] + A[1] + ... + A[i-1] == A[i+1] + A[i+2] + ... + A[n-1]

Equilibrium Point

**********************************************************************************

Key Takeaway (Carry Forward)

Carry forward technique here refers to incrementally updating a variable (like the count of 'a') instead of starting from zero each time.

Any question requiring us to iterate over a range of elements in an array, consider using prefix sum.

Maintain a running count of ‘a’ / carry forward ‘a’ so that recomputation i is avoided.

Time Complexity: O(N)      Space Complexity: O(1)

**********************************************************************************

Subarrays

A subarray is a contiguous (continuous) part of an array that contains at least one element.

It must consist of elements that are next to each other in the original array.

So, if you "cut out" a piece of the array without skipping elements, that's a subarray.

Representing a subarray:

Using start(s) and end(e) indices

Using start(s) and length(l)

Subarrays in a range:

Total number of subarrays in an array of size(N) = N(N+1) / 2

Generate all subarrays:

In Python:

Time Complexity: O(N2)         Space Complexity: O(1)

Others:

Time Complexity: O(N3)         Space Complexity: O(1)

--------------------------------------------------------------------------------------------------------------

Sum of all subarrays

| Index | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Array - A | 3 | 2 | 5 |

| Start(s) | End(e) | Subarrays | Sum | Total Sum |
| --- | --- | --- | --- | --- |
| 0 | 0 | 3 | 3 | 3 |
| 0 | 1 | 3, 2 | 3 + 2 = 5 | 3 + 5 = 8 |
| 0 | 2 | 3, 2, 5 | 3 + 2 + 5 = 10 | 3 + 5 + 10 = 18 |
| 1 | 1 | 2 | 2 | 18 + 2 = 20 |
| 1 | 2 | 2, 5 | 2 + 5 = 7 | 18 + 2 + 2 + 5 = 27 |
| 2 | 2 | 5 | 5 | 27 + 5 = 32 |

Time Complexity: O(N2)        Space Complexity: O(1)

| Subarrays |  |  |
| --- | --- | --- |
| 3 |  |  |
| 3 | 2 |  |
| 3 | 2 | 5 |
|  | 2 |  |
|  | 2 | 5 |
|  |  | 5 |
| 3(3) | 4(2) | 3(5) |

Observation:

The factors which are highlighted represents the no. of subarrays in which a particular element is contributed

Generalization:

| 0 |  |  |  | i-1 | i | i+1 |  |  |  |  | N-1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Starting Index = [ 0, i] = i + 1     i elements + 0 as well  i + 1

Ending Index = [i+1, N-1] = N – i   N elements – i elements  N - i

Total Subarrays in which element at index i is present, (i + 1) * (N – i)

If index is 2 and N is 6, (2 + 1) * (6 – 2) = 3 * 4 = 12

Approach:

Iterate over each and every index i calculate the count of subarrays in which A[i] is present.

Calculate the contribution of A[i] using A[i] * (i + 1) * (N – i)

Time Complexity: O(N)      Space Complexity: O(1)

Total Subarrays of length ‘k’:

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Array - A | 3 | 2 | 5 | 1 | 6 | 8 | 10 |

| k | Total no. of Subarrays | Starting Index | Ending Index |
| --- | --- | --- | --- |
| 1 | n | 0 | k |
| 2 | n-1 | 1 | k+1 |
| 3 | n-2 | 2 | k+2 |
| … | … | … | … |
| n-2 | 3 | n-k-2 | n-2 |
| n-1 | 2 | n-k-1 | n-1 |
| n | 1 | n-k | n |

Total subarrays of length k = N – k + 1

The first subarray starts at index 0: A[0 : k]

The second subarray starts at index 1: A[1 : k+1]

...

The last valid starting index is n - k: A[n - k : n]

So, the number of possible starting points = n - k + 1

--------------------------------------------------------------------------------------------------------------

Maximum Subarray sum of length k

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Array - A | -3 | 4 | -2 | 5 | 3 | -2 |

| s | e | Sum |  |
| --- | --- | --- | --- |
| 0 | 2 | A[0] + A[1] + A[2] |  |
| 1 | 3 | sum + A[3] - A[0] |  |
| 2 | 4 | sum + A[4] - A[1] |  |
| 3 | 5 | sum + A[5] - A[2] |  |

Time Complexity: O(N)        Space Complexity: O(1)

Using Sliding Window technique:

Subarray with given sum and length

Maximum subarray sum of fixed length

Max Sum Contiguous Subarray (Maximum Subarray)

--------------------------------------------------------------------------------------------------------------

Find H-Index

--------------------------------------------------------------------------------------------------------------

Array Sum

Sum of Array

--------------------------------------------------------------------------------------------------------------

Array Search

--------------------------------------------------------------------------------------------------------------

Sorted Array Search

Search in Rotated Sorted Array II

-------------------------------------------------------------------------------------------------------------

Searching in an Array

Sort Array II

Sort Colors

--------------------------------------------------------------------------------------------------------------

Subarray with given sum

**********************************************************************************

Minimum Swaps

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Array - A | 1 | 3 | 5 | 2 | 8 | 6 | 4 |

Approach:

Step-1: Count the number of elements lesser than or equal to B  Considered as windowSize

Step-2: Count the number of elements lesser than or equal to B within the windowSize  Considered as countInWindowSize

Step-3: Update countInWindowSize based on:

From windowSize to Array Count:

countInWindowSize will reduced by 1 if A[index – windowSize] <= B

countInWindowSize will increased by 1 if A[index] <= B

Step-4: Return the result as windowSize - countInWindowSize

🧠 Minimum Swaps Formula:

Let’s define:

count = number of elements in A that are ≤ B

Then, we slide a window of size count across the array.

In each window, count how many elements are ≤ B — call this good.

The minimum swaps = count - max(good_in_window)

✅ Step-by-step Dry Run:

🔹 Step 1: Count elements ≤ B

We count how many elements in A are ≤ 5:

[1, 3, 5, 2, 8, 6, 4] → elements ≤ 5 are [1, 3, 5, 2, 4] → count = 5

So, we need to bring 5 elements ≤ 5 together in the array.

🔹 Step 2: First window of size 5

We check how many of those "good" elements are in the first window of size 5:

Window: [1, 3, 5, 2, 8]

Values ≤ 5: [1, 3, 5, 2] → current_good = 4

Set max_good = 4

🔹 Step 3: Slide the window

Now we slide the window across the array, one index at a time.

➤ Move window: from [1, 3, 5, 2, 8] → [3, 5, 2, 8, 6]

Element leaving = 1 (≤ 5) → current_good -= 1 → now current_good = 3

Element entering = 6 (> 5) → current_good stays 3

max_good remains 4

➤ Move window: [5, 2, 8, 6, 4]

Element leaving = 3 (≤ 5) → current_good -= 1 → current_good = 2

Element entering = 4 (≤ 5) → current_good += 1 → current_good = 3

max_good remains 4

🧮 Final Calculations:

Total elements to group together: count = 5

Maximum "good" elements found in any window = max_good = 4

So, minimum swaps needed = count - max_good = 5 - 4 = 1

✅ Answer: 1

--------------------------------------------------------------------------------------------------------------

Subarray with least average

✅ Problem Statement:

Given:

An array A of length n

An integer k (size of the subarray)

Find the starting index of the subarray of length k that has the least average.

🔍 Key Idea: Sliding Window of Size k

Compute the sum of the first k elements.

Slide the window one element at a time:

Subtract the element going out of the window.

Add the new element coming into the window.

Track the minimum sum and the corresponding starting index.

A = [3, 7, 90, 20, 10, 50, 40]          k = 3

Step-by-step:

Subarrays of length 3:

[3, 7, 90] → sum = 100 → avg = 33.33

[7, 90, 20] → sum = 117

[90, 20, 10] → sum = 120

[20, 10, 50] → sum = 80 → ✅ least so far

[10, 50, 40] → sum = 100

Answer: starting index = 3, subarray = [20, 10, 50]

Time Complexity: O(n)        Space Complexity: O(1)

SuperStream Engineers

--------------------------------------------------------------------------------------------------------------

Counting Subarrays

Ex: A = [1, 2, 3]            B = 5

| Index | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Array - A | 1 | 2 | 3 |

🧠 Sliding Window Strategy (Two Pointers):

Initialize two pointers: start = 0, end = 0, and sum = 0.

Expand end while sum < B.

Every time a valid window [start, end] is found, all subarrays ending at end and starting from start to end are valid.

Move start forward and update the sum when the window becomes invalid.

🧠 Step-by-step Execution:

| s | e | Sum | Count (sum < B) |
| --- | --- | --- | --- |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 1 + 1 + 2 = 4 | 1 |
| 0 | 2 | 1 + 4 + 1+ 2 + 3 = 11 | 0 |
| 1 | 1 | 2 | 1 |
| 1 | 2 | 2 + 3 = 5 | 0 |
| 2 | 2 | 3 | 1 |
| Total Count | 4 |  |  |

--------------------------------------------------------------------------------------------------------------

Good Subarrays

**********************************************************************************

Special Indices

A special index is any position in an array that satisfies a specific condition based on the values or structure of the array.

Count the number of special indices such that removing the element at that index makes the sum of even-indexed and odd-indexed elements equal.

Common Types of "Special Indices"

Equal Sum on Left and Right

An index i is special if:

sum(arr[0…i−1]) = sum(arr[i+1…n−1])

Often called a pivot index or balanced index.

Even and Odd Index Conditions

Example: An index is special if the sum of even-indexed elements equals the sum of odd-indexed elements after removing that index.

This was a popular interview-style problem.

Value-based Special Index

An index i is special if arr[i] is:

Greater than both neighbours

A local minimum or maximum

Equal to its index (arr[i] == i)

Prime Index / Prime Value

An index is special if:

It’s a prime number

Or if the value at that index is prime

Approach:

Calculate oddPrefixSum and evenPrefixSum arrays

Iterate on each index & check if it is special index by calculating evenSum and oddSum using below formulas.

Sum of all odd indices after removing i = Sum of all odd indices [0, i -1] + Sum of all even indices [i+1, n-1]

oddSum = oddSum[0, i -1] + evenSum[i+1, n-1]

oddSum = oddPrefixSum[i – 1] + evenPrefixSum[n-1] – evenPrefixSum[i]

Sum of all even indices after removing i = Sum of all even indices [0, i -1] + Sum of all odd indices [i+1, n-1]

evenSum = evenSum[0, i -1] + oddSum[i+1, n-1]

evenSum = evenPrefixSum[i – 1] + oddPrefixSum[n-1] – oddPrefixSum[i]

Time Complexity: O(N)      Space Complexity: O(N)

**********************************************************************************

Min Max (Closest MinMax)

Given an array of N integers, return the length of smallest subarray which contains both maximum and minimum elements of an array.

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Array - A | 1 | 2 | 3 | 1 | 3 | 4 | 6 | 4 | 6 | 3 |
| Ans: 4 |  |  |  |  |  |  |  |  |  |  |
| Index | 0 | 1 | 2 | 3 | 4 | 5 |  |  |  |  |
| Array - A | 8 | 8 | 8 | 8 | 8 | 8 |  |  |  |  |
| Ans: 1 |  |  |  |  |  |  |  |  |  |  |

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Array - A | 3 | 2 | 1 | 6 | 1 | 7 | 8 | 7 |

Ans: 3

Brute Force Approach:

Calculate min and max of an array

Consider each and every subarray – iterate on that subarray to check if both max and min exists or not

If yes, calculate its length [ e-s+1 ] and compare with global answer

Ans = Math.Min(ans, e-s+1)

Time Complexity: O(N3)

Observation:

There must be exactly one occurrence of min and max element

Min & max elements should be the end point of subarray

Case-1: [Min, …, Max]

Case-2: [Max, …, Min]

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Array - A | 2 | 2 | 6 | 4 | 5 | 1 | 5 | 2 | 6 | 4 | 1 |

Ans: 3

Explanation:

Min = 1, Max = 6    ans = 11  array size

Last_max_found = -1, Last_min_found = -1

When i = 2, A[2] = 6

Last_max_found = 2, Last_min_found = -1

When i = 5, A[5] = 1

ans = Math.Min(11, 5-2+1) = Math.Min(11,4) = 4

Last_max_found = 2, Last_min_found = 5

When i = 8, A[8] = 6

ans = Math.Min(4, 8-5+1) = Math.Min(4,4) = 4

Last_max_found = 8, Last_min_found = 5

When i = 10, A[10] = 1

ans = Math.Min(4, 10-8+1) = Math.Min(4,3) = 3

Last_max_found = 8, Last_min_found = 10

Time Complexity: O(N)      Space Complexity: O(1)

Max Min

**********************************************************************************

Best Time to Buy and Sell Stocks I

🧠 Key Insight

Tracks the maximum future selling price as we go backwards, and calculates how much profit could be made if we bought at A[i].

🧩 Line-by-Line Explanation

Start by setting the max to the last day's price.

This max represents the best price you can sell for in the future (starting from the end).

int profit = 0;

int maxProfit = 0;

profit: profit for the current day if we buy on that day.

maxProfit: keeps track of the best (highest) profit overall.

for (int i = N - 2; i >= 0; i--)

Start from the second-to-last day and move backwards to the start of the list.

if (max < A[i]){

max = A[i];

}

If today’s price A[i] is higher than max, update max.

Why? Because we want to keep track of the maximum future price to sell at.

profit = max - A[i];

This is how much we’d make if we buy at A[i] and sell at the highest future price (max).

if (maxProfit < profit) {

maxProfit = profit;

}

Keep updating the maximum profit found so far.

return maxProfit;

Finally, return the maximum profit from any single transaction.

✅ Example Walkthrough

A = [1, 4, 5, 2, 4]

Going backward:

Start: max = 4, maxProfit = 0

i = 3 (A[3] = 2) → profit = 4 - 2 = 2 → maxProfit = 2

i = 2 (A[2] = 5) → max = 5 → profit = 0

i = 1 (A[1] = 4) → profit = 1 → maxProfit = 2

i = 0 (A[0] = 1) → profit = 5 - 1 = 4 → maxProfit = 4 ✅

Final result: 4

🔁 Summary

This is a reverse traversal version of the classic one-transaction stock profit problem. It works by:

Keeping track of the maximum price, you can sell at in the future

Calculating potential profit for buying on the current day

Updating the max profit accordingly

Time Complexity: O(n)
Space Complexity: O(1)

-------------------------------------------------------------------------------------------------------------

Best Time to Buy and Sell Stocks II

✅ Key Rule

Buy and sell multiple times.

Must sell before buying again.

📈 Goal

Accumulate profit every time the price goes up from one day to the next.

🧠 Greedy Approach (Optimal)

If today's price is less than tomorrow's, buy today and sell tomorrow — this gives a profit.

📊 Example

A = [1, 5, 3, 6, 4, 8]

Buy at 1, sell at 5 → profit = 4

Buy at 3, sell at 6 → profit = 3

Buy at 4, sell at 8 → profit = 4

Total profit = 11

🧠 Why This Works

It adds all profitable moves without needing to know local minima/maxima explicitly. Each "hill" contributes to the final profit.

🕒 Time and Space Complexity

Time: O(n)          Space: O(1)

Python:

C#:

--------------------------------------------------------------------------------------------------------------

Best Time to Buy and Sell Stocks III

🔁 Max 2 complete transactions
🛑 No overlapping — can't hold two stocks at once

🎯 Goal

Return the maximum profit achievable with at most 2 transactions.

✅ Optimal Approach: Dynamic Programming – O(n)

We solve the problem by splitting it into two parts:

Compute max profit from 0 to i (first transaction)

Compute max profit from i to end (second transaction)

Sum both parts to find the best split

💡 Key Insight

For each day i, we try:

One transaction before or on day i

One transaction after day i

Then take the maximum of all such combinations.

✨ Step-by-Step Explanation

🔧 Goal: Optimize to O(n) time and O(1) space

We can do this using 4 variables instead of arrays, simulating the two buy/sell transactions as we go.

🧠 Optimized Logic (4 Variables)

We maintain:

buy1: Max money left after 1st buy (we want this to be as negative as possible)

sell1: Max profit after 1st sell

buy2: Max money left after 2nd buy (considering profit from sell1)

sell2: Max profit after 2nd sell

🔄 Update logic on each price:

buy1 = max(buy1, -price)

sell1 = max(sell1, buy1 + price)

buy2 = max(buy2, sell1 - price)

sell2 = max(sell2, buy2 + price)

🕒 Time and Space Complexity

Time: O(n)

Space: O(n)

Answer:

C#:

🧪 Dry Run on Example: [3,3,5,0,0,3,1,4]

Step-by-step updates:

Initial: buy1 = -∞, sell1 = 0, buy2 = -∞, sell2 = 0

After day-by-day updates, sell2 ends up as 6

--------------------------------------------------------------------------------------------------------------

Stock Buy and Sell – Max 2 Transactions Allowed

--------------------------------------------------------------------------------------------------------

Best Time to Buy and Sell Stocks IV

🧪 Input:

int[] prices = {3, 2, 6, 5, 0, 3};           int k = 2;

✅ Goal:

Maximize profit using at most 2 transactions.

📐 Key Variables:

n = 6 (number of days)

dp[2][6] → rolling 2D array storing max profits

dp[0][...]: previous transaction level

dp[1][...]: current transaction level

maxDiff: tracks the best prior buy opportunity

🔁 Outer Loop: t = 1 to 2 (Transaction number)

🔄 1st Transaction (t = 1)

| Day | prices[d] | maxDiff | dp[1][d] | Comment |
| --- | --- | --- | --- | --- |
| 0 | 3 | -3 | 0 | Initialize |
| 1 | 2 | max(-3, 0-2) = -2 | max(0, 2-2) = 0 | No profit yet |
| 2 | 6 | max(-2, 0-6) = -2 | max(0, 6-2) = 4 | Buy at 2, sell at 6 |
| 3 | 5 | -2 | max(4, 5-2) = 4 | No improvement |
| 4 | 0 | max(-2, 0-0) = 0 | max(4, 0+0) = 4 | Still no new profit |
| 5 | 3 | 0 | max(4, 3+0) = 4 | Still max is 4 |

👉 dp[1] after t=1 → [0, 0, 4, 4, 4, 4]

🔄 2nd Transaction (t = 2)

Now prev = dp[1], curr = dp[0] (alternate rows)

Reset maxDiff = -prices[0] + dp[1][0] = -3 + 0 = -3

| Day | prices[d] | maxDiff | dp[0][d] | Comment |
| --- | --- | --- | --- | --- |
| 0 | 3 | -3 | 0 | Initial day |
| 1 | 2 | max(-3, 0-2) = -2 | max(0, 2-2) = 0 | Still no profit |
| 2 | 6 | max(-2, 0-6) = -2 | max(0, 6-2) = 4 | Buy at 2, sell at 6 |
| 3 | 5 | max(-2, 4-5) = -1 | max(4, 5-1) = 4 | Still 4 |
| 4 | 0 | max(-1, 4-0) = 4 | max(4, 0+4) = 4 | No better profit |
| 5 | 3 | 4 | max(4, 3+4) = 7 | 🤑 Buy at 0, sell at 3 (second trade) |

👉 dp[0] after t=2 → [0, 0, 4, 4, 4, 7]

✅ Final Result:

Return dp[k % 2][n - 1] = dp[0][5] = 7

📊 Final Profit = 7

💼 Trades:

Buy at 2, Sell at 6 → Profit = 4

Buy at 0, Sell at 3 → Profit = 3
Total = 4 + 3 = 7

C#:

**********************************************************************************

Stack

Stack is a linear data structure that follows LIFO (Last in First Out) principle.

Insert and delete elements from the top

Only have access to top element

🔹 Basic Operations:

| Operation | Description |
| --- | --- |
| push(x) | Add x to the top |
| pop() | Remove and return the top element |
| peek() or top() | Return the top without removing |
| isEmpty() | Check if the stack is empty |

✅ Stack Behaviour:

Insert (Push): Add an element to the top

Delete (Pop): Remove the top element

Access Top (Peek): View the top element only

No access to internal elements

Function Calls / Call Stack / Function Stack

The call stack is a stack data structure used by the runtime system to keep track of function calls.

Each time a function is called:

A stack frame is pushed onto the call stack.

It contains: function arguments, return address, local variables, etc.

When a function returns:

Its stack frame is popped, and execution resumes at the return address.

📦 Stack Frame Contents:

Each stack frame typically includes:

Function parameters

Local variables

Return address (where to go back after the function)

Possibly saved registers (in lower-level languages)

🧠 Key Concepts:

| Term | Meaning |
| --- | --- |
| Call Stack | A stack that tracks function calls |
| Stack Frame | An entry on the call stack with a function's context |
| Stack Overflow | Happens when too many functions calls overflow stack memory (e.g., infinite recursion) |

✅ Execution Flow & Call Stack

Execution always starts from the main() function
✔️ This is true in languages like C, C++, and Java, where main() is the entry point of the program.
⚠️ In Python, main() is a convention, not a requirement. Python starts executing from the top-level script code.

Whenever a function (method) is called, it is added to the call stack
✔️ This is true for all modern programming languages. The call stack is a special kind of memory structure that keeps track of function calls.

When the function completes, it is removed from the stack
✔️ The stack frame (i.e. the memory allocated for that function's execution) is popped off the stack.

Once all execution is done, all methods are removed from the stack
✔️ At the end of a program's execution, the call stack is empty.

✅ Memory: Heap vs Stack

In Python: Variables are stored in the Heap
✔️ In Python, most objects (like lists, dictionaries, user-defined objects) live on the heap, and variable names (identifiers) are references stored in stack frames.

In C++ and Java: Variables are stored in memory

C++:

Stack: Local primitive variables and function calls.

Heap: Dynamically allocated memory (new, malloc).

Java:

Heap: All objects are stored here.

Stack: Primitive local variables and object references.

🧠 Stack & Heap – Key Concepts

✅ 1. Stack – Temporary Memory

The stack is a special region of memory used for:

Function/method calls.

Local variables.

Return addresses.

It is called "temporary" memory because:

Memory is automatically allocated when a function is called.

It is deallocated (removed) when the function ends.

💡 Once the program completes, the call stack is automatically cleared.

✅ 2. Heap – Dynamic/Managed Memory

The heap is used for storing data that:

Has a longer lifespan (e.g. objects, arrays).

Is created dynamically (e.g. using new in C++/Java or constructors in Python).

In most languages, you must manage heap memory (either manually or via a garbage collector).

✅ 3. Default Values in Arrays

When you create an array in Java or C++, the default values depend on the data type

✅ 4. Reference Variables

A reference variable stores the address (or pointer) of the actual data in memory.

It does not contain the data itself, but a link to it.

✅ 5. Stack & Heap: Logical but Backed by Physical RAM

Both stack and heap are logical segments of memory defined by the OS and programming language.

Physically, they reside in the computer’s RAM (main memory).

📝 Summary (in one line each):

Stack: Temporary memory for function calls and local variables. Auto-managed.

Heap: Dynamic memory for objects and data with longer lifespan. Managed manually or by GC.

Reference variables: Store memory addresses, not actual data.

Default values: Depend on language and data type; C++ doesn’t guarantee them unless initialized.

All memory (stack/heap) lives in physical RAM, but is logically separated by the OS/runtime.

Reference variable always stores the address of an array

Next Greater Element

**********************************************************************************

2D Arrays

Array of arrays (rows × columns)

Accessing the element like arr[i][j]

Quiz:

**********************************************************************************

Sorting

Arranging data in ascending or descending order based on the parameter

Parameters:

Value of elements in an array

Count of factors

Ex:

A[] = {2, 3, 9, 12, 17, 19}  Increasing based on value of elements

A[] = {19, 16, 5, 2, -1, -19}  Decreasing based on value of elements

A[] = {2, 7, 4, 9, 6, 10}  Increasing based on count of factors

Why sorting?

Sorting is essential for organizing, analyzing, searching and presenting data efficiently in various applications.

Sorting Library:

Array.Sort(arr)   To sort arrays

Collections.Sort(arr)   To sort array list

🧠 What is a Comparator?

A comparator is an object or function that defines a custom comparison logic between two objects.

Instead of using the default comparison (like <, ==, or natural ordering), you provide your own logic — for example:

Sorting objects by age instead of name.

Sorting strings by length.

| Algorithm | Time (Avg) | Time (Worst) | Stable | Space |
| --- | --- | --- | --- | --- |
| Bubble Sort | O(n²) | O(n²) | ✅ | O(1) |
| Selection Sort | O(n²) | O(n²) | ❌ | O(1) |
| Insertion Sort | O(n²) | O(n²) | ✅ | O(1) |
| Merge Sort | O(n log n) | O(n log n) | ✅ | O(n) |
| Quick Sort | O(n log n) | O(n²) | ❌ | O(log n) |
| Heap Sort | O(n log n) | O(n log n) | ❌ | O(1) |
| Counting Sort | O(n + k) | O(n + k) | ✅ | O(k) |
| Radix Sort | O(nk) | O(nk) | ✅ | O(n + k) |
| Bucket Sort | O(n + k) | O(n²) | ✅ | O(n + k) |

**********************************************************************************

Selection Sort

Selection Sort is a simple comparison-based sorting algorithm.

It sorts an array by repeatedly finding the minimum (or maximum) element from the unsorted portion and placing it at the beginning (or end) of the sorted part.

🔁 Algorithm Steps:

Loop through the array from start to end.

For each position i, find the index of the minimum element in the subarray [i... n-1].

Swap it with the element at position i.

Repeat until the array is sorted.

arr = [64, 25, 12, 22, 11]

Step 1: i = 0

Find the smallest element from index 0 to 4.

Smallest = 11 (at index 4)

Swap arr[0] and arr[4] → [11, 25, 12, 22, 64]

Step 2: i = 1

Find the smallest element from index 1 to 4.

Smallest = 12 (at index 2)

Swap arr[1] and arr[2] → [11, 12, 25, 22, 64]

Step 3: i = 2

Find the smallest element from index 2 to 4.

Smallest = 22 (at index 3)

Swap arr[2] and arr[3] → [11, 12, 22, 25, 64]

Step 4: i = 3

Find the smallest element from index 3 to 4.

Smallest = 25 (already in place)

No swap needed.

Step 5: i = 4

Only one element left → already sorted.

🧠 Key Concepts:

Divides the array into sorted and unsorted parts.

Initially, the sorted part is empty.

In every iteration, it selects the minimum element from the unsorted part and moves it to the end of the sorted part.

Repeats until the whole array is sorted.

------------------------------------------------------------------------------------------------------------

🔍 Insertion Sort

Insertion Sort builds a sorted array one element at a time, by inserting each new element into its correct position within the already sorted portion.

🧠 Concept:

Start with the 2nd element (index 1).

Compare it backward with elements before it.

Shift larger elements forward to make room.

Insert the current element in the correct place.

✅ It's in-place and stable.

🧪 Dry Run Example

Input:

int[] arr = { 5, 2, 4, 6, 1, 3 };

| i | key | Before Shift | After Shift | Result |
| --- | --- | --- | --- | --- |
| 1 | 2 | [5, 2, 4, 6, 1, 3] | [5, 5, 4, 6, 1, 3] | [2, 5, 4, 6, 1, 3] |
| 2 | 4 | [2, 5, 4, 6, 1, 3] | [2, 5, 5, 6, 1, 3] | [2, 4, 5, 6, 1, 3] |
| 3 | 6 | [2, 4, 5, 6, 1, 3] | - (no shift) | [2, 4, 5, 6, 1, 3] |
| 4 | 1 | [2, 4, 5, 6, 1, 3] | [2, 4, 5, 6, 6, 3] → [1, 2, 4, 5, 6, 3] |  |
| 5 | 3 | [1, 2, 4, 5, 6, 3] | [1, 2, 4, 5, 6, 6] → [1, 2, 3, 4, 5, 6] |  |

**********************************************************************************

Elements Removal (find minimum cost):

To find the minimum cost a > b > c > d delete(remove) elements in decreasing order.

| A[] = {2, 1, 4} |  |  | A[] = {a, b, c, d} |  |  |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
| Removal Element | Cost |  |  | Removal Element | Cost |
| 4 | 2 + 1 + 4 = 7 |  |  | a | a + b + c + d |
| 2 | 2 + 1 = 3 |  |  | b | b + c + d |
| 1 | 1 |  |  | c | c + d |
| Total Minimal Cost | 11 |  |  | d | d |
|  |  |  |  | Total Minimal Cost | a + 2b + 3c + 4d |

Approach:

Sort the array in increasing order

Iterate each and every element from n-1 to 0 to find the minimal cost

Qn: Given an array arr[] get 4 smaller elements

✅ Method 1: Using Sorting (Built-in)

Array.Sort(arr);

int[] smallest = arr.Take(4).ToArray(); // or use a loop

✅ Simple

❌ Time Complexity: O(N log N), which is more than needed for just 4 elements

✅ Method 2: Selection Technique (Optimized O(N))

💡 Idea:

Run a loop only 4 times, each time selecting the minimum element from the remaining unsorted part.

Similar to the first 4 iterations of Selection Sort.

Time: O(4×N) = O(N)

Code Link: Get 4 smaller elements

Note:

Instead of keeping min at start, if we keep max at start, we get descending order.

--------------------------------------------------------------------------------------------------------------

Maximum Product Subarray

Given an array arr[], find max product of any two elements

arr[] = {5, 2, 6, 10, 8}          Ans: 80

Idea:

Find max1, max2 and min1, min2 of an array

Calculate the product of max1 and max2 as result1

Calculate the product of min1 and min2 as result2

Find the max(result1, result2)

Sample Input: arr = [2, 3, -2, 4]  n = 4

Initial State:

max = arr[0] = 2

min = arr[0] = 2

maxSoFar = 2

Iteration 1 (i = 1, arr[i] = 3):

tempMax = 2

max = max(3, max(3 * 2, 3 * 2)) = max(3, max(6, 6)) = 6

min = min(3, min(3 * 2, 3 * 2)) = min(3, min(6, 6)) = 3

maxSoFar = max(2, 6) = 6

Iteration 2 (i = 2, arr[i] = -2):

tempMax = 6

max = max(-2, max(-2 * 6, -2 * 3)) = max(-2, max(-12, -6)) = -2

min = min(-2, min(-2 * 6, -2 * 3)) = min(-2, min(-12, -6)) = -12

maxSoFar = max(6, -2) = 6

Iteration 3 (i = 3, arr[i] = 4):

tempMax = -2

max = max(4, max(4 * -2, 4 * -12)) = max(4, max(-8, -48)) = 4

min = min(4, min(4 * -2, 4 * -12)) = min(4, min(-8, -48)) = -48

maxSoFar = max(6, 4) = 6

Final Output:

return maxSoFar = 6

Conclusion:

For arr = [2, 3, -2, 4], the maximum product subarray is [2, 3], with a product of 6.

Python:

Maximum product of two numbers

Maximum Product Subarray

**********************************************************************************Second largest element of an array

Starting Index: [0, i] => i + 1          Ending Index: [i, N-1] => N – i

Total Subarrays of length k: N – K + 1

--------------------------------------------------------------------------------------------------------------

Noble Integers

An arr[i] is noble if count of elements smaller than arr[i] is equal to arr[i]

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Array - A | 1 | -5 | 3 | 5 | -10 | 4 |

Distinct Integers

Approach:

If we sort arr[] in increasing order, all elements less than arr[i] will be in left side

After sorting:

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Array - A | -10 | -5 | 1 | 3 | 4 | 5 |

| Index(i) | A[i] | Elements < A[i] | Count of Elements < A[i] | IsNoble |
| --- | --- | --- | --- | --- |
| 0 | -10 |  | 0 | No |
| 1 | -5 | {-10} | 1 | No |
| 2 | 1 | {-10, -5} | 2 | No |
| 3 | 3 | {-10, -5, 1} | 3 | Yes |
| 4 | 4 | {-10, -5, 1, 3} | 4 | Yes |
| 5 | 5 | {-10, -5, 1, 3, 4} | 5 | Yes |

Observation:

Count of elements < A[i] = i, if A[] sorted in ascending order and having distinct elements

Duplicate elements

| Index | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Array - A | -10 | 1 | 1 | 3 | 100 |

| Index(i) | A[i] | Elements < A[i] | Count of Elements < A[i] | IsNoble |
| --- | --- | --- | --- | --- |
| 0 | -10 |  | 0 | No |
| 1 | 1 | {-10} | 1 | Yes |
| 2 | 1 | {-10} | 1 | Yes |
| 3 | 3 | {-10, 1, 1} | 3 | Yes |
| 4 | 100 | {-10, 1, 1, 3} | 4 | No |

Observation:

No. of elements < A[i] != i  It’s not matching in few cases because of repetition

For which all indices, count of elements < A[i] = i

When an element occurs first time, count of elements < A[i] = i

When elements repeat, count of elements < A[i], won’t change

Time Complexity: O(N*log N)          Space Complexity: O(1)

**********************************************************************************

Kth Smallest Element

--------------------------------------------------------------------------------------------------------------

Plus One

Add One To Number

--------------------------------------------------------------------------------------------------------------

Floor in a Sorted Array

--------------------------------------------------------------------------------------------------------------

Largest subarray with 0 sum

🧠 Core Idea: Use Prefix Sum and a Dictionary

Prefix Sum:

Keep track of the cumulative sum as you go through the array.

If you encounter the same prefix sum again, it means the subarray between those two occurrences sums to 0.

Dictionary (sumIndexMap):

Stores the first index at which each prefix sum occurs.

Helps us quickly determine the length of a subarray that sums to 0.

✅ Code with Line-by-Line Explanation:

Input:

arr = [15, -2, 2, -8, 1, 7, 10, 23]

Prefix sum trace:

| Index | Value | Prefix Sum | Action | maxLength |
| --- | --- | --- | --- | --- |
| 0 | 15 | 15 | First time seen → store index 0 | 0 |
| 1 | -2 | 13 | First time seen → store index 1 | 0 |
| 2 | 2 | 15 | Seen before at index 0 → length = 2 | 2 |
| 3 | -8 | 7 | First time seen → store index 3 | 2 |
| 4 | 1 | 8 | First time seen → store index 4 | 2 |
| 5 | 7 | 15 | Seen before at index 0 → length = 5 | 5 |
| ... |  |  |  |  |

--------------------------------------------------------------------------------------------------------------

Indexes of Subarray Sum

**********************************************************************************

Bit Manipulation Basics

Decimal Number System

Also known as Base-10 system.

Each digit takes value from 0 – 9 (10 digits).

Position of each digit represents the power of 10.

Eg:   342 = 300 + 40 + 2 = 3 * 103 + 4 * 101 + 2 * 100

Binary Number System

Also known as Base-2 system, used in digital electronics and computing.

Only 2 digits: 0 and 1

Each digit represents the power of 2

Eg:   110    1 * 22 + 1 * 21 + 0 * 20     = 4 + 2 + 0   = 6

1011   1 * 23 + 0 * 22 + 1 * 21 + 1 * 20   = 8 + 0 + 2 + 1   = 11

Binary to Decimal Conversion:

| 3 | 2 | 1 | 0 |  |  |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 0 | 1 |  |  |
|  |  |  |  |  | 1 * 20 = 1 |
|  |  |  |  |  |  |
|  |  |  |  |  | 0 * 21 = 0 |
|  |  |  |  |  |  |
|  |  |  |  |  | 1 * 22 = 4 |
|  |  |  |  |  |  |
|  |  |  |  |  | 1 * 23 = 8 |
|  |  |  |  |  |  |
|  |  |  |  |  | 13 |

Decimal to Binary Conversion:

Using long division method

(20)10 = (10100)2

Addition of decimal numbers

|  |  | Digit | Carry |
| --- | --- | --- | --- |
| 368 |  | 11 % 10 | 11 // 10 |
| 253 |  | 12 % 10 | 12 // 10 |
| 621 |  | 6 % 10 | 6 // 10 |

Addition of binary numbers

Ensure the values are right aligned

|  |  | Digit | Carry |
| --- | --- | --- | --- |
| 10101 | 21 | 2 % 2 | 2 // 2 |
| 1101 | 13 | 1 % 2 | 1 // 2 |
| 100010 | 34 | 2 % 2 | 2 // 2 |
|  |  | 2 % 2 | 2 // 2 |
|  |  | 2 % 2 | 2 // 2 |
|  |  | 1 % 2 | 1 // 2 |

Add Binary Strings

**********************************************************************************

Bitwise Operators

Operators used to perform operations on individual bits of binary numbers

Used to manipulate binary data

0  false / unset

1  true / set

Bitwise AND (&)

Performs logical AND operations on each pair of corresponding bits.

Return 1 only if both bits are set(true) else return 0.

| Value 1 | Value 2 | Result |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Bitwise OR (|)

Performs logical OR operations on each pair of corresponding bits

Return 1 if either of the bits are set(true), else return 0

| Value 1 | Value 2 | Result |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

Binary XOR (^)

Performs logical XOR (exclusively OR) operations on each pair of corresponding bits

Return 1 if corresponding bits in input are different, else return 0

| Value 1 | Value 2 | Result |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Bitwise NOT (! / ~)

Takes single binary number as input and performs logical NOT operation on corresponding bits.

Resulting bit is opposite.

| Value | Result |
| --- | --- |
| 0 | 1 |
| 1 | 0 |

**********************************************************************************

Binary representation of negative numbers

In computers, negative numbers are represented using a system called Two's Complement.

Represent -5 in an 8-bit signed integer

🔢 Example: 8-bit binary representation

Let’s use 8-bit numbers (i.e., one byte).

The range is -128 to 127

🟩 Positive number: 5

Binary of 5 in 8 bits: 00000101

🟥 Negative number: -5 (Using Two's Complement)

To get the binary of -5:

Start with 5: 00000101

Invert all bits (1's complement): 11111010

Add 1: 11111011

✅ So, binary of -5 in 8-bit two's complement is: 11111011

🧠 Why Two's Complement?

Only one representation for 0

Simple hardware: same logic for addition/subtraction

Easy sign detection: MSB (Most Significant Bit)

If MSB = 0, number is positive

If MSB = 1, number is negative

⚠️ Example Breakdown: -1 in 8 bits

Start with 1: 00000001

Invert bits: 11111110

Add 1: 11111111

✅ -1 → 11111111

🔍 Let's take 11111011 (8 bits) and find out what number it represents:

Step 1: Check the leading bit

1 (leftmost bit) → means it's a negative number.

Step 2: Find the two's complement to get the magnitude

To determine what negative number it is, take the two's complement of 11111011:

Invert the bits (one's complement): 00000100

Add 1: 00000101 → This is 5 in decimal.

So, the magnitude is 5, and since the original binary had a leading 1, it’s -5.

✅ Final Interpretation:

11111011 in two's complement (8-bit) = -5 (decimal)

**********************************************************************************

2D Matrices

Array is a collection of same data type elements stored in a contiguous memory.

Matrix id defined as array of arrays

Matrix is also called as 2D Array

Column Sum

Row Sum

**********************************************************************************

Anti Diagonals

An anti-diagonal is a diagonal that runs from top-right to bottom-left. For a given N×N matrix, there are 2N−1 anti-diagonals.

Example:

Given:

1 2 3

4 5 6

7 8 9

Anti-diagonals:

[1]

[2, 4]

[3, 5, 7]

[6, 8]

[9]

Formatted with padding (0) as required:

1 0 0

2 4 0

3 5 7

6 8 0

9 0 0

✅ Strategy:

There are 2N − 1 anti-diagonals.

Each element at position (i, j) belongs to the anti-diagonal at index i + j.

Create a result matrix of size (2N−1) ×N, initialized to 0.

Iterate through the matrix and place each element in the corresponding anti-diagonal row and in increasing column order (based on how many elements are already in that anti-diagonal).

🧪 Input:

A = [

[1, 2, 3],

[4, 5, 6],

[7, 8, 9]

]

🔍 Step-by-Step Dry Run

Step 1: Initialize

rows = 3

columns = 3

size = 2 * rows - 1 = 5

result will be a list of 5 rows, each with 3 elements initialized to 0:

result = [

[0, 0, 0],

[0, 0, 0],

[0, 0, 0],

[0, 0, 0],

[0, 0, 0]

]

Step 2: Traverse input and fill anti-diagonals

We loop through each cell in matrix A, and insert its value into the appropriate anti-diagonal row (index = row + col), and find the first 0 slot in that row to place it.

🔁 First outer loop: row = 0

→ col = 0

diagIndex = 0 + 0 = 0

Place A[0][0] = 1 at first 0 in result[0]

result[0] = [1, 0, 0]

→ col = 1

diagIndex = 0 + 1 = 1

Place A[0][1] = 2 in result[1][0]

result[1] = [2, 0, 0]

→ col = 2

diagIndex = 0 + 2 = 2

Place A[0][2] = 3 in result[2][0]

result[2] = [3, 0, 0]

🔁 row = 1

→ col = 0

diagIndex = 1 + 0 = 1

First 0 in result[1] is at index 1

Place A[1][0] = 4 in result[1][1]

result[1] = [2, 4, 0]

→ col = 1

diagIndex = 2

Place A[1][1] = 5 in result[2][1]

result[2] = [3, 5, 0]

→ col = 2

diagIndex = 3

Place A[1][2] = 6 in result[3][0]

result[3] = [6, 0, 0]

🔁 row = 2

→ col = 0

diagIndex = 2

First 0 in result[2] is at index 2

Place A[2][0] = 7 in result[2][2]

result[2] = [3, 5, 7]

→ col = 1

diagIndex = 3

Place A[2][1] = 8 in result[3][1]

result[3] = [6, 8, 0]

→ col = 2

diagIndex = 4

Place A[2][2] = 9 in result[4][0]

result[4] = [9, 0, 0]

✅ Final result:

[

[1, 0, 0], // diag 0: 1

[2, 4, 0], // diag 1: 2, 4

[3, 5, 7], // diag 2: 3, 5, 7

[6, 8, 0], // diag 3: 6, 8

[9, 0, 0] // diag 4: 9

]

🔍 Summary

Uses row + col as the diagonal index

Adds each element to the first available 0 in that row

✅ It works correctly for square matrices.

**********************************************************************************

Row to Column Zero ( Set Matrix Zeroes )

To solve this problem — make entire rows and columns zero if any element is zero — we need to be careful not to prematurely modify the matrix during the traversal, or we'll mistakenly zero out too many elements.

✅ Strategy (Two-Pass Approach):

First Pass:

Traverse the matrix and record the rows and columns that contain a 0.

Use two hash sets (or bool arrays): one for rows, one for columns.

Second Pass:

Traverse the matrix again, and set A[i][j] = 0 if either i is in the zeroed row set, or j is in the zeroed column set.

🧠 Time and Space Complexity:

Time: O(M×N)      Space: O(M+N)

**********************************************************************************

Main Diagonal Sum

To compute the sum of diagonals in a square matrix (N x N), there are two main diagonals:

🔹 1. Primary Diagonal

Top-left to bottom-right

Elements: A[0][0], A[1][1], ..., A[N−1][N−1]

🔹 2. Secondary Diagonal

Top-right to bottom-left

Elements: A[0][N−1], A[1][N−2], ..., A[N−1][0]

✅ If you want the sum of both diagonals:

📌 For distinct elements (no overlap):

Total = Sum of Primary + Sum of Secondary

📌 If N is odd, the center element is part of both diagonals — avoid double counting:

Total = Primary Sum + Secondary Sum − A[N/2]

Optimised Code:

| 1.       Primary Diagonal |  | 2.       Secondary Diagonal |
| --- | --- | --- |
|  |  |  |

Sum of both primary and secondary diagonals

**********************************************************************************

Minor Diagonal Sum

✅ What Is the Minor Diagonal?

In a square matrix, there are two main diagonals:

Main (or primary) diagonal: Top-left to bottom-right
→ Elements: a00, a11, a22, …

Minor (or secondary/anti) diagonal: Top-right to bottom-left
→ Elements: a0n, a1(n−1), a2(n−2), …, an0

🧮 How to Compute the Minor Diagonal Sum

For an n * n matrix A, the minor diagonal elements are:

A[i][n−1−i] for i = 0 to n−1

To compute the minor diagonal sum, add up those elements.

Example Input

Input 1:

A = [[1, -2, -3],

[-4, 5, -6],

[-7, -8, 9]]

Input 2:

A = [[3, 2],

[2, 3]]

Example Output

Output 1:  -5     Explanation 1:  A[1][3] + A[2][2] + A[3][1] = (-3) + 5 + (-7) = -5

Output 2:  4     Explanation 2:  A[1][2] + A[2][1] = 2 + 2 = 4

**********************************************************************************

Matrix Scalar Product

The matrix scalar product means multiplying every element of a matrix by a single scalar (a number).

**********************************************************************************

Search a 2D Matrix

--------------------------------------------------------------------------------------------------------------

Minimum Path Sum

✅ Approach: Dynamic Programming

We'll create a 2D result table where result [i][j] will represent the minimum path sum to reach cell (row, column).

📋 Transition:

For each cell (row, column):

If you're at the first row (row == 0), you can only come from the left → result [row][col] = result [row][ col - 1] + grid[row][col]

If you're at the first column (col== 0), you can only come from the top → result [row][col] = result [row -1][col] + grid[row][column]

Else, take the minimum of coming from the left or top:
result[row][col] = min(result[row  - 1][col], result [row][col - 1]) + grid[row][col]

**********************************************************************************

Count Increasing Triplets

Efficient approach (O(n²))

For each element j, count how many elements i < j is smaller than arr[j]

Count how many elements k > j is greater than arr[j]

Multiply those two counts and add to answer.

Explanation:

For each j, we find how many smaller elements are before it (leftCount).

How many greater elements are after it (rightCount).

Multiplying these gives the number of triplets with j as the middle element.

**********************************************************************************

String

String is an array or a sequence of characters

Character

Any symbol that is understandable by the machine

✅ ASCII

ASCII stands for American Standard Code for Information Interchange

It’s a character encoding standard used in computers and programming to represent text using numbers.

🔢 How Does It Work?

Each character (letter, digit, symbol) is assigned a number between 0 and 127.

These numbers are stored as binary in the computer.

Ex:

| Character | ASCII Code | Binary |
| --- | --- | --- |
| 'A' | 65 | 1000001 |
| Z' | 90 | 1011010 |
| 'a' | 97 | 1100001 |
| z' | 122 | 1111010 |
| '0' | 48 | 110000 |
| 9' | 57 | 111001 |
| '!' | 33 | 100001 |
| ' ' | 32 | 100000 |

🧠 Quick Facts:

ASCII has 128 characters (0–127).

It includes:

English letters (A–Z, a–z)

Digits (0–9)

Symbols (!, @, #, etc.)

Control characters (like newline \n, tab \t, etc.)

Eg:

Switch Case (Toggle Case)

Approach:

Iterate over the string and check if it is lowercase or uppercase

If uppercase,

add 32 to convert to lowercase

‘a’ + (A[i] – ‘A’)

If lowercase,

subtract 32 to convert to uppercase

‘A’ + (A[i] – ‘a’)

--------------------------------------------------------------------------------------------------------------

Substring

Contiguous part of a string

A single character is also a substring

Whole string is also a substring

Empty string (“ ”) is not a substring

String of length n having n(n+1) / 2 substrings

Longest Palindromic Substring

In C#:

In Python:

String operations

--------------------------------------------------------------------------------------------------------------

Longest Common Prefix

Method-1: Vertical Scanning

🧪 Input:

strs = ["flower", "flow", "flight"]

strs[0] = "flower"

We will loop through each character of "flower" using index i.

🔂 Step-by-Step Dry Run:

Iteration i = 0

c = 'f' (first char of "flower")

Compare:

strs[1][0] = 'f' ✅

strs[2][0] = 'f' ✅

All match → continue.

Iteration i = 1

c = 'l'

Compare:

strs[1][1] = 'l' ✅

strs[2][1] = 'l' ✅

All match → continue.

Iteration i = 2

c = 'o'

Compare:

strs[1][2] = 'o' ✅

strs[2][2] = 'i' ❌ mismatch!

Mismatch found → return strs[0].Substring(0, 2) → "fl"

✅ Final Output:

"fl"

🔧 Explanation:

Start by comparing characters column by column.

Stop when:

A mismatch is found, or

One of the strings ends.

⏱ Time & Space Complexity:

Time: O(S) where S is the total number of characters in all strings.

Space: O(1) (no extra space used beyond input and output).

Method-2: Horizontal Scanning

In C#:

In Python:

✅ Approach Summary

Start with the first string as the prefix.

For each remaining string in the list:

While the string doesn't start with the current prefix, shorten the prefix from the end.

If prefix becomes empty, return "".

🔄 Dry Run with Example

Input:  A = ["interstellar", "interstate", "internet"]

Step-by-step:

Initial:  prefix = "interstellar"

Loop 1 — Compare with "interstate"

Does "interstate".StartsWith("interstellar")? → ❌

Shrink prefix:

"interstellar" → "interstella" ❌

"interstella” → "interstell" ❌

"interstell"   → "interstel" ❌

"interstel"     → "interste" ❌

"interste"      → "interst" ❌

"interst"        → "inters" ✅

prefix = "inters"

Loop 2 — Compare with "internet"

"internet".StartsWith("inters")? → ❌

Shrink prefix:

"inters" → "inter" ✅

prefix = "inter"

✅ Final Output:

"inter"

⏱ Time Complexity:

Worst-case: O(S), where S = total number of characters across all strings.

Because in the worst case, every character of every string may be compared.

----------------------------------------------------------------------------------------------

Longest Prefix Suffix

🔍 Key Idea:

In KMP (Knuth-Morris-Pratt), we compute a prefix function (lps array) that helps us find the longest proper prefix which is also a suffix for every prefix of the string.

We'll adapt this by computing the LPS (Longest Prefix Suffix) array and taking the last value — with the condition that it must not be equal to the entire string length.

✅ Steps:

Initialize an array lps of size n (length of the string), filled with 0.

Use two pointers:

len — length of the previous longest prefix suffix

i — index from 1 to n-1

For each character:

If s[i] == s[len], increase len and set lps[i] = len

Else if not matching and len > 0, reduce len = lps[len - 1]

Else set lps[i] = 0 and move forward

The answer is lps[n-1], unless it's equal to the length of the string — but as per problem statement, we should allow overlap as long as it's not the entire string.

📝 Explanation:

The LPS array is computed similarly to the KMP algorithm.

At each step, if characters match, increment length and assign it to lps[i].

If they don’t match and length > 0, we backtrack using the lps[length - 1].

If length == 0, we just move forward with lps[i] = 0.

-------------------------------------------------------------------------------------------

Edit Distance

Given two strings s1 and s2. Return the minimum number of operations required to convert s1 to s2.
The possible operations are permitted:

Insert a character at any position of the string.

Remove any character from the string.

Replace any character from the string with any other character.

Examples:

Input: s1 = "geek", s2 = "gesek"

Output: 1

Explanation: One operation is required, inserting 's' between two 'e' in s1.

Input: s1 = "gfg", s2 = "gfg"

Output: 0

Explanation: Both strings are same.

🔢 Example

Let’s compute:

EditDistance("horse", "ros")

So:

s1 = "horse" (length = 5)

s2 = "ros" (length = 3)

We'll create a table dp[6,4] (5+1 rows, 3+1 columns).

🧮 Step-by-step DP Table Construction

Initialize base cases:

| i\j | 0 | 1 (r) | 2 (o) | 3 (s) |
| --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 2 | 3 |
| 1 | 1 |  |  |  |
| 2 | 2 |  |  |  |
| 3 | 3 |  |  |  |
| 4 | 4 |  |  |  |
| 5 | 5 |  |  |  |

🔄 Fill the table using recurrence

We process each dp[i, j]:

i = 1 (h)

j = 1 (r) → h ≠ r → dp[1,1] = 1 + min(1,1,0) = 1

j = 2 (o) → h ≠ o → dp[1,2] = 1 + min(2,1,1) = 2

j = 3 (s) → h ≠ s → dp[1,3] = 1 + min(3,2,2) = 3

i = 2 (o)

j = 1 (r) → o ≠ r → dp[2,1] = 1 + min(1,2,1) = 2

j = 2 (o) → o = o → dp[2,2] = dp[1,1] = 1

j = 3 (s) → o ≠ s → dp[2,3] = 1 + min(3,1,2) = 2

i = 3 (r)

j = 1 (r) → r = r → dp[3,1] = dp[2,0] = 2

j = 2 (o) → r ≠ o → dp[3,2] = 1 + min(1,2,2) = 2

j = 3 (s) → r ≠ s → dp[3,3] = 1 + min(2,2,1) = 2

i = 4 (s)

j = 1 (r) → s ≠ r → dp[4,1] = 1 + min(2,4,3) = 3

j = 2 (o) → s ≠ o → dp[4,2] = 1 + min(2,3,2) = 3

j = 3 (s) → s = s → dp[4,3] = dp[3,2] = 2

i = 5 (e)

j = 1 (r) → e ≠ r → dp[5,1] = 1 + min(3,5,4) = 4

j = 2 (o) → e ≠ o → dp[5,2] = 1 + min(3,4,3) = 4

j = 3 (s) → e ≠ s → dp[5,3] = 1 + min(2,4,3) = 3

✅ Final DP Table:

| i\j | 0 | 1 (r) | 2 (o) | 3 (s) |
| --- | --- | --- | --- | --- |
| 0 | 0 | 1 | 2 | 3 |
| 1 (h) | 1 | 1 | 2 | 3 |
| 2 (o) | 2 | 2 | 1 | 2 |
| 3 (r) | 3 | 2 | 2 | 2 |
| 4 (s) | 4 | 3 | 3 | 2 |
| 5 (e) | 5 | 4 | 4 | 3 |

🎯 Final Answer

EditDistance("horse", "ros") = dp[5,3] = 3

📝 Explanation of Operations

Transform "horse" → "ros":

Replace 'h' with 'r' → "rorse"

Delete 'e' → "rors"

Delete 'r' (the second one) → "ros"

Total = 3 operations ✔️

---------------------------------------------------------------------------------------------

Amazing Subarrays

---------------------------------------------------------------------------------------------

Isalnum()

Count Occurrences

----------------------------------------------------------------------------------------------

Multiply Strings

----------------------------------------------------------------------------------------------

Remove Spaces

----------------------------------------------------------------------------------------------

Longest Substring Without Repeating Characters

✅ Efficient Approach: Sliding Window + HashSet/Dictionary

🧠 Idea:

Use a sliding window with two pointers (left and right) and a HashSet (or Dictionary) to track characters in the current window. When a repeat is found, move left to shrink the window.

✅ Example

Input: s = "abcabcbb"

Output: 3

Explanation: The answer is "abc", with length 3.

⏱️ Time and Space Complexity

Time Complexity: O(n)
Each character is visited at most twice (once by right, once by left).

Space Complexity: O(min(n, m))
Where n is the length of the string and m is the size of the character set (e.g., 26 for lowercase letters, 128 for ASCII).

🔍 Input: "abcabcbb"

| Step | left | right | s[right] | set | Action | maxLength |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 'a' | {} | Add 'a', move right | 1 |
| 2 | 0 | 1 | 'b' | {a} | Add 'b', move right | 2 |
| 3 | 0 | 2 | 'c' | {a, b} | Add 'c', move right | 3 |
| 4 | 0 | 3 | 'a' | {a, b, c} | 'a' is duplicate → remove s[0] = a | 3 |
| 5 | 1 | 3 | 'a' | {b, c} | Add 'a', move right | 3 |
| 6 | 1 | 4 | 'b' | {b, c, a} | 'b' is duplicate → remove s[1] = b | 3 |
| 7 | 2 | 4 | 'b' | {c, a} | Add 'b', move right | 3 |
| 8 | 2 | 5 | 'c' | {c, a, b} | 'c' is duplicate → remove s[2] = c | 3 |
| 9 | 3 | 5 | 'c' | {a, b} | Add 'c', move right | 3 |
| 10 | 3 | 6 | 'b' | {a, b, c} | 'b' is duplicate → remove s[3] = a | 3 |
| 11 | 4 | 6 | 'b' | {b, c} | Remove s[4] = b → Add b, move right | 3 |
| 12 | 5 | 6 | 'b' | {c} | Add b, move right | 3 |
| 13 | 5 | 7 | 'b' | {c, b} | 'b' is duplicate → remove s[5] = c | 3 |
| 14 | 6 | 7 | 'b' | {b} | Remove s[6] = b | 3 |
| 15 | 7 | 7 | 'b' | {} | Add b, move right | 3 |
| 16 | 7 | 8 | - | {b} | right == s.Length → END | 3 |

Substring Search - I

Substring Search - II

---------------------------------------------------------------------------------------------

Insert Minimum To Make Palindrome

✅ Example:

s = "baaba"
Insert 'a' at the beginning to make "abaaba" → palindrome ✅
Result: 1

s = "bab"
Already a palindrome → no need to insert anything
Result: 0

💡 Key Insight:

We want the longest possible palindromic prefix of the string.
Then, we just need to insert the reverse of the remaining suffix at the front.

🧠 Efficient Approach (Using KMP / LPS Array):

We'll use the KMP (Knuth-Morris-Pratt) prefix function idea to compute the longest palindromic prefix efficiently.

Steps:

Concatenate s + '#' + reverse(s)

Compute LPS (longest prefix-suffix) array for this string

The last value in the LPS array gives the length of the longest palindromic prefix

Result = len(s) - length_of_longest_palindromic_prefix

🕒 Time Complexity:

Building the LPS array: O(n)

Total: O(n) time and O(n) space

🔢 Input:

s = "baaba"

🔁 Step 1: Reverse the string

rev_s = "abaab"

🔗 Step 2: Combine s + "#" + rev_s

combined = "baaba#abaab"

🔁 Step 3: Compute LPS (Longest Prefix Suffix) of "baaba#abaab"

We compute the LPS array (like in KMP):

We initialize:

lps = [0] * 11 # length of "baaba#abaab" = 11

length = 0

Iterating from i = 1 to 10:

| i | char | match | lps[i] | reason |
| --- | --- | --- | --- | --- |
| 1 | a | s[1] != s[0] → a != b | 0 | no match |
| 2 | a | s[2] != s[0] → a != b | 0 | no match |
| 3 | b | s[3] == s[0] → b == b | 1 | match, length = 1 |
| 4 | a | s[4] == s[1] → a == a | 2 | match, length = 2 |
| 5 | # | s[5] != s[2] → # != a | 0 | reset length to 0 |
| 6 | a | s[6] == s[0] → a != b | 0 | no match |
| 7 | b | s[7] == s[0] → b == b | 1 | match |
| 8 | a | s[8] == s[1] → a == a | 2 | match |
| 9 | a | s[9] == s[2] → a == a | 3 | match |
| 10 | b | s[10] == s[3] → b == b | 4 | match |

Final LPS array:

lps = [0, 0, 0, 1, 2, 0, 0, 1, 2, 3, 4]

🔚 Step 4: Use the last value of LPS array

lps[-1] = 4

This means the longest palindromic prefix of s is length 4 → "baab"

So, we need to insert the rest of the string — "a" — at the beginning.

✅ Final Answer:

len(s) - lps[-1] = 5 - 4 = 1

---------------------------------------------------------------------------------------------

Count And Say

🔄 How it works (Core idea):

Each term is constructed by reading the previous term, counting the number of repeated digits in a row.

For example:

"1211" → "one 1", "one 2", "two 1s" → becomes "111221"

🔢 Test Case:

n = 4

We expect the output: "1211"

🔢 Starting:

n = 4

We want to build the sequence from the 1st term up to the 4th.

✅ Step 1: Initialization

prev = "1"

We start with the 1st term, which is "1".

We now repeat the loop n - 1 = 3 times to build up to the 4th term.

🔁 Step 2: First Iteration (Build 2nd term)

Current prev = "1"

Initialize: result = "", i = 0

Process:

prev[i] = '1'

Only one '1' → count = 1

Append "1" + "1" = "11" to result

result = "11"

Set prev = "11" for the next round.

🔁 Step 3: Second Iteration (Build 3rd term)

Current prev = "11"

Initialize: result = "", i = 0

Process:

prev[0] = '1', and prev[1] = '1' → count = 2

Append "2" + "1" = "21" to result

result = "21"

Set prev = "21" for the next round.

🔁 Step 4: Third Iteration (Build 4th term)

Current prev = "21"

Initialize: result = "", i = 0

Process:

prev[0] = '2' → count = 1 → Append "1" + "2" = "12"

Move to i = 1

prev[1] = '1' → count = 1 → Append "1" + "1" = "11"

result = "1211"

Set prev = "1211" for the final result.

🏁 Final Return:

return "1211"

🎉 Final Answer:

The 4th term in the Count and Say sequence is: "1211"

📜 Full Sequence So Far:

| Term (n) | Value | Explanation |
| --- | --- | --- |
| 1 | "1" | Start |
| 2 | "11" | One 1 |
| 3 | "21" | Two 1s |
| 4 | "1211" | One 2, One 1 |

----------------------------------------------------------------------------------------------

Power of 2

To determine if a given number is a power of 2, we check whether it can be written in the form:

2k for some integer k ≥ 0

-------------------------------------------------------------------------------------------------------------

Atoi

**********************************************************************************

Shortest Unique Prefix

📘 Code Explanation

👣 Step-by-step:

🧱 Step 1: Build a Trie

Insert each word into the trie.

At each character, increase the node.count which tracks how many words pass through that node.

🔍 Step 2: Find the Unique Prefix

For each word, traverse the Trie and stop as soon as you find a node where .count == 1 → means no other word shares this path so far.

The collected prefix so far is the shortest unique prefix.

🧪 Dry Run with Input:

["program", "code", "process", "coding", "type", "print"]

🏗️ Building Trie:

Insert "program":

Adds: p → r → o → g → r → a → m

All counts set to 1

Insert "code":

Adds: c → o → d → e

All counts = 1

Insert "process":

Reuses: p → r → o (increases their counts to 2)

Adds: c → e → s → s with count = 1

Insert "coding":

Reuses: c → o → d (now counts = 2)

Adds: i → n → g with count = 1

Insert "type":

Adds: t → y → p → e

Insert "print":

Reuses: p → r (count = 3)

Adds: i → n → t

🧾 Finding Unique Prefixes:

Word: "program"

Traverse: p(3) → r(3) → o(2) → g(1)

Stop at 'g': prefix = "prog"

Word: "code"

c(2) → o(2) → d(2) → e(1)

Stop at 'e': prefix = "code"

Word: "process"

p(3) → r(3) → o(2) → c(1)

Stop at 'c': prefix = "proc"

Word: "coding"

c(2) → o(2) → d(2) → i(1)

Stop at 'i': prefix = "codi"

Word: "type"

t(1) → immediately unique

Prefix = "t"

Word: "print"

p(3) → r(3) → i(1)

Stop at 'i': prefix = "pri"

✅ Final Output:

["prog", "code", "proc", "codi", "t", "pri"]

⏱️ Time & Space Complexity

Time: O(N × L)

Space: O(N × L)

N = number of words

L = average length of words

Efficient for up to tens of thousands of words.

Compare Version Numbers

Length of Last Word

----------------------------------------------------------------------------------------------

Roman To Integer

✅ Roman Numeral to Integer: Key Rules

Read left to right.

If a symbol is followed by a symbol of greater value, subtract its value (e.g., IV = 5 - 1 = 4).

Otherwise, add its value (e.g., VI = 5 + 1 = 6).

----------------------------------------------------------------------------------------------

Integer to Roman

🧠 Algorithm:

Initialize a result string.

Go through the list of Roman numerals (from highest to lowest).

While the number is greater than or equal to the Roman numeral's value:

Append the symbol to the result.

Subtract its value from the number.

----------------------------------------------------------------------------------------------

String Rotated by 2 Places

Strings Rotations of Each Other

Isomorphic Strings

Non-Repeating Character

Longest Substring with K Uniques

✅ Approach: Sliding Window + HashMap

We use:

A sliding window (start, end) to explore substrings

A dictionary freq to count characters in the current window

Steps:

Expand the window by moving end and include the current character.

Add/update its frequency in the dictionary.

If number of unique characters in the window (freq.Count) exceeds k, shrink the window from the left (start++) until we have at most k distinct characters.

If freq.Count == k, update maxLength.

This approach ensures we scan each character once, so the time complexity is O(n).

🧪 Dry Run Example

Input:

s = "aabacbebebe", k = 3

Initial State:

start = 0

maxLength = -1

freq = {}

Step-by-Step:

| end | char | freq | freq.Count | Action | maxLength |
| --- | --- | --- | --- | --- | --- |
| 0 | a | {a:1} | 1 | < k → continue | -1 |
| 1 | a | {a:2} | 1 | < k → continue | -1 |
| 2 | b | {a:2, b:1} | 2 | < k → continue | -1 |
| 3 | a | {a:3, b:1} | 2 | < k → continue | -1 |
| 4 | c | {a:3, b:1, c:1} | 3 | == k → Update maxLength = 5 (end=4, start=0) | 5 |
| 5 | b | {a:3, b:2, c:1} | 3 | == k → Update maxLength = 6 (end=5, start=0) | 6 |
| 6 | e | {a:3, b:2, c:1, e:1} | 4 | > k → start++, remove 'a' → {a: 2, ...} → continue shrinking |  |
|  |  | {a:1, b:2, c:1, e:1} | 4 | start++ |  |
|  |  | {a:0, b:2, c:1, e:1} | Remove a | start = 3, freq = {b:2, c:1, e:1} → freq.Count = 3 |  |
|  |  |  | 3 | == k → Update maxLength = 6 (end=6, start=3) | 6 |
| 7 | b | {b:3, c:1, e:1} | 3 | == k → Update maxLength = 7 (end=7, start=3) | 7 ✅ |
| 8 | e | {b:3, c:1, e:2} | 3 | == k → Update maxLength = 8 (end=8, start=3) | 8 |
| 9 | b | {b:4, c:1, e:2} | 3 | == k → Update maxLength = 9 (end=9, start=3) | 9 |
| 10 | e | {b:4, c:1, e:3} | 3 | == k → Update maxLength = 10 (end=10, start=3) | 10 |

✅ Final maxLength = 7
(because the longest substring with exactly 3 distinct characters was "cbebebe")

Wait — hold on!

Actually:

From step 4: start = 0, end = 4 → "aabac" (valid)

Best one is: "cbebebe", from index 4 to 10 → length 7

So, our earlier updates were not checking if freq.Count == k after shrinking correctly.

Let's adjust the trace:

At step 6 when e is added:

freq.Count = 4 → start moves from 0 to 3:

a:3 → a:2 → a:1 → a:0 → remove a

new start = 3

freq = {b:2, c:1, e:1} → count = 3 → ✅

length = end - start + 1 = 6 - 3 + 1 = 4

Continue...

end = 7 → "cbeb" (start = 4)

end = 10 → "cbebebe" → length = 7

✅ So final maxLength = 7

✅ Final Answer:

Output: 7

🔁 Summary:

| Step | Explanation |
| --- | --- |
| Use sliding window | Adjust start and end pointers dynamically |
| Track character frequency | To know how many unique characters exist in window |
| Shrink when needed | Only allow at most k distinct characters |
| Update max only at == k | Ensures exact k distinct characters |

Remove Duplicates

----------------------------------------------------------------------------------------------

Most Frequent Character

To solve the Most Frequent Character problem in C#, we need to:

Count the frequency of each character.

Track the character with the highest frequency.

If there's a tie, choose the lexicographically smaller character.

🔍 How It Works:

int[] freq = new int[26] → index 0 = 'a', 1 = 'b', ..., 25 = 'z'

We iterate the string and update frequency counts.

Then scan freq[] to find the character with the max frequency. In case of a tie, the smaller character is picked.

Valid Substring

Anagrams

In Python:

In c#:

----------------------------------------------------------------------------------------------

Palindrome Substrings

A palindrome is a string that reads the same forward and backward. A substring is a contiguous sequence of characters within the string.

Approach

To find all palindromic substrings, a common and efficient method is expand around center:

Every palindrome centres around a middle point (could be a single character or between two characters).

For each index i, check:

Odd length palindromes: expand around i

Even length palindromes: expand around i and i+1

Count palindromes while expanding.

Only count those with length ≥ 2.

This approach is O(n²) time, which is acceptable for most string sizes.

--------------------------------------------------------------------------------------------------------------

Valid Palindrome

Palindrome String

Palindrome Sentence

--------------------------------------------------------------------------------------------------------------

Reverse a String

--------------------------------------------------------------------------------------------------------------

Reverse Words in String

**********************************************************************************

Matrix Transpose

In Place Transpose – Square matrix:

--------------------------------------------------------------------------------------------------------------

Rotate Matrix

| Input |  | Transpose |  | Rotate 900 Clockwise |  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Index | 0 | 1 | 2 |  | Index | 0 | 1 | 2 |  | Index | 0 | 1 | 2 |
| 0 | 1 | 2 | 3 |  | 0 | 1 | 4 | 7 |  | 0 | 7 | 4 | 1 |
| 1 | 4 | 5 | 6 |  | 1 | 2 | 5 | 8 |  | 1 | 8 | 5 | 2 |
| 2 | 7 | 8 | 9 |  | 2 | 3 | 6 | 9 |  | 2 | 9 | 6 | 3 |

Steps:

Transpose the matrix

Reverse each row

Square matrix:

--------------------------------------------------------------------------------------------------------------

Length of longest consecutive ones

✅ Summary of the Approach

1. Count total '1's in the string:

Because you can't flip a 0 unless there are at least r + l + 1 '1's to support the flip (to avoid double-counting).

2. For every '0' in the string:

Count how many '1's are on the left (l) and right (r)

If you can flip this '0', the new length becomes l + r + 1

If not enough total '1's, just consider l + r (can't afford the flip)

Keep track of the maximum length found

3. Special case:

If the entire string is all '1', return the length n.

Maximize Number of 1's

--------------------------------------------------------------------------------------------------------------

N/3 Repeat Number

N/3 Repeat Number approach — also known as the Boyer-Moore Majority Vote algorithm (extended for n/3 case).

🔑 Key Insight:

In any array:

There can be at most 2 elements that occur more than ⌊n / 3⌋ times.

Why? Because if 3 different numbers each appeared more than n/3 times, their counts would exceed n.

So, the strategy is to find at most 2 potential candidates, then verify them.

✅ Algorithm (Two Passes)

🔹 First Pass: Find Potential Candidates

Use two counters and two candidates (first, second), and apply elimination:

🔹 Second Pass: Validate Candidates

Now that you have two candidates, count how many times they appear.

🧠 Why This Works

In the first pass, you eliminate groups of 3 distinct numbers, ensuring the possible majority elements survive.

Second pass confirms if those candidates actually meet the condition.

⏱️ Time & Space Complexity

| Metric | Value |
| --- | --- |
| Time | O(n) |
| Space | O(1) |

✅ No hash maps or sorting — constant space, linear time.

🧪 Example Dry Run

Input:  a = [1, 2, 3, 1, 1]

n = 5 → n / 3 = 1

1 appears 3 times → ✅ valid

Output: 1

--------------------------------------------------------------------------------------------------------------

Colorful Number

A number is called Colorful if the product of all possible consecutive digit subsequences of the number are all unique.

Example:

Input: 3245

| Subsequences | Products |
| --- | --- |
| 1-digit: 3, 2, 4, 5 | 3, 2, 4, 5 |
| 2-digit: 32, 24, 45 | 3×2=6, 2×4=8, 4×5=20 |
| 3-digit: 324, 245 | 3×2×4=24, 2×4×5=40 |
| 4-digit: 3245 | 3×2×4×5=120 |

All products are unique ⇒ ✅ Colorful

❌ Not Colorful Example:

Input: 326

| Subsequences | Products |
| --- | --- |
| 1-digit: 3, 2, 6 | 3, 2, 6 |
| 2-digit: 32, 26 | 3×2=6, 2×6=12 |
| 3-digit: 326 | 3×2×6=36 |

Notice: product 6 appears twice (6 and 3×2), so it’s not colorful.

✅ Goal:

Return 1 if the number is colorful, else return 0.

🧠 Approach

1. Convert number to string to access digits.

2. Use nested loops to generate all consecutive digit subsequences.

3. Calculate the product of digits for each subsequence.

4. Use a HashSet<int> to check for duplicate products.

If duplicate → return 0 (not colorful)

Else → continue

5. If all products are unique → return 1

✅ Time Complexity:

O(n²) where n is the number of digits.

Acceptable since max value of A is 2 * 10^9 → 10 digits max.

--------------------------------------------------------------------------------------------------------------

Add the matrices

--------------------------------------------------------------------------------------------------------------

**********************************************************************************

Rotate and delete

Rearrange Array Alternately

**********************************************************************************

Rearrange an array with O(1) extra space

**********************************************************************************

Given two sorted arrays, merge them into a single sorted array in O(n) time.

**********************************************************************************

Container With Most Water

--------------------------------------------------------------------------------------------------------------

Binary Search

--------------------------------------------------------------------------------------------------------------

Find the fine

--------------------------------------------------------------------------------------------------------------

Comprehensive Revision Notes: Software Engineering Concepts

Brute Force Approach with an Example

Problem Description

A brute force approach often involves an initial naive solution that prioritizes understanding over efficiency. The example discussed involved iterating through each element to find how many numbers in an array are greater than the current element. If no number returns a 1, the solution defaults to returning -1.

Pseudocode for Brute Force

Initialize a count to zero for each element.

Use nested loops to iterate over each element.

Check if the current element is less than the compared element.

If true, increment the count.

After the nested loop, compare if the current element equals the count of greater numbers.

If true, return 1.

Return -1 if no such condition met after iterating through all elements.

Time Complexity

The time complexity for a brute force approach is generally high due to repetitive nested iterations. For the given problem, it is O(n2) where n is the number of elements in the array.

Optimizing the Brute Force Approach

Problem Optimization Strategy

To enhance the brute force solution, identify where excess computational effort is being applied. For instance, repetitive iterations to find greater elements can be optimized by sorting the array.

Sorting for Optimization

Sort the array to quickly determine how many elements are greater than a given current element.

This reduces time complexity by allowing for quicker checks through sorted traversal.

Capitalizing String Segments

Problem Description

A function needs to capitalize part of a string based on a flag that identifies when a specific segment begins. The challenge includes efficiently managing character transformations using language-specific nuances, like using string builders in Java for memory efficiency.

Approach and Pseudocode

Maintain a result string initialized as empty.

Iterate through the input string.

Use a flag to start capitalizing when target character is reached.

Continue appending to the result string by either capitalizing or keeping original form based on the flag.

Range Divisibility Query

Problem Description

A query problem involves determining the number of elements divisible by a specified number within a given range of an array. This task involves handling multiple queries and efficiently iterating based on query requirements.

Brute Force Strategy

Use nested loops to iterate over query-specified ranges.

Count elements divisible by the target number within each query range.

Sliding Window Technique for Efficiency

Problem Description

The sliding window technique can efficiently handle problems requiring average calculations over a fixed-sized subarray. The technique involves maintaining a cumulative sum over the initial window and adjusting it as the window slides over the array.

Implementation Strategy

Calculate the initial window sum.

Slide the window by adding the next element and removing the first element of the previous window.

Check if the new average meets constraints and determines validity based on this.

| Prefix Sum | Technique for calculating the sum of elements in a range efficiently using a prefix array |
| --- | --- |
| Range Query | A query to find or count elements satisfying a condition within a specified range |
| Binary Array | An array containing only 0s and 1s representing specific conditions or characteristics |
| Sliding Window | An algorithmic technique for iterating over a subarray of fixed length across a larger array |
| Brute Force Method | A straightforward method that checks every possible solution |
| Time Complexity O(n log n) | Performance characteristic due to sorting-based algorithms in problems like noble integer finding |
| Space Complexity O(1) | Indicates an algorithm uses a constant amount of memory, irrespective of input size |
| Noble Integer | An integer in an array such that the count of greater elements equals the integer value itself |
| ASCII Manipulation | Transforming characters using ASCII values, e.g., for capitalizing letters |
| Flow Division | Division operation that discards the decimal part, keeping only the integer |
| Edge Case Analysis | Identifying unique or rare input scenarios that might cause a method to fail |
| Contest Reattempts | Opportunities to retry a contest with possibly different questions to improve scores |

-------------------------------------------------------------------------------------------------------------

Maximum Subarray Sum - Kadane’s Algorithm Variant (for range sums)

While Kadane’s doesn't use prefix sum directly, prefix sums can help find max/min subarray sums with constraints.

🔍 Kadane's Algorithm:

Kadane's Algorithm is an efficient method to find the maximum sum of a contiguous subarray within a one-dimensional array of numbers (which can include both positive and negative numbers).

🧠 How It Works

The key idea is:

At each element, you decide:

Either start a new subarray at the current element (arr[i]), or

Extend the previous subarray by adding the current element (maxCurrent + arr[i]).

You then keep track of the maximum value found so far (maxGlobal).

🧾 Summary

Approach Name: Kadane's Algorithm

Problem Solved: Maximum Sum Subarray (Contiguous)

Time Complexity: O(n)

Space Complexity: O(1)

Approach-2:

Case1: All elements in an array are positive elements  Sum of all elements in an array

Case2: All elements in an array are negative elements  Maximum element of an array

Case3: Some of the array elements are positive and negative

If sum value is negative reset to 0

--------------------------------------------------------------------------------------------------------------

Continuous Sum Query (Beggars Outside Temple)

✅ Efficient Approach: Difference Array + Prefix Sum

Instead of updating every beggar in the range [L, R], we:

Add val at index L - 1

Subtract val at index R (if in bounds)

Then compute prefix sums to get the final result.

| Index | Value |  | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 3 |  | 0 | 3 | 3 | 3 | 3 | 3 | 3 |
| 4 | 2 |  | 0 | 3 | 3 | 3 | 5 | 5 | 5 |
| 2 | 1 |  | 0 | 3 | 4 | 4 | 6 | 6 | 6 |
| 1 | -1 |  | 0 | 2 | 3 | 3 | 5 | 5 | 5 |

| Index | Value |  | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 3 |  | 0 | 3 | 0 | 0 | 0 | 0 | 0 |
| 4 | 2 |  | 0 | 3 | 0 | 0 | 2 | 0 | 0 |
| 2 | 1 |  | 0 | 3 | 1 | 0 | 2 | 0 | 0 |
| 1 | -1 |  | 0 | 2 | 1 | 0 | 2 | 0 | 0 |
| Prefix Sum | 0 | 2 | 3 | 3 | 5 | 5 | 5 |  |  |

| Starting Index | Ending Index | Value |  | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 4 | 4 |  | 0 | 0 | 4 | 4 | 4 | 0 |
| 1 | 3 | 1 |  | 0 | 1 | 5 | 5 | 4 | 0 |
| 0 | 2 | 3 |  | 3 | 4 | 8 | 5 | 4 | 0 |
| 3 | 5 | 4 |  | 3 | 4 | 8 | 9 | 6 | 4 |
| Prefix Sum |  | 3 | 7 | 15 | 24 | 30 | 34 |  |  |

--------------------------------------------------------------------------------------------------------------

Merge Sorted Overlapping Intervals - 2

🧠 Key Points:

Input is already sorted by start times.

Merge if next.start <= current.end.

Output is a new list of merged intervals.

| Interval 1 | Interval 2 | IsOverlapping? | Merged Result |
| --- | --- | --- | --- |
| (2, 6) | (3, 7) | Yes | (2, 7) |
| (2, 4) | (5, 7) | No | (2, 4), (5, 7) |
| (2, 8) | (4, 6) | Yes | (2, 8) |
| (3, 9) | (1, 6) | Yes | (1, 9) |
| (3, 8) | (5, 12) | Yes | (3, 12) |

--------------------------------------------------------------------------------------------------------------

Merge Intervals

--------------------------------------------------------------------------------------------------------------

Insert Interval

--------------------------------------------------------------------------------------------------------------

Flip

--------------------------------------------------------------------------------------------------------------

Merge Intervals - 2

🔧 Steps to Solve:

Initialize an empty result list.

Iterate through A:

Add intervals before B (non-overlapping).

Merge overlapping intervals with B.

Add intervals after B.

Insert merged B in the correct position.

--------------------------------------------------------------------------------------------------------------

Allocate Minimum Pages

|  | 0 | 1 | 2 | 3 | 4 |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | 25 | 46 | 28 | 49 | 24 |  | Students = 4 |

| Student1 | Student2 | Student3 | Student4 | Max of Students |
| --- | --- | --- | --- | --- |
| 25 | 46 | 28 | 49 + 24 = 73 | 73 |
| 25 | 46 | 28 + 49 = 77 | 24 | 77 |
| 25 | 46 + 28 = 74 | 49 | 24 | 74 |
| 25 + 46 = 71 | 28 | 49 | 24 | 71 |

Ans: Minimum of Student pages  Min (73, 77, 74, 71) = 71

Case-1: No. of students > No. of Books – return -1    Not possible to allocate

Case-2: No. of students = 1    Sum of all book pages

Split Array Largest Sum / Painters partition

The Painter's Partition Problem

--------------------------------------------------------------------------------------------------------------

Count Smaller elements

--------------------------------------------------------------------------------------------------------------

Minimum days to make M bouquets

--------------------------------------------------------------------------------------------------------------

Strictly Increasing Array

🔍 Problem Recap

You're trying to find the minimum number of operations to make an array strictly increasing, where:

One operation = change a number to any other number.

The goal is to make nums[i] < nums[i+1] for all i.

Changing a number (even to a negative) counts as 1 operation.

You want minimum operations.

Your approach is:

Find the longest strictly increasing subsequence (LIS).

Change all other numbers.

So: min_operations = n - length of LIS.

--------------------------------------------------------------------------------------------------------------

Sum of Subarray Minimums

✅ Optimal Approach: Monotonic Stack (O(n) Time)

🔍 How to Get Count Efficiently?

For each arr[i], find:

left[i] = how many elements to the left of i are greater than arr[i]

right[i] = how many elements to the right of i are greater or equal

Then arr[i] is the minimum in left[i] * right[i] subarrays.

📘 Input:

arr = [3, 1, 2, 4]

We want to compute the sum of minimums of all possible contiguous subarrays.

🧮 Step 1: Initialize Arrays

We'll calculate:

left[i] → number of elements to the left of i (including i) where arr[i] is the minimum.

right[i] → number of elements to the right of i (including i) where arr[i] is the minimum.

We'll use monotonic stacks.

🔁 First Loop: Compute left[]

We want left[i] = distance to previous smaller element (PSE)

Processing arr = [3, 1, 2, 4]

| i | arr[i] | Stack | left[i] | Explanation |
| --- | --- | --- | --- | --- |
| 0 | 3 | [] | 1 | No prev smaller → 0+1 |
| 1 | 1 | [0] | 2 | Pop 0 (3 > 1) → No prev smaller → 1+1 |
| 2 | 2 | [1] | 1 | 1 (1 < 2) → i - 1 = 1 |
| 3 | 4 | [1, 2] | 1 | 2 (2 < 4) → i - 2 = 1 |

✅ Final left = [1, 2, 1, 1]

🔁 Second Loop: Compute right[]

We want right[i] = distance to next smaller or equal element (NSE)

| i | arr[i] | Stack | right[i] | Explanation |
| --- | --- | --- | --- | --- |
| 3 | 4 | [] | 1 | No next → 1 |
| 2 | 2 | [3] | 1 | 4 > 2 → NSE at 3 → 3 - 2 = 1 |
| 1 | 1 | [2] | 3 | Pop 2 (2 >= 1), Pop 3 (4 >= 1) → No NSE → 4 - 1 = 3 |
| 0 | 3 | [1] | 1 | 1 (1 < 3) → 1 - 0 = 1 |

✅ Final right = [1, 3, 1, 1]

✅ Step 3: Calculate Contribution of Each Element

Use formula:

sum += arr[i] * left[i] * right[i]

| i | arr[i] | left[i] | right[i] | Contribution |
| --- | --- | --- | --- | --- |
| 0 | 3 | 1 | 1 | 3 × 1 × 1 = 3 |
| 1 | 1 | 2 | 3 | 1 × 2 × 3 = 6 |
| 2 | 2 | 1 | 1 | 2 × 1 × 1 = 2 |
| 3 | 4 | 1 | 1 | 4 × 1 × 1 = 4 |

🧮 Final Result:

3 + 6 + 2 + 4 = 15

⚠️ Wait — Why Does the Book Say 17?

That’s because the original example is wrong here. Let’s double-check all subarrays:

[3]       → 3

[3,1]     → 1

[3,1,2]   → 1

[3,1,2,4] → 1

[1]       → 1

[1,2]     → 1

[1,2,4]   → 1

[2]       → 2

[2,4]     → 2

[4]       → 4

→ sum = 3 + 1 + 1 + 1 + 1 + 1 + 1 + 2 + 2 + 4 = **17**

✅ Explanation:

For arr[i]:

left[i]: Number of subarrays ending at i where arr[i] is minimum.

right[i]: Number of subarrays starting at i where arr[i] is minimum.

Total subarrays where arr[i] is minimum: left[i] * right[i].

⏱️ Time & Space Complexity

Time: O(n)

Space: O(n) for left, right, and stack.

--------------------------------------------------------------------------------------------------------------

Median of 2 Sorted Arrays of Different Sizes

--------------------------------------------------------------------------------------------------------------

Check if a String is Subsequence of Other

--------------------------------------------------------------------------------------------------------------

Search in a row wise and column wise sorted matrix

Optimized Approach:

--------------------------------------------------------------------------------------------------------------

Sum of all Submatrices

Sum of all array elements = A[i] * (i + 1) * (n – i)

Similarly, we can write the formula for

Sum of all matrix elements = A[i][j] * (i + 1) * (n – i) * (j + 1) * (m – j)

--------------------------------------------------------------------------------------------------------------

First Missing Integer

--------------------------------------------------------------------------------------------------------------

Row with maximum number of ones

--------------------------------------------------------------------------------------------------------------

Partition Array for Maximum Sum

🔍 Step-by-Step Explanation

1. Dynamic Programming Setup

dp[i] will store the maximum possible sum for the subarray arr[i..n-1].

dp[n] = 0 → Base case: If there are no elements left, the sum is 0.

2. Outer Loop (Backward)

for (int i = n - 1; i >= 0; i--)

You're filling the dp[] array from the end to the start, because:

To compute dp[i], you need to know the result of future elements (dp[j + 1]).

3. Inner Loop (Partitioning)

for (int j = i; j < Math.Min(i + k, n); j++)

You're trying every valid partition starting at i and ending at most at i + k - 1.

For each valid partition:

Track the maximum value in the current window.

Compute the sum if you replaced all elements in this partition with maxValue.

Add dp[j + 1] (the best possible sum from the next index onward).

4. Choosing the Best Partition

maxAns = Math.Max(maxAns, sum);

For each partition choice, update maxAns if it's better than previous choices.

5. Storing the Result

dp[i] = maxAns;

Store the best result starting at index i.

6. Final Result

return dp[0];

Return the best possible total sum for the entire array (i.e., from index 0 onward).

🧪 Example Dry Run

Input:

arr = [1, 15, 7, 9, 2, 5, 10], k = 3

Let's focus on one partitioning example:

Try partitioning first 3 elements: [1, 15, 7]

Max = 15, len = 3 → Contribution = 3 * 15 = 45

Then process rest from index 3 → dp[3] gives you the best from there

total = 45 + dp[3]

So, dp[0] will store the best sum possible by trying all such choices from index 0.

Final result: 84

✅ Time & Space Complexity

| Metric | Complexity |
| --- | --- |
| Time | O(n * k) — for each of n indices, you try up to k partitions |
| Space | O(n) — for the dp array |

--------------------------------------------------------------------------------------------------------------

Sum of Max of Subarrays

❌ Brute Force Approach

You can:

Generate all subarrays.

Find max in each.

Add them up.

But:

Total subarrays = O(n²)

For each subarray, finding max takes up to O(n) → Time: O(n³)

🚫 Too slow for n up to 10⁴

✅ Optimized Approach: Monotonic Stack + Contribution Counting

The key idea is:

🔸 For each element arr[i], compute:

How many subarrays it is the maximum in.

Then, total sum =

Sum over all i of: arr[i] * (count of subarrays where arr[i] is max)

🧠 How to Count Subarrays Where arr[i] is Maximum?

We want to count subarrays where:

arr[i] is the maximum

arr[i] is the first maximum in its subarray

So, for each arr[i]:

Let:

left[i]: number of elements before i that are strictly less than or equal

right[i]: number of elements after i that are strictly less

These define the range where arr[i] will be the max in a subarray.

✅ Final Contribution:

contribution = arr[i] * (left[i] + 1) * (right[i] + 1)

+1 includes the element itself

All such combinations form valid subarrays where arr[i] is max

🧪 Example

Input: arr = [1, 3, 2]

All subarrays:

[1] → max 1

[3] → max 3

[2] → max 2

[1,3] → max 3

[3,2] → max 3

[1,3,2] → max 3

Sum = 1 + 3 + 2 + 3 + 3 + 3 = 15 ✅

--------------------------------------------------------------------------------------------------------------

Number of 1 Bits

Help From Sam

--------------------------------------------------------------------------------------------------------------

Single Number

--------------------------------------------------------------------------------------------------------------

Single Number III

--------------------------------------------------------------------------------------------------------------

Unset i-th bit

--------------------------------------------------------------------------------------------------------------

Toggle i-th bit

--------------------------------------------------------------------------------------------------------------

Set Bit

--------------------------------------------------------------------------------------------------------------

Find nth Magic Number

--------------------------------------------------------------------------------------------------------------

Unset x bits from right

--------------------------------------------------------------------------------------------------------------

Count Inversions

--------------------------------------------------------------------------------------------------------------

K-th element of two Arrays

--------------------------------------------------------------------------------------------------------------
