## 🧩 1. What Is a Prefix Product?

A **prefix product array** lets you compute the product of any subarray in **O(1)** time after **O(n)** preprocessing.

### Definition:

Given an array:

`nums = [a₀, a₁, a₂, ..., aₙ₋₁]`

We define a **prefix product array** `pref` such that:

`pref[i] = a₀ * a₁ * ... * aᵢ`

So:

- `pref[0] = nums[0]`
    
- `pref[i] = pref[i-1] * nums[i]` for `i > 0`
    

---

## ⚙️ 2. How to Query Range Product

To get the product of elements in range `[l, r]` (inclusive):

`product(l, r) = pref[r] / pref[l-1]`

However:

- When working under **modular arithmetic**, you can’t divide directly — you must multiply by the **modular inverse** of `pref[l-1]`.
    

---

## 🧮 3. Modular Version (Common in CP)

Let `MOD = 10**9 + 7` (a common large prime).

Then:

`pref[i] = (pref[i-1] * nums[i]) % MOD`

To get the product on `[l, r]`:

`product(l, r) = pref[r] * inv(pref[l-1]) % MOD`

where `inv(x)` is the modular inverse of `x` under `MOD`.

---

## 🧱 4. Template — Prefix Product (with Building and Querying)

MOD = 10**9 + 7

def build_prefix_product(nums):
    n = len(nums)
    pref = [1] * (n + 1)
    for i in range(n):
        pref[i + 1] = (pref[i] * nums[i]) % MOD
    return pref

def modinv(x):
    # Fermat's little theorem (works when MOD is prime)
    return pow(x, MOD - 2, MOD)

def query_product(pref, l, r):
    # returns product of nums[l:r+1] modulo MOD
    numerator = pref[r + 1]
    denominator = pref[l]
    return (numerator * modinv(denominator)) % MOD

# Example usage
nums = [2, 3, 5, 7, 11]
pref = build_prefix_product(nums)

# Queries
print(query_product(pref, 1, 3))  # 3*5*7 = 105
print(query_product(pref, 0, 4))  # 2*3*5*7*11 = 2310


---

## 💡 5. Without Modulo (Regular Integer Version)

If overflow isn’t an issue (e.g., using Python’s big ints):

`def build_prefix_product(nums):     n = len(nums)     pref = [1] * (n + 1)     for i in range(n):         pref[i + 1] = pref[i] * nums[i]     return pref  def query_product(pref, l, r):     return pref[r + 1] // pref[l]  # integer division since pref[l] divides pref[r+1]`

---

## ⚡ 6. Notes & Edge Cases

|Situation|What to Do|
|---|---|
|**Zeros in array**|Prefix division breaks. You need to store indices of zeros and handle ranges containing zero separately.|
|**Modular arithmetic**|Always use modular inverses for division.|
|**Updates allowed?**|Prefix product is static — if you need updates, use a **Fenwick tree or segment tree**.|
|**Floating points**|Avoid — rounding errors make division inaccurate. Stick to integers or modular math.|

---

## 🧠 7. Summary Table

| Operation            | Time                | Space | Notes                            |
| -------------------- | ------------------- | ----- | -------------------------------- |
| Build prefix product | O(n)                | O(n)  | One pass                         |
| Query product [l, r] | O(1)                | –     | Uses modular inverse or division |
| Handle zeros         | O(1) extra tracking | –     | Mark last zero index             |