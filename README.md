# crlf-X v3.0 "Payload Tsunami"
![crfx preview](clrfx.jpg)

<p align="center">
  <strong>Ultimate CRLF Injection Scanner – Cyberpunk Neon Edition</strong><br>
  <em>"Every header is a weapon. Every injection is a wave." – Mr.X</em>
</p>

## Introduction
crlf-X v3.0 is a high-performance CRLF (Carriage Return Line Feed) injection scanner designed for security researchers and bug bounty hunters. It injects specially crafted payloads into various parts of an HTTP request to detect vulnerabilities such as HTTP response splitting, header injection, cookie injection, and body splitting. With **100+ built-in payloads**, multi-vector injection, multi-threading, and optional HTTP/2 support, crlf-X runs smoothly on **Termux (Android)**, Linux, Windows, and Kali Linux—**no root required**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/crlf-X.git
$ cd crlf-X
$ python install.py
```

## Run manually
```bash
$ python3 crlfx.py
```

## Features
- **100+ Built-in Payloads** – Basic CRLF, Unicode overlong, double/triple encoding, tab/space/null byte bypass, and more.
- **Multi-Vector Injection** – Query string, URL path, POST form/JSON body, HTTP headers (User-Agent, Referer, X-Forwarded-For, etc.), and cookies.
- **Automatic Payload Variations** – Encoding mutations to bypass basic filters.
- **Out-of-Band (OOB) Detection** – Verify blind CRLF using a callback domain (e.g., Burp Collaborator).
- **Multi-Threaded Scanning** – Configurable threads and timeout.
- **HTTP/2 Support** – Optional via the `httpx` library.
- **Output Reports** – Save results in JSON or HTML format.
- **Command-Line & Interactive Modes** – Use flags or an interactive menu.
- **Cyberpunk UI** – Neon colors, loading animations, and full-width dividers.
- **Termux Optimized** – Works flawlessly on Android without root.

## Menu Options (Interactive Mode)
| #  | Option | Description |
|----|--------|-------------|
| 1  | Scan Single URL | Scan one target interactively |
| 2  | Scan from File | Scan multiple URLs from a file |
| 3  | About crlf-X | Display detailed information about the tool |
| 4  | Help (Usage & Options) | Show usage guide and command-line options |
| 5  | Exit | Quit the program |

## Injection Modes
| Mode | Description |
|------|-------------|
| `query` | Inject payload into query string parameters |
| `path` | Inject payload into URL path |
| `form` | Inject payload into POST form body |
| `json` | Inject payload into POST JSON body |
| `cookie` | Inject payload into Cookie header |
| `header:User-Agent` | Inject payload into User-Agent header |
| `header:Referer` | Inject payload into Referer header |
| `header:X-Forwarded-For` | Inject payload into X-Forwarded-For header |
| `header:X-Real-IP` | Inject payload into X-Real-IP header |
| `header:X-Host` | Inject payload into X-Host header |
| `header:X-Forwarded-Host` | Inject payload into X-Forwarded-Host header |

## Usage (Command-Line Mode)
```bash
$ python3 crlfx.py [OPTIONS]
```

### Options
| Flag | Description |
|------|-------------|
| `-u, --url <URL>` | Scan a single target URL |
| `-f, --file <FILE>` | Scan multiple URLs from a file (one per line) |
| `-p, --payloads <FILE>` | Custom payload file (appended to built-in list) |
| `-t, --threads <N>` | Number of concurrent threads (default: 15) |
| `-v, --verbose` | Display every request (not just vulnerable) |
| `--timeout <SECONDS>` | HTTP request timeout (default: 8) |
| `--oob-domain <DOMAIN>` | Callback domain for blind OOB detection |
| `--http2` | Enable HTTP/2 support (requires `httpx`) |
| `--allow-redirects` | Follow HTTP redirects |
| `-m, --mode <MODE>` | Injection mode (can be repeated) |
| `-o, --output <FILE>` | Save results to file (JSON/HTML) |
| `--about` | Display detailed about information |
| `-h, --help` | Show help message |

### Examples
```bash
# Basic scan with default modes (query, path, User-Agent)
python3 crlfx.py -u "http://testphp.vulnweb.com/listproducts.php?cat=1" -v

# Mass scan from file, all injection modes
python3 crlfx.py -f targets.txt -t 30 -m query -m path -m form -m json -m cookie -m header:Referer -v

# OOB blind detection
python3 crlfx.py -f urls.txt --oob-domain abc123.burpcollaborator.net

# HTTP/2 scan with HTML report
python3 crlfx.py -f urls.txt --http2 -o report.html

# Custom payloads (appended to built-in list)
python3 crlfx.py -f targets.txt -p my_payloads.txt
```

## Instructions
1. **Install** the tool using the commands above.
2. **Run** `python3 crlfx.py` for interactive mode, or use command-line flags.
3. **For interactive mode:** select an option, provide target(s), set threads/timeout, choose injection modes, and start scanning.
4. **For command-line mode:** specify `-u` or `-f`, optionally add `-m`, `--oob-domain`, `--http2`, `-o`, etc.
5. **Review results** – Vulnerable instances are displayed in green, with detailed findings.
6. **Save reports** – Use `-o results.json` or `-o report.html` to export.

## Observation
This tool is intended for **educational and authorized security testing purposes only**. Unauthorized scanning of systems you do not own or have explicit permission to test is illegal. The author assumes no responsibility for misuse or damage caused by this tool.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-crlf%20X-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>