<div align="center">

# 🔍 Nord-Checker

**A single-file Python checker that validates NordVPN logins through randomly selected public HTTP proxies.**

![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)
![Threads](https://img.shields.io/badge/Threads-150-2ea44f?style=for-the-badge)
![Proxies](https://img.shields.io/badge/Proxies-HTTP-orange?style=for-the-badge)
![Endpoint](https://img.shields.io/badge/Endpoint-api.nordvpn.com-00A8E1?style=for-the-badge)

[Features](#-features) · [How it works](#-how-it-works) · [Usage](#-usage) · [Safety](#-safety--limitations) · [License](#-license)

</div>

---

## 📑 Table of Contents

- [Features](#-features)
- [How It Works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Requirements & Installation](#-requirements--installation)
- [Usage](#-usage)
- [Safety & Limitations](#-safety--limitations)
- [License](#-license)

---

## 🚀 Features

| Capability | Implementation |
| :-- | :-- |
| Account input | `accounts.txt`, one `email:password` pair per line |
| Proxy input | `proxies.txt`, one `host:port` HTTP proxy per line |
| Proxy refresh | Downloads the `jetkai/proxy-list` HTTP list from GitHub and overwrites `proxies.txt` at process start |
| Proxy pre-flight | Sends `GET https://nordvpn.com/` through a randomly chosen proxy with a 7.5-second timeout and a random User-Agent |
| Concurrency | `ThreadPoolExecutor(max_workers=150)` submits one task per account line |
| Credential check | `POST https://api.nordvpn.com/v1/users/tokens` with a JSON body containing `username` and `password` |
| Success test | The response body must contain the substring `user_id` |
| Valid output | Appends confirmed `email:password` lines to `checked/valid.txt` |
| HTTP 429 handling | Marks the proxy as banned and removes it from the in-memory proxy list |
| Logging | Loguru writes `log.log` with a 10-day retention policy |
| Console | Prints a `Nord Checker` ASCII banner; on Windows it also updates the console title with live counters |

The script has no command-line arguments, config file, or persistent job state. Every run re-reads the two input files and rechecks every account.

---

## ⚙️ How It Works

```mermaid
flowchart TD
    A["Start: python3 main.py"] --> B["Download proxy list from GitHub raw"]
    B --> C["proxies.txt (overwritten)"]
    D["accounts.txt"] --> E["setup(): read both files line by line"]
    C --> E
    E --> F["run(): split each line on ':'<br/>submit email + password to the pool"]
    F --> G["check_account()"]
    G --> H["get_proxy(): random host:port<br/>GET https://nordvpn.com/ with 7.5 s timeout"]
    H -->|proxy responds| I["POST https://api.nordvpn.com/v1/users/tokens"]
    H -->|error or timeout| H
    I -->|body contains user_id| J["Append line to checked/valid.txt"]
    I -->|HTTP 429| K["Remove proxy from memory<br/>increment banned counter"]
    I -->|any other response| L["Increment invalid counter"]
    J --> M["log.log + console output"]
    K --> M
    L --> M
```

### Numbered request flow

1. **Bootstrap.** Importing `main.py` downloads the upstream HTTP proxy list with `urllib.request.urlretrieve` and writes it to `proxies.txt`. The previous file content is replaced before any account is checked.
2. **Setup.** `setup()` reads `accounts.txt` and `proxies.txt`, splits them on `\n`, and logs how many entries were loaded.
3. **Dispatch.** `run()` splits every account line on `:`, takes field 0 as the email and field 1 as the password, and submits the pair to a 150-worker thread pool.
4. **Proxy selection.** `get_proxy()` picks a random line from the in-memory proxy list, wraps it as `https://host:port`, and requests `https://nordvpn.com/` with a 7.5-second timeout. A failing proxy is discarded and another one is tried; this loop has no retry cap.
5. **Credential request.** The chosen proxy is passed to `requests.post("https://api.nordvpn.com/v1/users/tokens", json={"username": email, "password": password})`.
6. **Classification.** If the response text contains `user_id`, the pair is appended to `checked/valid.txt` and logged as valid. An HTTP 429 response is treated as a banned proxy: the proxy is removed from memory and the account is not written anywhere. Every other response increments the invalid counter and is logged as invalid.

---

## 🗂 Project Structure

```text
Nord-Checker/
├── main.py              # Single-file checker: proxy refresh, thread pool, login POST
├── accounts.txt         # Input: email:password, one pair per line
├── proxies.txt          # Input: host:port HTTP proxies; overwritten on every start
├── checked/
│   └── valid.txt        # Output: appended email:password lines for confirmed logins
├── LICENSE              # GNU General Public License v3.0
└── README.md            # This document
```

`log.log` is created at runtime and is not tracked in the repository.

---

## 📦 Requirements & Installation

| Requirement | Notes |
| :-- | :-- |
| Python 3 | The script uses f-strings; no exact version is pinned in the repository |
| `requests` | Proxy pre-flight request and credential POST |
| `art` | ASCII banner at startup |
| `fake_useragent` | Random User-Agent for the proxy pre-flight request |
| `loguru` | Console and file logging with retention |
| Network access | GitHub raw content, `nordvpn.com`, and `api.nordvpn.com` over HTTPS |

The repository does not ship a `requirements.txt` or `pyproject.toml`. Install the four third-party packages directly:

```bash
git clone https://github.com/4q4r/Nord-Checker.git
cd Nord-Checker
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install requests art fake-useragent loguru
```

On Windows, activate the environment with `.venv\Scripts\activate` instead of `source .venv/bin/activate`.

---

## 🖥 Usage

```bash
python3 main.py
```

### Input: `accounts.txt`

Plain text, one account per line:

```text
<email>:<password>
```

- The parser splits each line on `:` and uses only the first two fields. A password that contains `:` is therefore truncated at the second colon.
- Blank lines are submitted too and produce an error entry in the log; the run continues.
- The file is read once per run. There is no header, CSV quoting, or comment syntax.

### Input: `proxies.txt`

Plain text, one HTTP proxy per line:

```text
<host>:<port>
```

- The list is downloaded fresh at startup and overwrites this file, so manual edits are discarded before checking begins.
- The scheme is hardcoded as `https://` when the proxy dictionary is built, and only the `https` key is populated.
- Any line that cannot serve `GET https://nordvpn.com/` within 7.5 seconds is skipped at check time.

### Output: `checked/valid.txt`

Confirmed logins are appended in the same `email:password` form:

```text
<email>:<password>
```

The directory must already exist; the script opens the file in append mode and does not create `checked/`.

### Runtime behavior

| Behavior | Value |
| :-- | :-- |
| Worker threads | 150 |
| Proxy probe target | `https://nordvpn.com/` |
| Proxy probe timeout | 7.5 seconds |
| Retry per account | None; one POST attempt per submitted account |
| Proxy retry | Unbounded loop over random proxies |
| HTTP 429 | Proxy removed from the in-memory list only; `proxies.txt` is not rewritten |
| Invalid accounts | Counted and logged, not persisted to a file |
| Log file | `log.log`, retention set to `10 days` |
| Process shutdown | No explicit `shutdown()` or `wait()` call; submitted jobs rely on interpreter shutdown |

---

## 🛡 Safety & Limitations

> **Authorized use only.** Use Nord-Checker exclusively with accounts you own or are explicitly permitted to test, and with proxies you are authorized to use. Checking credentials for accounts you do not control may violate the NordVPN Terms of Service and applicable law. The authors provide this code for defensive and educational work on your own assets.

- **Credentials are stored in plaintext.** `accounts.txt`, `checked/valid.txt`, and `log.log` all contain full `email:password` strings. Success log lines include the password. Protect these files, and never add real credentials to a tracked repository file.
- **The repository tracks populated input files.** `accounts.txt` and `proxies.txt` are committed with existing content. Do not append your own credentials to them. Treat any credential that has ever been committed to any repository as exposed and rotate it.
- **Third-party proxies are untrusted.** Public HTTP proxies can observe destination hosts, timing, and traffic volume, and can fail or inject responses. TLS protects the credential payload to `api.nordvpn.com` only when certificate verification succeeds; a misconfigured environment or a hostile proxy can still disrupt the request.
- **The success check is a substring test.** Any response body containing `user_id` is treated as a valid login. The script does not validate the response schema, status code, or token contents.
- **No per-account retry or rate limiting.** Each account gets one POST attempt. Concurrency is fixed at 150 workers, and proxy selection is random, so request pacing is not controlled.
- **Proxy removal is in-memory only.** A proxy that returns HTTP 429 is dropped for the current run but remains in `proxies.txt` until the next startup download. If the in-memory list becomes empty, the proxy loop keeps failing without a termination condition.
- **No resume state.** Re-running the script rechecks every account from the beginning and appends duplicates to `checked/valid.txt`.
- **Platform differences.** The rolling console title is Windows-only. Other platforms receive a terminal clear and the log output.

---

## ⚖️ License

Nord-Checker is distributed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for the full text.

This software is provided without warranty of any kind. You are responsible for how you use it and for complying with the terms of any service it contacts.
