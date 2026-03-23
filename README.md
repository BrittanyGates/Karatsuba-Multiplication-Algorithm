# Karatsuba Multiplication Algorithm

This project contains two implementations of the Karatsuba multiplication algorithm, an efficient divide-and-conquer approach for multiplying large integers. This algorithm reduces the multiplication of two $n$-digit numbers to at most three multiplications of $n/2$-digit numbers.

## Algorithm Overview

The Karatsuba algorithm works by breaking down large numbers into smaller parts:
Given two numbers $x$ and $y$:
$x = 10^m \cdot a + b$
$y = 10^m \cdot c + d$

Where $m$ is usually half the number of digits. The product $xy$ is then:
$xy = 10^{2m} \cdot ac + 10^m \cdot (ad + bc) + bd$

Karatsuba's trick is to compute $ad + bc$ using only one additional multiplication:
$ad + bc = (a + b)(c + d) - ac - bd$

## Implementations

### Version 1 (`karatsuba_multiplication_v1.py`)
This was the initial implementation using list manipulations to split the numbers into halves. 
- **Limitations:** It does not correctly handle cases where the input numbers have different numbers of digits or are of certain sizes.
- **Approach:** Uses internal helper functions `split_list` and `get_numbers` to handle digit extraction and reconstruction.

### Version 2 (`karatsuba_multiplication_v2.py`)
A refined implementation that addresses the limitations of Version 1.
- **Improvements:** 
    - Handles inputs of different lengths by padding the smaller number with leading zeros (`zfill`).
    - Uses string slicing for more robust splitting of numbers.
    - Simplified logic without the need for complex list-to-integer conversions.
- **Robustness:** Correctly calculates products for mismatched input sizes, such as `karatsuba(7894, 12)`.

## Getting Started

### Prerequisites
- Python 3.x

### Running the Scripts
You can run either version directly using the Python interpreter:

```bash
python3 karatsuba_multiplication_v1.py
python3 karatsuba_multiplication_v2.py
```

## Example Usage (v2)

```python
from karatsuba_multiplication_v2 import karatsuba

result = karatsuba(456, 918)
print(result) # Output: 418608
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Algorithms Illuminated for the algorithmic foundation.
- Gemini Canvas for assistance in refining the Version 2 implementation.
