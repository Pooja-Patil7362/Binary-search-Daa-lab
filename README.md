# Binary Search

## Problem
Search for an element in a sorted array.

## Approach
1. Find middle element
2. Compare with key
3. If equal → found
4. If smaller → search right half
5. If larger → search left half

## Time Complexity
- Best Case: O(1)
- Average/Worst Case: O(log n)

## Space Complexity
- O(1)

## Example
Input: 1 2 3 4 5  
Search: 3  
Output: Found at position 3