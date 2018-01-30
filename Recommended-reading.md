## Recommended reading
### Hashing algorithms
- [An Introduction to Cryptographic Hash Functions](http://www.dev-hq.net/posts/4--intro-to-cryptographic-hash-functions)
    - Very short intro.
    - Hashing functions, rainbow tables, salt
- [An Illustrated Guide to Cryptographic Hashes](http://www.unixwiz.net/techtips/iguide-crypto-hashes.html)
    - Brief explanation with command-line examples and diagrams.
    - Hashing passwords, digital signatures, collisions, collision resistance, weaknessess in SHA-1 and MD5.
- [Don’t Hash Secrets](https://benlog.com/2008/06/19/dont-hash-secrets/)
    - Hashing and salting.
        Why a hash on its own is not a good signature (you can easily get a hash of the original input with stuff added at the end).
        HMAC.
- [Hash Collisions and the Birthday Attack](https://www.hackthissite.org/articles/read/1066)
    - Hash collisions, birthday paradox, finding two passwords that hash to the same value (birthday attack).