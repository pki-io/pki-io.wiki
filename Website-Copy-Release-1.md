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

## Warning (geocities?)

* Code is ugly and undocumented
* Test coverage sucks
* There are bugs
* Important features missing
* Documentation is minimal
* Threat modelling only just started
* Not audited, probably many security holes 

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

    $ wget ...
    $ tar zxvf pki-io-linux-amd64.tar.gz -C /usr/local/bin

## Create an org

    $ pki.io init my-org
    Creating Admin entity
    Generating admin keys
    Creating Org entity
    Generating Org keys
    Saving local admin
    Saving public admin
    Creating org index
    Saving org public entity to home
    $ cd my-org/

## CA and standalone cert

Create a CA

    $ pki.io ca new web-root --tags web --dn-o pki.io --dn-ou webops
    Loading admin app
    Loading admin entity
    Loading org entity
    Saving CA
    Updating index

Create a standalone certificate

    $ pki.io cert new test-web-1 --export test1.tar.gz --expiry 60 --ca web-root --dn-o pki.io --dn-ou web-test
    Loading admin app
    Loading admin entity
    Loading org entity
    Export to 'test1.tar.gz'

See what files we've got

    $ tar -tzf test1.tar.gz
    test-web-1-cacert.pem
    test-web-1-cert.pem
    test-web-1-key.pem

Extract the certificate and take a look

    $ tar -zxOf test1.tar.gz test-web-1-cert.pem | openssl x509 -noout -subject -issuer -startdate -enddate
    subject= /O=pki.io/OU=web-test/CN=test-web-1
    issuer= /O=pki.io/OU=webops/CN=web-root
    notBefore=Apr  6 08:18:37 2015 GMT
    notAfter=Jun  5 08:18:37 2015 GMT

## Node over ssh

Create a new pairing key for web servers

    $ pki.io pairing-key new --tags web
    Loading admin app
    Loading admin entity
    Loading org entity
    Creating the key
    Saving key to index
    Pairing ID: 70ddaa68f47de74fe04f308ada6c8db1
    Pairing key: 4eb44b2911fcbb7a40ba2d012c0bfaaf

Create a node

    $ pki.io node new web01 --pairing-id 70ddaa68f47de74fe04f308ada6c8db1 --pairing-key 4eb44b2911fcbb7a40ba2d012c0bfaaf
    Loading admin app
    Loading admin entity
    Loading org entity
    Creating new node
    Generating node keys
    Encrypting node for org
    Pushing container to org
    Switching to node context
    Creating node index
    Creating node config
    Creating CSRs
    Generating CSRs
    ...

Process any new nodes

    $ pki.io org run
    Loading admin app
    Loading admin entity
    Loading org entity
    Registering nodes
    Found 1 nodes to register
    Reading pairing key: 70ddaa68f47de74fe04f308ada6c8db1
    Verifying and decrypting node registration
    Adding node to index
    Encrypting and signing node for Org
    Looking for CAs for tag web
    Found CA 113162238499713286037804545916553267629
    Getting CSR for node
    Setting CSR name from node
    Getting CA
    Creating certificate
    Tagging cert
    Signing cert
    Pushing certificate to node
    Found 0 nodes to register

Get any new certs for node

    $ pki.io node run --name web01
    Loading admin app
    Loading admin entity
    Loading org entity
    Loading node app
    Loading node index
    Processing certs
    Found 1 certs to process
    Found 0 certs to process
    Saving node index

Take a look a look

    $ pki.io node cert --name web01 --tags web --export - | tar -zxOf - web01-cert.pem | openssl x509 -noout -subject -issuer -startdate -enddate
    Loading admin app
    Loading admin entity
    Loading org entity
    Loading node app
    Loading node index
    Getting certs for tag: web
    Exporting
    subject= /O=pki.io/OU=webops/CN=web01
    issuer= /O=pki.io/OU=webops/CN=web-root
    notBefore=Apr  6 08:20:48 2015 GMT
    notAfter=Jul  5 08:20:48 2015 GMT

# Docs
## Further guides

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

# How it works


# Community and support
* Link to source code https://github.com/pki-io
* Link to mailing list https://groups.google.com/forum/#!forum/pki_io
* Email and twitter contact hello@pki.io @pki_io

# Footer

    hello@pki.io | security@pki.io | privacy policy