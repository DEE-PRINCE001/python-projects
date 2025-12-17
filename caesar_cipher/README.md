# Caesar Cipher

Simple Python implementation of the Caesar cipher with helper functions for encryption and decryption.

## Overview

- **File:** `main.py` — contains a `caesar` function and two helpers: `encrypt` and `decrypt`.
- **Purpose:** Shift alphabetic characters by a fixed number (Caesar cipher). Preserves case; non-letter characters are unchanged.

## Features

- Encrypt and decrypt text with a specified shift.
- Validates `shift` is an integer between 1 and 25 and returns a helpful message for invalid input.
- Preserves uppercase and lowercase letters.

## Usage

Import or call the functions in `main.py`:

- `caesar(text, shift, encrypt=True)` — core function. If `encrypt=False`, it will decrypt (shift in the opposite direction).
- `encrypt(text, shift)` — convenience wrapper to encrypt.
- `decrypt(text, shift)` — convenience wrapper to decrypt.

Example (in Python):

```python
from main import encrypt, decrypt

cipher = encrypt('freeCodeCamp', 3)
print(cipher)  # -> iuhhFrghFdps

plain = decrypt(cipher, 3)
print(plain)   # -> freeCodeCamp
```


## Constraints & Notes

- `shift` must be an integer between `1` and `25`. If an invalid `shift` is provided, the functions return a descriptive string (not an exception).
- Non-alphabet characters (digits, punctuation, whitespace) are left unchanged.

## Contributing

Small educational project — contributions welcome. If you add features, please include tests or examples.

## License

This project is provided as-is for educational purposes. No license file included; add one if you plan to publish.
