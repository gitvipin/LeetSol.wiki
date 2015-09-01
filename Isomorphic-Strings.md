## Problem
https://leetcode.com/problems/isomorphic-strings/

## Solution & Comments 

Solution : 

It is a simple but interesting problem. Finding the solution for this problem is easy but finding the solution for this problem which is among the fastest ( better than 100% of other submissions) is little tricky or at least offers the learning opportunity.  Here are some interesting notes worth sharing from my experience. 

You can solve this problem mainly two ways. 

* FIRST solution is scan the first string, and for every character in it, replace ALL the corresponding characters in second string for it. In the end check if the first string has become the first one and if so, two strings are Isomorphic else not. The advantage of this solution is that it doesn't take extra space. However, run time complexity is O(n*n)

* SECOND solution is to use hash-map to create mappings between the characters in two strings and check if we can find 1-1 mapping for every character pair without any violations. This has runtime complexity of O(2n)  but space complexity of O(2n) as well which is poor. 

For large enough strings, SECOND solution will never make you run faster than FIRST one, so to be fastest, second should be adopted. A poor (slow) implementation of solution for this can be seen in isIsomorphic_slow() https://github.com/gitvipin/LeetSol/blob/master/src/strings/IsomorphicStrings.cpp . It has the runtime ( recorded at Leetcode as following).
![IsoMorphic1](C:\Users\vipins\Desktop\isoMorphic1.jpg)

With following advancements, this slow version can be improved much further.

1. Use std::unordered_map instead of std::map : std::map and std::set internally are implemented using Balanced Binary Search tree. On the other hand, unordered_map are proper hash implementations. So second is always faster. This brought up the performance from 36% to 46%.

![IsoMorphic1](C:\Users\vipins\Desktop\isoMorphic2.jpg)

2. Avoid the multiple scan in Hash by doing separate find() and insert operations in Hash-Map. Remember when the find() returns you an iterator, iterator->second points to the second pair and it should be accessed directly. It gave another 3-4% jump. 


3. On the char string, use index to access the character instead of *s++. In later, you are unnecessarily increment the pointer. While with indexing, only read operation is performed. It gives you another 2-3% jump in run time. 

![IsoMorphic1](C:\Users\vipins\Desktop\isoMorphic3.jpg)

4. However, biggest jump comes from the fact that since Hash-Map has to store characters, its range will not exceed more than 256 distinct values. So you can use a char array of size 256 with char ASCII value being the key to it. It gives you the highest jump and puts you in top 100% in run time performance. 

![IsoMorphic1](C:\Users\vipins\Desktop\isoMorphic4.jpg)