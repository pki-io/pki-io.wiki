![Threat Model Component Sketch v1](https://raw.githubusercontent.com/pki-io/docs/master/threat_model_component_sketch_v1.png)
[Threat Model Component Sketch v1](https://raw.githubusercontent.com/pki-io/docs/master/threat_model_component_sketch_v1.png)

* EoP Instructions can be found here: http://blogs.microsoft.com/cybertrust/2010/03/02/announcing-elevation-of-privilege-the-threat-modeling-game/
* Original game download: http://www.microsoft.com/en-us/download/details.aspx?id=20303
* Online game tool: http://eopgame.herokuapp.com
* Threat modelling book: http://www.threatmodelingbook.com/

# Card 1 - 10 of Repudiation - Fraser Scott - 20150211

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=1&m=3ab4a645e3af6117d741dd7defcfe53ff783a1b0

> An attacker can get arbitrary data into logs from unauthenticated (or weakly authenticated) outsiders without validation

## Threat

An unauthenticated API user makes an API call with arbitrary data in the public API ID header. As this doesn't map to a legitimate API ID, the system logs the failed authentication attempt. A parsing/format bug allows the attacker to change the format of the log entry using the data contained in the API ID.

## Threat

The API system administrators have turned on remote syslog to a central syslog server (not shown) and use unauthenticated UDP. The attacker spoofs the API server source address and sends arbitrary data to the syslog server.

# Card 2 - Ace of Repudiation - Fraser Scott - 20150213

Card URL: http://eopgame.herokuapp.com/?s=oDI7TQh0LP7zoacx&c=2&m=69a6e591fcaf0ad54719edd5cb0e7d654092ed5e

> You've invented a new Repudiation attack

## Threat