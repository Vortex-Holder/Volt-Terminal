<img width="1919" height="1140" alt="Ekran görüntüsü 2026-12-06 195750" src="https://github.com/user-attachments/assets/7cc0a7c0-9cf0-411b-909a-fe2cccbe064b" />
# Volt Terminal

**Volt Terminal** is a lightweight, standalone console utility developed by **AltsStudio** that brings system management, network and security diagnostics, IP-based messaging, math tools, and built-in AI chat together inside a dedicated **mintty** terminal environment.

Instead of switching between separate command-line tools, diagnostic scripts, and browser tabs, Volt Terminal bundles everyday utilities into a fast, responsive console interface with instant bilingual switching between **Turkish** and **English**.

---

## Overview

Volt Terminal runs inside its own self-contained `mintty` terminal setup (`.volt`), offering a clean and distraction-free command-line workspace. Whether you need to check open ports on a host, inspect SSL certificates, look up DNS or WHOIS records, manage Windows packages via `winget`, send a quick message to another IP address, or ask an AI assistant a question without leaving the keyboard, everything is accessible through straightforward, easy-to-remember commands.

---

## Core Capabilities

### 1. Bilingual Experience
* **Live Language Switching:** Supports both Turkish (`tr`) and English (`eng`) interfaces. You can choose your preferred language at startup or switch on the fly at any point during a session using `lang tr` or `lang eng`.

### 2. Network & Security Diagnostics
Volt Terminal includes a broad set of built-in network inspection and security reconnaissance utilities:
* **Port Scanning:**
  * `quickport [target]` — Scans 27 commonly used TCP ports on a target host.
  * `portrange [target] [start] [end]` — Scans a custom range of TCP ports.
  * `portscan [ip] [port]` — Tests whether a specific TCP port is open on a target IP.
* **Web, HTTP & SSL Inspection:**
  * `banner [site_or_ip]` — Grabs service and server banners from a target host.
  * `headers [site_or_url]` — Fetches and displays HTTP/HTTPS response headers.
  * `sslinfo [domain]` — Inspects SSL/TLS certificate details for a domain.
  * `subdomains [domain]` — Enumerates common subdomains for a target domain.
* **DNS, Routing & Local Network Analysis:**
  * `dns [domain]` — Queries DNS records for a domain.
  * `whois [ip_or_domain]` — Retrieves registration and ownership information for an IP address or domain.
  * `ping [target]` & `tracert [target]` — Tests host reachability and traces packet routes.
  * `net` — Displays local network interface configurations.
  * `mac` — Inspects MAC addresses on the system.
  * `connections` — Lists active network connections and listening ports.
  * `arp` — Displays the local ARP cache table.
  * `wifi` — Lists saved Wi-Fi profiles on the machine.
* **Hashing & Encoding Tools:**
  * `hash [file]` — Calculates the SHA-256 cryptographic hash of a file.
  * `base64 [enc|dec] [text]` — Encodes or decodes Base64 strings.
  * `hex [enc|dec] [text]` — Encodes or decodes hexadecimal strings.

### 3. System, File & Package Management
Everyday Windows administration and file navigation tasks can be handled directly from the prompt:
* **System Inspection:** View hardware, OS, and environment details with `sysinfo`, check the system clock with `time`, inspect available drives with `disks`, check Windows Firewall status with `firewall`, and review background services with `services`.
* **Process Control:** List running processes using `procs` and terminate unresponsive applications with `kill [program.exe]`.
* **File & Clipboard Operations:** Browse directory contents (`list`), navigate folders (`cd [folder]`), copy text directly to the system clipboard (`copy [text]`), and read clipboard contents (`paste`).
* **Package Management:** Search, install, upgrade, and list software packages through Windows Package Manager integration (`winget [search|install|upgrade|list]`).

### 4. Built-In AI Assistant
* **Terminal-Native AI Chat:** Run `ai [message]` to interact with an AI assistant directly inside the console—useful for quick explanations, command syntax help, or troubleshooting without opening a browser.
* **Context Reset:** Clear the current conversation memory anytime using `ai clear`.

### 5. IP-Based Messaging
* **Direct Terminal Messaging:** Discover your public IP address with `myip`, send text messages to another user's IP with `msg send [ip] [message]`, read received messages using `inbox`, and wipe your message history with `inbox clear`.

### 6. Math Utilities
* **Quick Calculations:** Evaluate arithmetic and mathematical expressions (`calc [expression]`), verify primality (`prime [number]`), and compute factorials (`fact [number]`) right inside the shell.

