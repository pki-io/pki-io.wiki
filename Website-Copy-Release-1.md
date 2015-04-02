# Intro
## Title
## Tag line
## Aim

# Release 1
## Announcement
## Link to Getting Started
## Notification list
## Link to roadmap doc

# Benefits

## Easy
## Secure
## Scalable

# Getting started
## Install pki.io
## Create an org
## Stand alone cert
## Node over ssh

# Security

## Summary
 * Admins are trusted
 * API service for availability
 * Encrypt-then-MAC used for all secured data
 * Group encryption with random AES key encrypted with each admin public key
 * NIST P-256 ECIES and ECDSA by default, 2048 bit RSA alternative
 * AES 256 for symmetric
 * SHA-256 used for hashing where required
 * PBKDF2 used for key expansion
 * Secure PRNG
 * 128 bit random shared keys

### Disclosure policy

### Threat modelling

    // ThreatSpec TMv0.1 for AESEncrypt
    // Mitigates cryptography against weak cipher with strong encryption cipher in CBC mode
    // Mitigates cryptography against weak cipher with sufficient key size
    // Mitigates cryptography against failure to use a random IV in CBC mode with generated random IV

    // AESEncrypt is an opinionated helper function that implements 256 bit AES in CBC mode.
    // It creates a random 128 bit IV which is returned along with the ciphertext.
    func AESEncrypt(plaintext, key []byte) (ciphertext []byte, iv []byte, err error) {
    ...
    }

### Links to further docs

# Docs
## Further guides

# Community and support
## Link to source code
## Link to mailing list
## Email and twitter contact

# Footer
## General contact
## Security contact
## Privacy