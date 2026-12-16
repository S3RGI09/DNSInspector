# DNSInspector

[![CI](https://github.com/S3RGI09/DNSInspector/actions/workflows/ci.yml/badge.svg)](https://github.com/S3RGI09/DNSInspector/actions/workflows/ci.yml)

A small Python command-line utility that looks up common DNS records for a domain and prints the results in the terminal.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)

## Overview

DNSInspector performs DNS lookups for the following record types:

| Record | Purpose |
| --- | --- |
| `A` | IPv4 addresses |
| `AAAA` | IPv6 addresses |
| `CNAME` | Canonical name |
| `MX` | Mail exchangers and priorities |
| `NS` | Authoritative name servers |

It also attempts to resolve the domain to an IPv4 address using Python's standard `socket` module.

## Requirements

- Python 3
- Internet access and a working DNS resolver
- `dnspython`

Install the dependency:

```bash
python3 -m pip install dnspython
```

## Getting started

```bash
git clone https://github.com/S3RGI09/DNSInspector.git
cd DNSInspector
python3 dnsinspector.py
```

Enter a domain when prompted, for example:

```text
Introduce el dominio para recopilar información de DNS (ejemplo.com): example.com
```

The program prints the IPv4 resolution and the available records. A record type with no answer is displayed as empty.

## How it works

DNSInspector uses `dnspython` to query each supported record type separately. It uses the system resolver configuration unless the environment or Python DNS library is configured otherwise.

The tool is intentionally small: it does not perform zone transfers, subdomain enumeration, DNSSEC validation, recursive brute-force discovery or a full DNS security audit.

## Limitations

- The initial `socket.gethostbyname()` check requires an IPv4 resolution. A domain that is reachable only over IPv6 may fail this preliminary check.
- DNS answers can vary by resolver, network, geography and time.
- Empty results do not necessarily indicate a misconfiguration; the domain may simply not publish that record type.
- This is an inspection utility, not a vulnerability scanner.

## Responsible use

DNS records are generally public information. Use the tool for domains you own, administer or are authorised to assess, and respect applicable policies and laws.

## Contributing

Issues and pull requests are welcome. Please include clear reproduction steps for bug reports.

## License

Distributed under the GNU General Public License v3.0. See [LICENSE](LICENSE).


## Project resources

- [Changelog](CHANGELOG.md)
- [Contributing guidelines](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