### 7. Visual Extras & Session Controls
* **Matrix Mode:** Launch a classic terminal Matrix character rain animation using `matrix`.
* **Session Management:** Return to the user prompt with `logout` or cleanly close the terminal window with `exit`.

---


### 8. Photos
Here are the photos!
<img width="1919" height="1140" alt="Ekran görüntüsü 2026-12-06 195750" src="https://github.com/user-attachments/assets/8c9e360a-a56e-435e-a621-3aba7decdad4" />
<img width="1919" height="1139" alt="Ekran görüntüsü 2026-12-06 182035" src="https://github.com/user-attachments/assets/5f59cb19-a108-45fc-920b-ac631d9fc270" />
<img width="1919" height="1138" alt="Ekran görüntüsü 2026-12-06 195931" src="https://github.com/user-attachments/assets/76aa1316-69e9-4612-86f8-4f46146f28b3" />
<img width="1919" height="1139" alt="Ekran görüntüsü 2026-12-06 200110" src="https://github.com/user-attachments/assets/b1e16013-050e-4793-85cb-664ca83da20e" />
<img width="1919" height="1139" alt="image" src="https://github.com/user-attachments/assets/0958f6b1-cd2e-49bb-b5ae-dec458515ec4" />
## Command Reference

| Category | Command | Function |
| :--- | :--- | :--- |
| **Language** | `lang [tr\|eng]` | Switch between Turkish and English interfaces |
| **Messaging** | `myip` | Display your current public IP address |
| **Messaging** | `msg send [ip] [message]` | Send a message to a target IP address |
| **Messaging** | `inbox` | View incoming messages |
| **Messaging** | `inbox clear` | Clear all messages from the inbox |
| **System** | `sysinfo` | Show detailed hardware and OS information |
| **Files** | `list` | List files and folders in the current directory |
| **Files** | `cd [folder]` | Change the active working directory |
| **System** | `time` | Display current system date and time |
| **System** | `procs` | List active system processes |
| **System** | `kill [program.exe]` | Terminate a running executable by name |
| **System** | `services` | Display Windows services status |
| **System** | `firewall` | Check Windows Firewall state |
| **System** | `disks` | List storage drives and disk information |
| **System** | `copy [text]` | Copy text to the Windows clipboard |
| **System** | `paste` | Output current clipboard text |
| **Files** | `winget [search\|install\|upgrade\|list]` | Manage Windows packages via `winget` |
| **Math** | `calc [expression]` | Evaluate a mathematical expression |
| **Math** | `prime [number]` | Check if a given number is prime |
| **Math** | `fact [number]` | Calculate the factorial of a number |
| **Network** | `quickport [target]` | Scan 27 common TCP ports |
| **Network** | `portrange [target] [start] [end]` | Scan a custom TCP port range |
| **Network** | `portscan [ip] [port]` | Check a single TCP port on a target IP |
| **Network** | `banner [site_or_ip]` | Grab service banner from a host |
| **Network** | `headers [site_or_url]` | Inspect HTTP/HTTPS response headers |
| **Network** | `sslinfo [domain]` | View SSL certificate details |
| **Network** | `subdomains [domain]` | Enumerate common subdomains |
| **Network** | `net` | View local network configuration |
| **Network** | `mac` | Display network adapter MAC addresses |
| **Network** | `ping [target]` | Send ICMP echo requests to a target |
| **Network** | `tracert [target]` | Trace network route to a target |
| **Network** | `dns [domain]` | Query DNS records |
| **Network** | `whois [ip_or_domain]` | Look up WHOIS registration details |
| **Network** | `connections` | Show active network connections |
| **Network** | `arp` | Display the ARP table |
| **Network** | `wifi` | List saved Wi-Fi profiles |
| **Security** | `hash [file]` | Compute SHA-256 hash of a file |
| **Security** | `base64 [enc\|dec] [text]` | Encode or decode Base64 text |
| **Security** | `hex [enc\|dec] [text]` | Encode or decode Hex text |
| **AI Assistant** | `ai [message]` | Send a prompt to the built-in AI assistant |
| **AI Assistant** | `ai clear` | Reset the AI conversation session |
| **Extras** | `matrix` | Run the terminal Matrix animation |
| **Session** | `logout` | Return to the user prompt |
| **Session** | `exit` | Close Volt Terminal |

---

## Credits

Developed by **AltsStudio**.
