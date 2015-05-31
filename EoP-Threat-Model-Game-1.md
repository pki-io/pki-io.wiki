![Threat Model Component Sketch v1](https://raw.githubusercontent.com/pki-io/pki-io/master/images/threat_model_component_sketch_v1.png)

* EoP Instructions can be found here: http://blogs.microsoft.com/cybertrust/2010/03/02/announcing-elevation-of-privilege-the-threat-modeling-game/
* Original game download: http://www.microsoft.com/en-us/download/details.aspx?id=20303
* Online game tool: http://eopgame.herokuapp.com
* Threat modelling book: http://www.threatmodelingbook.com/

# Card 1 - 10 of Repudiation
_Fraser Scott 20150211_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=1&m=3ab4a645e3af6117d741dd7defcfe53ff783a1b0

> An attacker can get arbitrary data into logs from unauthenticated (or weakly authenticated) outsiders without validation

## Threat

An unauthenticated API user makes an API call with arbitrary data in the public API ID header. As this doesn't map to a legitimate API ID, the system logs the failed authentication attempt. A parsing/format bug allows the attacker to change the format of the log entry using the data contained in the API ID.

## Threat

The API system administrators have turned on remote syslog to a central syslog server (not shown) and use unauthenticated UDP. The attacker spoofs the API server source address and sends arbitrary data to the syslog server.

# Card 2 - Ace of Repudiation
_Fraser Scott 20150213_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=2&m=69a6e591fcaf0ad54719edd5cb0e7d654092ed5e

> You've invented a new Repudiation attack

Invented threat:

> Logs fail to contain temporally sensitive state information obtained up at the time of creation. Log analysis uses current state data without acknowledging that it may be incorrect. For example, log analysis looks up the geolocation for an IP address for an event which took place 6 months prior. However, 3 months prior the records for the IP range changed and the original geolocation details weren't recorded, resulting in possible false attribution.

## Threat

If logging IP addresses for audit purposes, for example when a node self-registers with the API, not logging the current reverse DNS hostname could later result false attribution if the hostname change isn't recorded elsewhere. Of course, a dns lookup (hopefully cached) would be relatively expensive, and probably not that useful in our case.

# Card 3 - 3 of Denial of Service
_Fraser Scott 20150213_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=3&m=644e81dd596104d110c592713a4c7a316d7402f3

> An attacker can make a client unavailable or unusable but the problem goes away when the attacker stops

## Threat

Unable to deploy new or updated certificates to affected client server. Revocation would still be possible.

## Threat

If the client is an administrator or admin process then the DoS would prevent all management from that admin. The attacker could use this to prevent revocations during an attack that a revocation would eliminate. Having multiple admins would mitigate this threat as long as another admin were available.

# Card 4 - Ace of Information Disclosure
_Fraser Scott 20150223_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=4&m=5dfe19d542adc9cefa6cca05fa47aba89370215d

> You've invented a new Information Disclosure attack

Invented threat:

> An attacker can access sensitive data by reading the memory of a running process.

## Threat

An attacker compromises an admin and is able to recover admin private keys. 

Possible mitigations
* Hardware Security Module
* Recovery from a compromised admin

# Card 5 - 5 of Spoofing
_Fraser Scott 20150223_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=5&m=91152a2df9276b91a8aba48feb314b21a30acb34

> An attacker can confuse a client because there are too many ways to identify a server

A classic example of this would be SSLstrip. A client first goes to a website using HTTP, and basically identifies the server via DNS. Then they go to log in, are redirected to a HTTP site, and end up identifying the server using the X.509 subject. SSLstrip works by preventing the latter and spoofing the TLS security using tricks like lock icon etc.

## Threat

Admin or node entity refers to another entity (lets say, the Org) using the entity's ID. For example, to obtain data from the API. Then the entity should verify the data using the Org's public signing key. The way of identifying the Org has changed from ID to public signing key. An attacker could possibly take advantage of this by spoofing the original ID, or by changing the data that is downloaded so that something unexpected is verified.

Possible mitigations:

* Use cryptography to prevent tampering of channels and ensure that trust is bootstrapped appropriately
* Derive ID from keys pairs so that the two are inherently linked. 

# Card 6 - 10 of Elevation of Privilege
_Fraser Scott 20150223_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=6&m=d504903fb1c718eb2bf12f50dbd841885bb4f480

> There's no reasonable way for a caller to figure out what security assumptions you make

## Threats

* Failure to keep root keys offline and secure
* Failure to protect admin process (e.g. compromised workstation)
* Failure to protect pairing keys in transit and at rest
* Failure to verify downloaded files

# Card 7 - 7 of Tampering
_Fraser Scott 20150224_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=7&m=25824410920fc92480c013737f610256340419a8

> An attacker can bypass permissions because you don't make names canonical before checking permissions

## Threats

Can't think of anything specific yet, but more generally

* Reading and writing of sensitive files
* API authorization

# Card 8 - King of Spoofing
_Fraser Scott 20150225_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=8&m=0a822191255cf540d2fa1d9a18c5b37d9e291b8a

> Your system ships with a default admin password, and doesn't force a change

No it doesn't ;p

# Card 9 - 5 of Denial of Service
_Fraser Scott 20150301_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=9&m=56616dd00c1847985ca4ef8692010293259970b5

> An attacker can make a client unavailable or unusable without ever authenticating but the problem goes away when the attacker stops

## Threats

Not directly related to this card, but as a general approach an attacker could flood with a large number of registration or csr documents and DoS the admin process. Possible mitigations

* Rate limit per client by ID or IP. 
* Admin handle X of each type of document per run. Thus a flood of registrations would only DoS other registrations, but CA revokes would remain unaffected.
* System must allow quick and easy recovery once DoS has been stopped. Eg. if there are a large number of messages, it should be possible to delete them all and allow the system to recover without any loss. Any legitimate messages should be automatically resent.

# Card 10 - Jack of Repudiation
_Fraser Scott 20150328_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=10&m=af67736d8fd6dd35f0b979cddc34e42d3826ff20

> An attacker can edit logs and there's no way to tell (perhaps because there's no heartbeat option for the logging system)

