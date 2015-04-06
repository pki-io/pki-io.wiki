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

    $ ./pki.io help ca
    Manages Certificate Authorities

    Usage:
        pki.io ca [--help]
        pki.io ca new <name> --tags <tags> [--ca-expiry <days>] [--cert-expiry <days>] [--dn-l <locality>] [--dn-st <state>] [--dn-o <org>] [--dn-ou <orgUnit>] [--dn-c <country>] [--dn-street <street>] [--dn-postal <postalCode>]
        pki.io ca list
        pki.io ca delete <name> --confirm-delete=<reason>

## Secure

pki.io is designed to be secure, using existing trust relationships and standard crypto primitives.

    $ pki.io pairing-key new --tags web,database

## Scalable

pki.io is designed to scale from 1 server to thousands, from 1 admin to enterprises.

    $ pki.io node cert --name web01 --tags web --export - | ssh web01 'tar zxvf - -C /opt/pki.io'

# Getting started

## Install pki.io
## Create an org
## Stand alone cert
## Node over ssh

# Security

## Summary
 * Admins are trusted
 * Re-use existing trusted platforms and relationships
 * API service for availability only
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

STRIDE and Elevation of Privilege for high level component-based modelling. Code-level specification using ThreatSpec.

    // ThreatSpec TMv0.1 for AESEncrypt
    // Mitigates cryptography against weak cipher with strong encryption cipher in CBC mode
    // Mitigates cryptography against weak cipher with sufficient key size
    // Mitigates cryptography against failure to use a random IV in CBC mode with generated random IV

    // AESEncrypt is an opinionated helper function that implements 256 bit AES in CBC mode.
    // It creates a random 128 bit IV which is returned along with the ciphertext.
    func AESEncrypt(plaintext, key []byte) (ciphertext []byte, iv []byte, err error) {
    ...
    }

Report https://github.com/pki-io/docs/wiki/ThreatSpec-TMv0.1

### Links to further docs

# Docs
## Further guides

# Community and support
* Link to source code https://github.com/pki-io
* Link to mailing list https://groups.google.com/forum/#!forum/pki_io
* Email and twitter contact hello@pki.io @pki_io

# Footer

    hello@pki.io | security@pki.io | privacy policy