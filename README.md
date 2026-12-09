<div align="center">

# captchaby

**A small Python research script for hCaptcha token proof-of-work.**

Single file. No dependencies beyond `httpx`. Educational artifact.

<br />

[![License: MIT](https://img.shields.io/badge/License-MIT-3da639?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776ab?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Open Source](https://img.shields.io/badge/Open%20Source-Yes-3ecf8e?style=flat-square&logo=opensourceinitiative&logoColor=white)](#license)

</div>

> [!NOTE]
> **Research script.** Published to document how the hCaptcha challenge response is
> constructed — the SHA-1 proof-of-work loop, the payload shape, the client headers and
> the HSL string format. No GUI, no bundled browser, no bypass of modern image
> challenges. Enrichment exercise, not a production tool.

---

## What it is

A single-file Python script that walks the hCaptcha request flow end to end:

1. Calls `hcaptcha.com/checksiteconfig` with a host and sitekey.
2. Parses the returned `req` JWT-ish blob.
3. Runs the SHA-1 proof-of-work until a candidate string satisfies the `s` difficulty.
4. Builds the `h-captcha-response` HSL string the way the real client does.

The code is intentionally compact — one file, ~170 lines — so it reads as a walkthrough.

---

## Use it

```bash
pip install httpx
python captcha.py
```

Call the helpers from your own code:

```python
from captcha import REQ_Data, N_Data

req   = REQ_Data(host="example.com", sitekey="...", proxy="user:pass@host:port")
token = N_Data(req)
```

- `REQ_Data(host, sitekey, proxy)` — fetches the site config, returns the raw `c` challenge.
- `N_Data(req)` — runs the proof-of-work on that challenge, returns the HSL token string.

A proxy is required because the endpoint rate-limits bare IPs aggressively.

---

## How the proof-of-work works

The challenge `c` returned by `checksiteconfig` is a three-part dotted blob
(`header.payload.signature`). The payload contains:

| Field | Role |
| --- | --- |
| `s` | number of leading zero bits the SHA-1 must have |
| `d` | per-challenge salt the loop prepends |
| `t` | deadline the token is valid until |

The loop walks a 62-character alphabet (`0123456789/:` + `a-z` + `A-Z`), tries
`sha1(d + "::" + candidate)`, and returns the first candidate whose hash prefix meets `s`.

The final HSL is `"1:<s>:<timestamp>:<d>::<candidate>"`.

---

## Project layout

```
.
├── captcha.py     entry point + helpers
├── LICENSE
└── README.md
```

---

## License

Released under the **MIT License** — see [LICENSE](LICENSE). Free to read, use, modify
and redistribute, including commercially.

---

## Disclaimer

hCaptcha is a trademark of Intuition Machines, Inc. and is referenced descriptively only.
This project is not affiliated with, endorsed by or connected to Intuition Machines. The
repository is published for study and research. You are responsible for your own use and
for compliance with any applicable service terms, laws and regulations.

<!--
Topics / keywords:
hcaptcha, captcha, proof-of-work, sha1, python, httpx, reverse-engineering,
research, educational, open-source, mit
-->