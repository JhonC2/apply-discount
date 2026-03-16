# Apply Discount Function

## Description
This project implements a Python function called `apply_discount` that calculates the final price after applying a percentage discount. 

The function also includes input validation to ensure that both the price and the discount are valid numeric values and within the correct ranges.

## User Requirements

The function must:

- Accept two parameters: `price` and `discount`
- Validate that `price` is a number
- Validate that `discount` is a number
- Ensure `price` is greater than 0
- Ensure `discount` is between 0 and 100
- Return the final price after applying the discount

## Function

```python
def apply_discount(price, discount):