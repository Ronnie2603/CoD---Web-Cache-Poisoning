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

The lab demonstrates how a cache that includes the `User-Agent` header in its cache key (via `Vary: User-Agent`) can be poisoned selectively to target a specific victim. The script extracts the victim's `User-Agent` through a malicious blog comment, identifies the reflected unkeyed header and affected script endpoint, publishes the JavaScript payload to the exploit server, and poisons the cache specifically for that victim.

#### Before running the script

1. Start the Academy lab and open its exploit server.
2. Get the lab UUID from its hostname (`<LAB_UUID>.h1-web-security-academy.net`) and the exploit server UUID (`exploit-<EXPLOIT_SERVER_UUID>.exploit-server.net`).
3. No manual configuration on the exploit server is required: the script automatically stores the malicious JavaScript payload at the discovered endpoint.

#### Usage

From the repository root, with the virtual environment activated:

```bash
python targeted_wcp_using_unknown_header.py --url LAB_UUID --exploit EXPLOIT_SERVER_UUID
```

If `--url` or `--exploit` are omitted, the script prompts for them interactively.

The script runs in three automated phases:

1. **Find Victim User-Agent** — locates the first blog post, posts a malicious comment pointing to the exploit server, and polls its logs until the victim's `User-Agent` is captured.
2. **Find Reflected Header** — probes a set of common unkeyed headers to detect which header is reflected and extract the target endpoint path.
3. **Web Cache Poisoning** — uploads the JavaScript payload to the exploit server, poisons the cache using the victim's `User-Agent` and the reflected header, and monitors the exploit server logs until the victim fetches the poisoned resource.

Once the lab is completed, an interactive prompt lets you either quit (`q`) or continue poisoning (`c`). Choosing `c` starts a continuous re-poisoning loop (stoppable with `Ctrl+C`), allowing manual inspection of the poisoned response through a browser or proxy.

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
