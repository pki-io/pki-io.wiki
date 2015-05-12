## Architecture

* Authentication and authorization using encryption and signing keys separate to any CA keys. Also includes separation of signing and encryption.

### Architecture design goals

* Separation of services. Do one thing and do it well. (SOA approach)
* Security critical services only make outbound connections
* Asynchronous using message bus

### Overview

![Architecture Overivew](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/architecture_overview_1.png)

![Service Hierarchy](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/service_hierarchy.png)

![Security Model Overivew](https://raw.githubusercontent.com/wiki/pki-io/pki.io/images/security_model_overview.png)

### Data formats?

* JSON

### API service

# Alternatives

Pros and cons compared to alternatives? What do they do well, what can we do better?

* [EJBCA](http://www.ejbca.org/)
* Configuration Management (e.g. Puppet, Chef, Ansible, Salt)
* Custom PKI
* https://sslmate.com/
* https://letsencrypt.org/

# People

Who is behind pki.io
