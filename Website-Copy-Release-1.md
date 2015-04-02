# Intro
* Title
* Tag line
* Aim

Welcome to pki.io, scalable and open source X.509 certificate management.
Our aim: Help make network encryption the norm.

# Release 1
## Announcement
We are excited to announce the first alpha release of pki.io. Although there is still a lot of work to do before version 1.0, this release ...

* Link to Getting Started

## Notification list

If you'd like to be kept up to date...

## Link to roadmap doc

For the full roadmap to Version 1.0, see ...

# Benefits

## Easy

pki.io is designed to easy to use thanks to sensible defaults, minimal configuration options and an intuitive command line interface.

    $ pki.io ....

## Secure

pki.io is designed to be secure, using existing trust relationships and



## Scalable

pki.io is designed to scale from 1 server to thousands, from 1 admin to enterprises.

   $ for i in {1..100}; do pki.io node new web-$i --invite-id xxx --invite-key yyy; done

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