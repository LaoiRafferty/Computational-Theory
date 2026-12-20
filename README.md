# Computational-Theory

An implementation of the SHA-256 hash function from the Secure Hash Standard
(FIPS 180-4) in Python and NumPy.

All work is in [`problems.ipynb`](problems.ipynb). 

## Contents

| Problem | Topic |
|---|---|
| 1 | Representing SHA-256 data |
| 2 | Bitwise functions |
| 3 | Generating the round constants and initial hash from primes |
| 4 | Padding and parsing messages into 512-bit blocks |
| 5 | The compression function and message schedule |
| 6 | Complete `sha256(msg)` and tested against `hashlib` |

## Setup

Requires Python 3.10 or later.

```bash

git clone https://github.com/LaoiRafferty/Computational-Theory
cd Computational-Theory
pip install -r requirements.txt
jupyter notebook problems.ipynb

```

Use **Kernel > Restart & Run All** to run every cell in order. The notebook
runs in a few seconds.

## Using the code

```python

sha256(b"abc")
# 'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad'

```

`sha256` takes a `bytes` object and returns a 64-character lowercase hex string.
Text must be encoded first, for example `"café".encode("utf-8")`.

## Testing

Each problem ends with `assert` tests. Problem 6 checks `sha256` against
Python's built-in `hashlib.sha256` on:

- the empty message and short ASCII strings
- non-ASCII UTF-8 text
- lengths either side of the padding boundaries 
- a long message



## References

- NIST, *Secure Hash Standard (SHS)*, FIPS PUB 180-4, 2015.
  <https://csrc.nist.gov/pubs/fips/180-4/upd1/final>

- Python documentation, [`hashlib`](https://docs.python.org/3/library/hashlib.html),
  used as the reference implementation for testing.

- NumPy documentation, [fixed-width integer types](https://numpy.org/doc/stable/reference/arrays.scalars.html),
  used for 32-bit unsigned arithmetic with wraparound.
