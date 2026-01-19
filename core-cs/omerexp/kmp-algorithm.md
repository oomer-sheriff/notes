# KMP Algorithm (Knuth-Morris-Pratt)

Efficient string matching algorithm that finds occurrences of a pattern `P` in a text `T` in O(N + M) time.

## 1. Why?
*   **Naive Search**: Checks every position, O(N * M).
*   **KMP**: Avoids re-scanning text characters that we know match. It uses a precomputed table (LPS - Longest Prefix Suffix) to skip characters.

## 2. The LPS Array
`LPS[i]` stores the length of the longest proper prefix of `P[0...i]` that is also a suffix of `P[0...i]`.

*   Pattern: `AAACAAAA`
*   LPS: `[0, 1, 2, 0, 1, 2, 3, 3]`

If a mismatch occurs at index `j` of pattern, we don't start from 0. We jump to `LPS[j-1]`.

## 3. Implementation (Python)

```python
def build_lps(pattern):
    m = len(pattern)
    lps = [0] * m
    length = 0 # length of the previous longest prefix suffix
    i = 1
    
    while i < m:
        if pattern[i] == pattern[length]:
            length += 1
            lps[i] = length
            i += 1
        else:
            if length != 0:
                # Fall back to previous LPS
                length = lps[length - 1]
            else:
                lps[i] = 0
                i += 1
    return lps

def kmp_search(text, pattern):
    n = len(text)
    m = len(pattern)
    if m == 0: return []
    
    lps = build_lps(pattern)
    res = [] # indices of matches
    i = 0 # index for text
    j = 0 # index for pattern
    
    while i < n:
        if pattern[j] == text[i]:
            i += 1
            j += 1
        
        if j == m:
            res.append(i - j)
            j = lps[j - 1] # Prepare for next match
        elif i < n and pattern[j] != text[i]:
            if j != 0:
                j = lps[j - 1]
            else:
                i += 1
    return res

# Usage
# kmp_search("ABABDABACDABABCABAB", "ABABCABAB")
# Returns [10]
```

## 4. Complexity
*   **Time**: O(N) to scan text + O(M) to build LPS -> **O(N + M)**.
*   **Space**: O(M) for LPS array.
