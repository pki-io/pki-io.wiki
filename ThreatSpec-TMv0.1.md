# ThreatSpec Report for ...

# Analysis
* Functions found: 64
* Functions covered: 3.13% (2)
* Functions tested: 50.0% (1)

# Components
## cryptography
### Threat: Use of Insufficiently Random Values (CWE-330)
* Mitigation: standard package which uses secure implementation

### Threat: Use of Password Hash With Insufficient Computational Effort (CWE-916)
* Mitigation: PBKDF2 provided by a standard package

### Threat: Use of a One-Way Hash without a Salt
* Mitigation: secure generation of salt using strong PRNG