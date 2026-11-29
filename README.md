# Web Cache Poisoning — Cyber Offence and Defence project

A collection of scripts for the **Web Cache Poisoning** labs on [PortSwigger Web Security Academy](https://portswigger.net/web-security/all-labs#web-cache-poisoning).

## Setup

Use Python 3 and install the dependencies in a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Labs and scripts

### `parameter_cloaking.py`

#### PortSwigger lab

- [Lab: Parameter cloaking](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-param-cloaking)

#### Description

TODO

#### Usage

TODO

---

### `targeted_wcp_using_unknown_header.py`

#### PortSwigger lab

- [Lab: Targeted web cache poisoning using an unknown header](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-targeted-using-an-unknown-header)

#### Description

TODO

#### Usage

TODO

---

### `exploit_a_DOM_vulnerability.py`

#### PortSwigger lab

- [Lab: Web cache poisoning to exploit a DOM vulnerability via a cache with strict cacheability criteria](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-to-exploit-a-dom-vulnerability-via-a-cache-with-strict-cacheability-criteria)

#### Description

The lab demonstrates how a poisonable cache can cause a page to load data controlled by the exploit server, which is then processed unsafely by the site's JavaScript. The script checks whether the `X-Forwarded-Host` header is reflected, attempts to poison the cache, and then verifies the response with a clean request.

#### Before running the script

1. Start the Academy lab and open its exploit server.
2. On the server, configure the `/resources/json/geolocate.json` resource with the response required by the lab and enable CORS (`Access-Control-Allow-Origin: *`). The script does **not** automatically publish this resource to the exploit server.
3. Get the lab UUID from its hostname (`<LAB_UUID>.web-security-academy.net`) and the exploit server UUID (`exploit-<EXPLOIT_SERVER_UUID>.exploit-server.net`).
4. Make sure local port `8000` is available. The script starts a local HTTP server on this port, listening on all interfaces (`0.0.0.0`).

#### Usage

From the repository root, with the virtual environment activated:

```bash
python exploit_a_DOM_vulnerability.py -w LAB_UUID -e EXPLOIT_SERVER_UUID
```

The script runs in three phases, prompting you to continue before each subsequent phase:

1. **Reconnaissance** — checks whether `X-Forwarded-Host` is reflected in the response.
2. **Cache poisoning** — sends up to 20 requests, pausing for half a second between them, and looks for a reflected response served as a _cache hit_.
3. **Verification** — sends a request without the header and checks whether the response still contains the exploit server's hostname.
