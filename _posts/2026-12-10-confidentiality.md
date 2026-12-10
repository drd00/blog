---
layout: post
title: Providing confidentiality with encryption
tags: [cryptography]
---

Encryption is used to provide confidentiality in data exchanged between Alice and Bob in our example. The intended
outcome is that no intermediate entity should be able to understand protected contents in the messages exchanged
between Bob and Alice.

There are broadly two categories of encryption:
1. **Symmetric encryption**;
2. **Asymmetric encryption**.

When encrypting or decrypting data, a common concept is that of a *key*, which should be a random-looking value
used to encrypt and/or decrypt message contents.

# Symmetric encryption
For symmetric encryption, a single secret key is used to encrypt and decrypt messages; given the secret key,
plaintext (unencrypted, plain data) can be encrypted and ciphertext (already encrypted data) can be decrypted,
provided the key used for encryption and decryption is identical.

## Symmetric encryption algorithm categories
There are two categories of symmetric encryption algorithm which are relevant to us:
1. **Block ciphers**;
2. **Stream ciphers**.

### Block ciphers
A *block cipher* takes a fixed-size block (often 128 bits) and a secret key, and outputs a fixed-sized encrypted
output deterministically.When a block cipher is used on a plaintext block of size *N* bits, the output of the
block cipher function is a corresponding ciphertext of size *N* bits. The most common block cipher in use today
is the *Advanced Encryption Standard* (AES).

Because block ciphers take fixed-size blocks as input, it's necessary to repeatedly apply the block cipher
function on subsequent plaintext segments for inputs which exceed the block-size. For instance, if
a message is 512 bits in length, it would be necessary to encrypt the first segment equal to the block size (for
instance, let's assume this is 128 bits), and then the next 128 bits of plaintext, and so on, until all
512 bits of plaintext have been encrypted.

A good block cipher should be deterministic for a given block but not predictable. That is to say: a given
input should always yield the same output from a block cipher function, but if even a single bit is flipped
in the plaintext input, the output ciphertext should ideally look very different.

#### Block cipher modes
The deterministic nature of block ciphers can present an issue, however, as repeatedly applying a block cipher
to plaintext inputs naively can reveal patterns in the plaintext. For example, if the first 128 bits of plaintext
were identical to the second 128 bits, applying the block cipher to the first block independently of the second
block would yield two identical ciphertext blocks, so an observer could tell that those blocks must have been
identical in the plaintext as well.

The naive application of a block cipher as I've discussed in these toy examples is referred to as using the
block cipher in the *Electronic Codebook (ECB)* mode; each block is encrypted independently of previous blocks.
One means of addressing this is to instead use the *Cipher Blockchaining (CBC)* mode. This introduces an
*Initialization Vector (IV)*, which is a random-looking sequence of bits with length matching the cipher's
block size (in AES, the IV is a 128-bit value). The IV must be known to both parties in the exchanges in order
to encrypt or decrypt a message, but it can be sent in clear (unencrypted).

For encryption, the IV is *XOR*'d (exclusive OR, a bitwise operation) with the first input block before
passing through the AES function. For subsequent blocks, the encrypted output of the previous block
(which, in case of AES, is likewise 128 bits) is then XOR'd with the input for the current block.
For decryption, this process is effectively reversed: AES is used first for decryption, and then XOR'd
with the IV or previous ciphertext block, and so on. This means that repeated plaintext blocks result 
in different ciphertext blocks, so patterns in the plaintext can no longer leak in the ciphertext.

#### Input size and padding
Another consideration when using a block cipher is that it is quite likely that a given plaintext message
has a length which is not evenly divisible by the block size. In this case, the plaintext input must be
padded such that it can be split into equal-sized blocks for encryption. This padding can then be removed
after decryption.

### Stream ciphers

