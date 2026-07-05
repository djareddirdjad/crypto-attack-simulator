# crypto-attack-simulator

A from-scratch C implementation of classical and modern cryptographic attacks,
built on a hand-rolled arbitrary-precision integer library (no GMP) and a
from-scratch AES-128 implementation (no OpenSSL). Every attack in this repo
runs against a real, working cipher implementation — not a mock.

## Why

Most "crypto" portfolio projects call a library and stop there. This one
builds the number theory and the block cipher itself, then uses them to
break deliberately vulnerable setups: recovering RSA private keys and
plaintexts from weak parameters, extracting plaintext from a real AES-CBC
padding oracle, breaking classical ciphers with statistical cryptanalysis,
and recovering a secret through a timing side channel.

## Status — complete

- [x] Bignum core: add/sub/mul/div/mod, modpow, gcd/egcd/modinv, isqrt, iroot
- [x] Classical cryptanalysis: frequency analysis, Caesar breaking, Vigenere key-length detection (Index of Coincidence) + key recovery
- [x] RSA attacks: Fermat factorization, Wiener's attack, common modulus attack, Hastad broadcast attack
- [x] AES-128 (FIPS-197, verified against the official test vector) + CBC mode + PKCS#7 padding oracle attack
- [x] Timing side-channel attack against a naive early-exit comparison

All modules are tested against known vectors (see "Verification" below).

## Build

```
make            # builds ./crack
make test       # builds and runs the bignum self-test suite
```

## Usage

```
./crack bignum-selftest                                  verify the math core

./crack classical freq <text>                             letter frequency histogram
./crack classical caesar <ciphertext>                     brute-force break a Caesar cipher
./crack classical vigenere <ciphertext> [maxlen]          break a Vigenere cipher (default maxlen=20)

./crack rsa fermat <n>                                    factor n when p,q are close
./crack rsa wiener <e> <n>                                recover a small private exponent d
./crack rsa common-modulus <n> <e1> <c1> <e2> <c2>        recover m from same message under two coprime exponents
./crack rsa hastad <e> <n1> <c1> ... <ne> <ce>            recover m broadcast unpadded to e recipients

./crack padding-oracle demo                               full AES-CBC padding oracle attack demo
./crack timing demo                                       full timing side-channel attack demo
```

All RSA arguments accept decimal or `0x`-prefixed hex.

## Verification

- Bignum: modpow/modinv/gcd/isqrt checked against known values (`make test`)
- AES-128: encrypt/decrypt checked bit-for-bit against the official FIPS-197 test vector (key `000102030405060708090a0b0c0d0e0f`, plaintext `00112233445566778899aabbccddeeff` -> ciphertext `69c4e0d86a7b0430d8cdb78070b4c55a`)
- Wiener's attack: recovers the textbook example (n=90581, e=17993 -> d=5, p=379, q=239)
- Fermat factorization: recovers p,q for a modulus with two 16-digit primes 54 apart
- Common modulus attack: recovers a 30-digit message encrypted under e=65537 and e=65539
- Hastad broadcast: recovers a message broadcast with e=3 across 3 independently generated ~100-digit moduli
- Vigenere: recovers a 9-letter key ("discovery") from ~500 letters of ciphertext
- Padding oracle: recovers a 47-character secret message using only padding-validity responses (no key access)
- Timing attack: recovers an 11-character password using only response-time measurements

## Architecture

```
include/       public headers, one per module
src/
  bignum.c         arbitrary-precision arithmetic (base 2^32 limbs, schoolbook algorithms)
  aes.c            AES-128 block cipher + CBC mode + PKCS#7 padding, from scratch
  classical.c      frequency analysis, Caesar breaking, Vigenere key recovery
  rsa_attacks.c    Fermat factorization, Wiener's attack, common modulus, Hastad broadcast
  padding_oracle.c vulnerable oracle simulation + byte-at-a-time CBC attack
  timing_attack.c  naive early-exit comparison + timing-based recovery
  main.c           CLI dispatcher
```

The bignum and AES layers are schoolbook/textbook implementations --
correct, but deliberately not constant-time or side-channel-hardened,
since they exist to demonstrate attacks, not to protect against them.
