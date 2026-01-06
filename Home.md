# Euclid LMS (Mahindra University's Moodle Derivative)

**Version:** 0.2  
**Last Updated:** January 6, 2026  
**Maintained By:** Atharv Ashish Garg (SE23UCSE223)

---

## Table of Contents

1. [Overview](#overview)
2. [Infrastructure Setup](#infrastructure-setup)
3. [Migration Workflow](#migration-workflow)
4. [Troubleshooting Playbook](#troubleshooting-playbook)
5. [Appendix](#appendix)

---

## Overview

This document is supposed to serve as the holy grail in the situations where
there is a panic/upgrade/fix that needs to be implemented to the
[moodle](https://moodle.org) architecture hosted on our university's servers.

The maintainers must have strong foundations about:

- [Docker](https://www.docker.com/)
- [Caddy](https://caddyserver.com/docs/)
- Other Server-based deployements (such as nginx, apache, etc.)
- [Moodle versionings and vulnerabilities](https://download.moodle.org/releases/latest/)
- [Bash commands/scripting](https://devhints.io/bash)
- Networking fundamentals
- Web applications fundamentals (optional:
  [OWASP Fundamentals](https://devguide.owasp.org/))

## Infrastructure Setup

The Moodle instance operates as a containerised application. Network traffic is
managed through port mappings between the Docker containers and the host system.
At the core of this infrastructure is `caddy`, which acts as the reverse proxy
and web server. It handles `TLS/SSL certificate` provisioning and
authentication, ensuring the site is served securely.

Executing `docker ps -a` in the server shell will display the active container
inventory. The standard deployment consists of three primary containers:

1.  **Moodle Host (Ubuntu):** Serves the Moodle application using Apache. It
    maps external port 12344 to internal port 80 (`12344:80`).
2.  [Judge0 IDE](https://code.euclid-mu.in) (see the
    [GitHub repo](https://github.com/MarkVI2/Judge0-ide) for more details; The
    port mapping on this is done like \_\_\_\_ )
3.  **Jobe/Coderunner**: Handles the evaluation of all code submissions.

The caddyfile to be edited exists at `/etc/Caddy/Caddyfile`