## Threat

The two main logs that are of interest are on the API system and the admin system. Being able to edit the admin logs would imply compromising the admin system, which should be relatively difficult as that only makes outbound connections, so would require some sort RCE via document parsing. More likely would be compromising the API system, which does accept inbound connections. If a reverse proxy is being used, perhaps a vulnerability in the web server could allow access as the web server user. 

### Possible mitigations

* Authenticating log entries using rolling hash, signature + counter, heartbeats etc
* Services should run as their own users (e.g. web server and API service should be different)
* Restricted permissions on log files
* Using append-only filesystem attributes
* Centralised logging / archiving

# Card 11 - 10 of Denial of Service
_Fraser Scott 20150328_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=11&m=dda0700ef6d729ff5d7cec6b328b29991dead511

> An attacker can make a service unavailable or unusable without ever authenticating and the problem persists after the attacker goes away

## Threat

This sounds like a fairly classic memory corruption or logic DoS that causing a process to crash and exit or completely hang. For the API service would by exploiting any bug that causes a panic, or a DoS in a reverse proxy if used. For the admin process this would have to cause a panic during or after document parsing.

# Card 12 - 7 of Information Disclosure
_Fraser Scott 20150530_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=12&m=ddd8d5f3bd172acec44e751d8d466d8f1d94cbb2

> An attacker can act as a 'man in the middle' because you don't authenticate endpoints of a network connection

## Threat

For the API, from a network perspective, this should only ever cause a loss of availability to/from the API service. The real authentication comes from the encryption and signing of documents that are stored and shared through the API.

## Threat

A MITM of a node bootstrap (e.g. ignoring host keys or other poor SSH config) could allow an attacker to get hold of the pairing key being used. This would allow them to bootstrap further nodes, so they could potentially reserve "interesting" names as part of a wider attack. For example, if they managed to get a "vpn" pairing id during the bootstrap of vpn-02.mycompany.net then they could also register vpn-03.mycompany.net from a system they have full control over. This combined with other attacks (such as social engineering) could expose uses of the VPN service.

## Threat

A MITM of a node bootstrap would also basically allow the attacker to replace any pki.io binaries sent with something malicious, resulting in a host compromise.

**Mitigation**

Use system ssh command on the admin system instead of a different implementation. This will allow the admins to use existing SSH configuration and will support a wider range of configuration options than if we tried to implement anything ourselves. 

# Card 13 - 2 of Spoofing
_Fraser Scott 20150531_

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=13&m=7ffd3116d958c1eee9b50fedd2d0ef0546018902

> An attacker could squat on the random port or socket that the server normally uses

## Threat