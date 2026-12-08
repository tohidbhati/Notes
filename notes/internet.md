# The Internet: Detailed Notes
*For Cybersecurity and Web Development*

## Table of Contents
1. [Internet Fundamentals](#1-internet-fundamentals)
2. [Networking Models: OSI and TCP/IP](#2-networking-models-osi-and-tcpip)
3. [IP Addressing](#3-ip-addressing)
4. [DNS in Depth](#4-dns-in-depth)
5. [HTTP and HTTPS in Depth](#5-http-and-https-in-depth)
6. [Web Development View](#6-web-development-view)
7. [Cybersecurity Fundamentals](#7-cybersecurity-fundamentals)
8. [Network and Internet Attacks](#8-network-and-internet-attacks)
9. [Web Application Security (OWASP)](#9-web-application-security-owasp)
10. [Cryptography Basics](#10-cryptography-basics)
11. [Secure Web Development Checklist](#11-secure-web-development-checklist)
12. [Tools of the Trade](#12-tools-of-the-trade)
13. [Cheat Sheet](#13-cheat-sheet)
14. [Practice Questions with Answers](#14-practice-questions-with-answers)

---

## 1. Internet Fundamentals

### What is the Internet?
A global **network of networks**: millions of private, public, academic, business and government networks linked together. They communicate using standard rules called **protocols**.

### Internet vs Web
| | Internet | World Wide Web |
|---|---|---|
| What | Physical + logical infrastructure | A service running on the Internet |
| Includes | Cables, routers, servers, protocols | Websites, browsers, HTTP, URLs |
| Other services on it | Email, FTP, VoIP, online games, SSH | Only web pages and web apps |

### Brief History
- **1960s:** ARPANET (US research network) is the ancestor of the Internet.
- **1983:** TCP/IP adopted as the standard, often seen as the "birth" of the Internet.
- **1989-91:** Tim Berners-Lee invents the Web (HTML, HTTP, URL).
- **1990s onward:** Browsers, search engines, e-commerce, social media.
- **Today:** Mobile, cloud, IoT, AI-driven services.

### Physical Structure
- **Backbone:** High-capacity fiber links (including undersea cables) run by Tier-1 providers.
- **ISPs:** Tier 1 (global), Tier 2 (regional), Tier 3 (local, sell to you).
- **IXP (Internet Exchange Point):** Place where networks swap traffic directly.
- **Data centers:** Buildings full of servers hosting websites and cloud services.
- **Last mile:** Final link to your home (fiber, cable, DSL, 4G/5G, Wi-Fi).

### Packet Switching
Data is split into **packets**, each containing:
- **Header:** source IP, destination IP, sequence number, protocol info.
- **Payload:** a piece of the actual data.
- **Trailer/checksum:** error checking.

Packets may take different routes and arrive out of order. The receiver reassembles them, and lost packets are re-sent (in TCP).

### Key Components
| Component | Role |
|---|---|
| **Client** | Requests resources (browser, app) |
| **Server** | Provides resources |
| **Router** | Forwards packets between networks (Layer 3) |
| **Switch** | Connects devices inside one network (Layer 2) |
| **Modem** | Converts signals between your network and the ISP |
| **Gateway** | Entry/exit point between networks |
| **Load balancer** | Spreads traffic across multiple servers |
| **Proxy** | Intermediary that forwards requests |

---

## 2. Networking Models: OSI and TCP/IP

### OSI Model (7 Layers)
*Memory trick: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way (Physical to Application)*

| # | Layer | What it does | Examples | Security note |
|---|---|---|---|---|
| 7 | **Application** | User-facing network services | HTTP, DNS, SMTP, FTP | XSS, SQLi, phishing |
| 6 | **Presentation** | Formatting, encryption, compression | TLS/SSL, JPEG, JSON | Weak encryption |
| 5 | **Session** | Opens, manages, closes sessions | NetBIOS, RPC | Session hijacking |
| 4 | **Transport** | End-to-end delivery, ports | TCP, UDP | SYN flood, port scans |
| 3 | **Network** | Addressing and routing | IP, ICMP, routers | IP spoofing, ping floods |
| 2 | **Data Link** | Local delivery using MAC addresses | Ethernet, Wi-Fi, switches | ARP spoofing, MAC flooding |
| 1 | **Physical** | Bits over cable/radio | Cables, hubs, radio | Wire tapping, cable cutting |

### TCP/IP Model (4 Layers)
| TCP/IP Layer | Matches OSI | Examples |
|---|---|---|
| **Application** | 5, 6, 7 | HTTP, HTTPS, DNS, FTP, SMTP |
| **Transport** | 4 | TCP, UDP |
| **Internet** | 3 | IP, ICMP |
| **Network Access (Link)** | 1, 2 | Ethernet, Wi-Fi |

### TCP vs UDP
| | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Guaranteed, ordered delivery | No guarantee |
| Speed | Slower (overhead) | Faster |
| Use cases | Web, email, file transfer | Streaming, gaming, DNS queries, VoIP |

### TCP Three-Way Handshake
```
Client                    Server
  |------- SYN ------------>|     "I want to connect"
  |<------ SYN-ACK ---------|     "OK, I'm ready"
  |------- ACK ------------>|     "Great, connected"
```
*Security link:* A **SYN flood** attack sends many SYNs and never completes the handshake, exhausting the server.

### Encapsulation
Data gains a header at each layer on the way down (Application, Transport, Internet, Link) and loses them on the way up at the receiver.

---

## 3. IP Addressing

### IPv4 vs IPv6
| | IPv4 | IPv6 |
|---|---|---|
| Size | 32-bit | 128-bit |
| Example | `192.168.1.10` | `2001:db8::1` |
| Total addresses | About 4.3 billion | Practically unlimited |
| Why it matters | Running out of addresses | Solves the shortage; built for modern needs |

### Public vs Private IPs
**Private ranges (not routable on the Internet):**
- `10.0.0.0` to `10.255.255.255`
- `172.16.0.0` to `172.31.255.255`
- `192.168.0.0` to `192.168.255.255`

**Special addresses:**
- `127.0.0.1` is **localhost** (your own machine).
- `0.0.0.0` means "all/any address".

### NAT (Network Address Translation)
Your router lets many private devices share **one public IP**. It keeps a table mapping internal address/port to the public address/port. This also acts as a basic shield, since outsiders can't directly start connections to private devices.

### DHCP
Automatically gives devices an IP address, subnet mask, gateway and DNS server when they join a network.

### Subnetting (Basics)
- A **subnet mask** (e.g., `255.255.255.0` or `/24`) splits an address into a **network part** and a **host part**.
- `/24` means 24 bits for network, leaving 8 bits for hosts (254 usable addresses).
- Purpose: organize networks, improve performance, and isolate segments for security.

### MAC Address
A hardware address (e.g., `00:1A:2B:3C:4D:5E`) used on the **local** network (Layer 2). IPs identify you across the Internet; MACs identify you on your local link.

### Ports
A port identifies **which service** on a device. Range 0-65535.
- **Well-known:** 0-1023 (80, 443, 22...)
- **Registered:** 1024-49151
- **Dynamic/ephemeral:** 49152-65535

| Port | Service | Port | Service |
|---|---|---|---|
| 20/21 | FTP | 80 | HTTP |
| 22 | SSH/SFTP | 110 | POP3 |
| 23 | Telnet (insecure) | 143 | IMAP |
| 25 | SMTP | 443 | HTTPS |
| 53 | DNS | 3306 | MySQL |
| 67/68 | DHCP | 3389 | RDP |
| 5432 | PostgreSQL | 27017 | MongoDB |

---

## 4. DNS in Depth

### What is DNS?
The **Domain Name System** translates human-friendly names (`example.com`) into IP addresses. Without it, you'd need to memorize numbers.

### Domain Structure
```
www.blog.example.com.
 |    |     |     |
 |    |     |     +-- TLD (top-level domain: .com, .org, .in)
 |    |     +-------- Second-level domain (example)
 |    +-------------- Subdomain (blog)
 +------------------- Subdomain (www)
```

### DNS Resolution Steps
1. Browser checks its **cache**, then the OS cache / hosts file.
2. Query goes to the **recursive resolver** (usually your ISP, or 8.8.8.8 / 1.1.1.1).
3. If not cached, resolver asks a **root server** ("who handles .com?").
4. Root points to the **TLD server** (.com).
5. TLD points to the domain's **authoritative name server**.
6. Authoritative server returns the **IP address**.
7. Resolver caches the answer (for the TTL) and returns it to you.

### Common DNS Record Types
| Record | Purpose | Example |
|---|---|---|
| **A** | Domain to IPv4 | `example.com -> 93.184.216.34` |
| **AAAA** | Domain to IPv6 | `example.com -> 2606:2800::1` |
| **CNAME** | Alias to another domain | `www -> example.com` |
| **MX** | Mail server | `mail.example.com` |
| **TXT** | Free text (SPF, DKIM, verification) | `v=spf1 ...` |
| **NS** | Authoritative name servers | `ns1.host.com` |
| **PTR** | IP to domain (reverse lookup) | |
| **SOA** | Zone administrative info | |

### Key Terms
- **TTL (Time To Live):** How long an answer may be cached.
- **Registrar:** Company where you buy a domain (GoDaddy, Namecheap...).
- **Registry:** Organization managing a TLD.
- **ICANN:** Body coordinating domain names and IP allocation globally.

### DNS Security
| Threat | Description | Defense |
|---|---|---|
| **DNS spoofing / cache poisoning** | Fake answers inserted into a cache | DNSSEC, trusted resolvers |
| **DNS hijacking** | Attacker changes your DNS settings or registrar account | MFA on registrar, registry lock |
| **DNS tunneling** | Data smuggled out inside DNS queries | DNS monitoring |
| **DDoS on DNS** | Overwhelming DNS servers | Anycast, redundancy |
| **Typosquatting** | Look-alike domains (`gooogle.com`) | User awareness, monitoring |

Modern privacy options: **DNS over HTTPS (DoH)** and **DNS over TLS (DoT)** encrypt DNS queries.

---

## 5. HTTP and HTTPS in Depth

### HTTP Basics
- **Stateless:** each request is independent; the server doesn't remember previous ones (cookies/sessions add memory).
- **Text-based request/response** between client and server.

### Anatomy of a Request
```
GET /products?id=5 HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: session=abc123
```
(Method, path, version, then headers, then an optional body.)

### Anatomy of a Response
```
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: session=abc123; HttpOnly; Secure
Cache-Control: max-age=3600

<html> ... </html>
```

### Methods
| Method | Purpose | Safe? | Idempotent? |
|---|---|---|---|
| GET | Read data | Yes | Yes |
| POST | Create / submit data | No | No |
| PUT | Replace a resource | No | Yes |
| PATCH | Partially update | No | No (usually) |
| DELETE | Remove a resource | No | Yes |
| HEAD | Headers only | Yes | Yes |
| OPTIONS | Ask what's allowed (used in CORS) | Yes | Yes |

*Idempotent = repeating it gives the same result.*

### Status Code Families
| Range | Meaning | Examples |
|---|---|---|
| **1xx** | Informational | 101 Switching Protocols |
| **2xx** | Success | 200 OK, 201 Created, 204 No Content |
| **3xx** | Redirection | 301 Moved Permanently, 302 Found, 304 Not Modified |
| **4xx** | Client error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests |
| **5xx** | Server error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

### Important Headers
| Header | Direction | Purpose |
|---|---|---|
| `Host` | Request | Which site is requested |
| `User-Agent` | Request | Client identity |
| `Authorization` | Request | Credentials/token |
| `Cookie` | Request | Sends stored cookies |
| `Content-Type` | Both | Format of body (`application/json`) |
| `Accept` | Request | Formats the client can handle |
| `Set-Cookie` | Response | Stores a cookie |
| `Cache-Control` | Response | Caching rules |
| `Location` | Response | Redirect target |
| `Referer` | Request | Previous page URL |

### HTTP Versions
| Version | Key idea |
|---|---|
| **HTTP/1.1** | Persistent connections; text-based |
| **HTTP/2** | Multiplexing (many requests over one connection), header compression |
| **HTTP/3** | Runs over QUIC (UDP), faster connection setup, better on unreliable networks |

### HTTPS and TLS
**HTTPS = HTTP + TLS encryption.** It gives you:
1. **Encryption:** nobody can read the traffic.
2. **Authentication:** you're talking to the real site (via certificate).
3. **Integrity:** data isn't modified in transit.

**Simplified TLS handshake:**
1. Client says hello and lists supported cipher suites.
2. Server replies with its **certificate** (contains its public key, signed by a trusted CA).
3. Client verifies the certificate (trusted CA? valid dates? matching domain?).
4. Both agree on a shared **session key** (using key exchange).
5. All further data is encrypted with the fast **symmetric** session key.

**Certificate Authority (CA):** A trusted organization that issues and signs certificates (e.g., Let's Encrypt, DigiCert).

### Cookies, Sessions and Tokens
| Method | Where stored | Notes |
|---|---|---|
| **Cookie** | Browser | Small data sent with each request |
| **Session** | Server (ID in a cookie) | Server remembers the user |
| **JWT (JSON Web Token)** | Client | Signed token holding user info; stateless |
| **localStorage / sessionStorage** | Browser | Accessible to JavaScript (risk if XSS exists) |

**Secure cookie flags:**
- `HttpOnly`: JavaScript can't read it (limits XSS theft).
- `Secure`: sent only over HTTPS.
- `SameSite`: limits cross-site sending (helps stop CSRF).

### CORS and Same-Origin Policy
- **Origin** = protocol + domain + port.
- **Same-Origin Policy:** Browsers stop a page from reading data from a *different* origin by default.
- **CORS (Cross-Origin Resource Sharing):** A server uses headers (`Access-Control-Allow-Origin`) to allow chosen other origins. Misconfiguring it (e.g., allowing `*` with credentials) is a security risk.

---

## 6. Web Development View

### Frontend vs Backend vs Full Stack
| Area | Handles | Typical tech |
|---|---|---|
| **Frontend** | UI, user interaction | HTML, CSS, JavaScript, React, Vue, Angular |
| **Backend** | Logic, auth, data processing | Node.js, Python (Django/Flask), Java, PHP, Go, .NET |
| **Database** | Storing data | MySQL, PostgreSQL, MongoDB, Redis |
| **Full stack** | All of the above | |

### The Three Core Languages
- **HTML:** structure (headings, forms, links).
- **CSS:** presentation (colors, layout, responsive design).
- **JavaScript:** behavior (events, API calls, dynamic updates).

### How a Browser Renders a Page
1. Parse HTML to build the **DOM** (Document Object Model).
2. Parse CSS to build the **CSSOM**.
3. Combine into the **render tree**.
4. **Layout:** compute sizes and positions.
5. **Paint:** draw pixels on screen.
6. JavaScript can modify the DOM at any time, causing re-layout/re-paint.

### Static vs Dynamic Websites
| | Static | Dynamic |
|---|---|---|
| Content | Fixed files | Generated per request |
| Speed | Very fast | Depends on backend |
| Examples | Portfolio, docs | Social media, e-commerce |

### Rendering Approaches
- **CSR (Client-Side Rendering):** Browser builds the page with JS (React SPA).
- **SSR (Server-Side Rendering):** Server sends ready HTML (Next.js, PHP).
- **SSG (Static Site Generation):** Pages are pre-built at build time.

### APIs and REST
- **API:** A contract for programs to talk to each other.
- **REST principles:** Resources identified by URLs, use of standard HTTP methods, stateless, JSON responses.

```
GET    /api/users        -> list users
GET    /api/users/5      -> get user 5
POST   /api/users        -> create a user
PUT    /api/users/5      -> update user 5
DELETE /api/users/5      -> delete user 5
```
Other styles: **GraphQL** (client picks exact fields), **WebSockets** (two-way real-time connection, e.g., chat).

### Hosting and Deployment
- **Shared hosting:** cheap, many sites on one server.
- **VPS:** your own virtual server.
- **Cloud (AWS, Azure, GCP):** scalable, pay-as-you-go.
- **Static hosting / JAMstack:** Netlify, Vercel, GitHub Pages.
- **Containers (Docker):** package app + dependencies to run anywhere.

### Web Servers and Reverse Proxies
- **Web server** (Nginx, Apache): serves files and handles HTTP.
- **Reverse proxy:** sits in front of your app servers; handles TLS, caching, load balancing, and hides internal servers.

### Performance Concepts
| Technique | What it does |
|---|---|
| **CDN** | Serves files from servers near the user |
| **Caching** | Reuse downloaded resources (browser, server, CDN) |
| **Minification** | Remove whitespace/comments from CSS/JS |
| **Compression** | Gzip/Brotli reduce file size |
| **Lazy loading** | Load images/content only when needed |
| **Image optimization** | WebP/AVIF, correct sizes |
| **HTTP/2 or 3** | Faster delivery of many resources |

### Other Essentials
- **Responsive design:** media queries, flexbox, grid.
- **Accessibility (a11y):** semantic HTML, alt text, keyboard navigation.
- **SEO basics:** meaningful titles, headings, fast loading, mobile-friendly.
- **Version control:** Git and GitHub.
- **Browser DevTools (F12):** Elements, Console, Network, Application (cookies/storage), Performance.

---

## 7. Cybersecurity Fundamentals

### The CIA Triad
| Principle | Meaning | Example threat | Example control |
|---|---|---|---|
| **Confidentiality** | Only authorized access | Data breach | Encryption, access control |
| **Integrity** | Data stays accurate/unaltered | Tampering | Hashing, digital signatures |
| **Availability** | Systems usable when needed | DDoS, ransomware | Redundancy, backups |

### AAA and Related Ideas
- **Authentication:** Who are you? (password, biometrics, token)
- **Authorization:** What are you allowed to do? (roles, permissions)
- **Accounting/Auditing:** What did you do? (logs)
- **Non-repudiation:** You can't deny an action (digital signatures, logs).

### Authentication Factors
1. **Something you know:** password, PIN.
2. **Something you have:** phone, hardware key.
3. **Something you are:** fingerprint, face.

**MFA** combines two or more different factors.

### Core Security Principles
- **Least privilege:** Give only the minimum access needed.
- **Defense in depth:** Multiple layers of protection.
- **Zero trust:** Never trust by default, always verify.
- **Fail secure:** On failure, deny access rather than allow.
- **Security by design:** Build security in from the start.
- **Separation of duties:** No single person controls everything.

### Key Terms
| Term | Meaning |
|---|---|
| **Vulnerability** | A weakness |
| **Threat** | Something that could exploit it |
| **Exploit** | Tool/method that uses a vulnerability |
| **Risk** | Likelihood x impact |
| **Zero-day** | Unknown, unpatched vulnerability |
| **Payload** | The harmful action delivered by an exploit |
| **Attack surface** | All the points an attacker could target |
| **CVE** | Public ID for a known vulnerability |
| **CVSS** | Score rating a vulnerability's severity |

### Defensive Technologies
| Tool | Function |
|---|---|
| **Firewall** | Allows/blocks traffic by rules (network or host-based) |
| **WAF (Web Application Firewall)** | Filters malicious web requests (SQLi, XSS) |
| **IDS** | Detects suspicious activity and alerts |
| **IPS** | Detects and blocks it |
| **VPN** | Encrypted tunnel over a public network |
| **Antivirus / EDR** | Detects/responds to malware on endpoints |
| **SIEM** | Collects and analyzes logs from many sources |
| **DMZ** | Separate network zone for public-facing servers |
| **Network segmentation** | Splitting networks to limit damage |
| **Honeypot** | Decoy system to lure and study attackers |

### Types of Hackers
- **White hat:** Ethical, authorized.
- **Black hat:** Malicious, illegal.
- **Grey hat:** In between.
- **Script kiddie:** Uses ready-made tools with little skill.
- **Hacktivist:** Hacks for a political/social cause.
- **Nation-state / APT:** Well-funded, long-term targeted attackers.
- **Insider:** Employee or contractor misusing access.

### Attack Lifecycle (Cyber Kill Chain, Simplified)
1. **Reconnaissance:** gather info on target.
2. **Weaponization:** prepare an exploit/malware.
3. **Delivery:** send it (email, website, USB).
4. **Exploitation:** trigger the vulnerability.
5. **Installation:** plant malware/backdoor.
6. **Command & Control:** remote access to the system.
7. **Actions on objectives:** steal data, encrypt files, etc.

---

## 8. Network and Internet Attacks

| Attack | How it works | Main defenses |
|---|---|---|
| **Phishing** | Fake emails/sites steal credentials. Variants: spear phishing (targeted), whaling (executives), smishing (SMS), vishing (voice) | Awareness training, email filtering, MFA |
| **Malware** | Virus (needs host file), worm (self-spreads), trojan (disguised), spyware, adware, rootkit, keylogger, botnet agent | Antivirus/EDR, updates, least privilege |
| **Ransomware** | Encrypts files, demands payment | Offline backups, patching, email filtering |
| **DoS / DDoS** | Overwhelms a service with traffic; DDoS uses many machines (botnet) | CDN/DDoS protection, rate limiting, redundancy |
| **Man-in-the-Middle** | Intercepts or alters communication between two parties | HTTPS/TLS, certificate checks, VPN |
| **ARP spoofing** | Fakes MAC/IP mapping on a local network | Dynamic ARP inspection, segmentation |
| **DNS spoofing** | Returns fake DNS answers | DNSSEC, trusted resolvers |
| **Session hijacking** | Steals a session ID/cookie | HTTPS, HttpOnly/Secure cookies, session timeouts |
| **Packet sniffing** | Captures unencrypted traffic (e.g., Wireshark on open Wi-Fi) | Encryption everywhere |
| **Port scanning** | Probes for open ports/services (e.g., Nmap) | Firewalls, close unused ports |
| **Brute force** | Tries many passwords | Lockouts, rate limiting, MFA |
| **Credential stuffing** | Reuses leaked passwords on other sites | Unique passwords, MFA |
| **Password spraying** | Tries a few common passwords across many accounts | Monitoring, MFA |
| **Social engineering** | Manipulates people (pretexting, baiting, tailgating) | Training, verification procedures |
| **Evil twin / rogue Wi-Fi** | Fake hotspot imitates a real one | Avoid unknown Wi-Fi, use VPN |
| **Supply chain attack** | Compromises a trusted vendor/library | Dependency scanning, vetting vendors |
| **Cryptojacking** | Hijacks your computing power to mine crypto | Monitoring, ad/script blocking |

---

## 9. Web Application Security (OWASP)

**OWASP** (Open Worldwide Application Security Project) publishes the **Top 10** most critical web app risks. The list is revised periodically, so check owasp.org for the latest edition. Core categories include:

### Major Risk Categories
| Category | Meaning |
|---|---|
| **Broken Access Control** | Users can do/see things they shouldn't |
| **Cryptographic Failures** | Weak or missing encryption of sensitive data |
| **Injection** | Untrusted input is run as code/commands (SQLi, command injection) |
| **Insecure Design** | Security flaws in the design itself |
| **Security Misconfiguration** | Default passwords, open ports, verbose errors |
| **Vulnerable and Outdated Components** | Using libraries with known flaws |
| **Identification and Authentication Failures** | Weak login, session handling |
| **Software and Data Integrity Failures** | Unverified updates, insecure pipelines |
| **Security Logging and Monitoring Failures** | Attacks go unnoticed |
| **SSRF (Server-Side Request Forgery)** | Server tricked into making requests to internal resources |

### Key Attacks Explained

#### SQL Injection (SQLi)
**Idea:** Input is placed directly into a database query, letting the attacker change the query.

Vulnerable code idea:
```
query = "SELECT * FROM users WHERE name = '" + input + "'"
```
Attacker enters: `' OR '1'='1` which makes the condition always true and bypasses login.

**Prevention:**
- **Parameterized queries / prepared statements** (the main fix).
- ORM frameworks used correctly.
- Input validation and least-privilege database accounts.

#### Cross-Site Scripting (XSS)
**Idea:** Attacker's JavaScript runs in a victim's browser inside your site.

| Type | Description |
|---|---|
| **Stored** | Malicious script saved on the server (e.g., a comment) and shown to everyone |
| **Reflected** | Script in a URL/request is echoed back immediately |
| **DOM-based** | Client-side JS writes untrusted data into the page |

**Impact:** steal cookies, hijack sessions, deface pages, redirect users.
**Prevention:** escape/encode output, sanitize HTML, use **Content Security Policy (CSP)**, `HttpOnly` cookies, avoid `innerHTML` with untrusted data.

#### Cross-Site Request Forgery (CSRF)
**Idea:** While you're logged in to a site, a malicious page makes your browser send an unwanted request (e.g., transfer money) using your cookies.
**Prevention:** CSRF tokens, `SameSite` cookies, re-authentication for sensitive actions.

#### Broken Access Control / IDOR
**IDOR (Insecure Direct Object Reference):** Changing `/invoice?id=100` to `id=101` shows someone else's data.
**Prevention:** Check authorization on the server for every request; never trust IDs from the client.

#### Command Injection
User input reaches a system shell command. **Prevention:** avoid shell calls, use safe APIs, validate input strictly.

#### Path Traversal
Input like `../../etc/passwd` reads files outside the intended folder. **Prevention:** validate paths, use allowlists.

#### SSRF
Attacker makes the server fetch internal URLs (e.g., cloud metadata). **Prevention:** allowlist destinations, block internal IP ranges.

#### Clickjacking
Your site is hidden in a transparent frame, tricking users into clicking. **Prevention:** `X-Frame-Options` or CSP `frame-ancestors`.

#### File Upload Attacks
Uploading a malicious script. **Prevention:** check file type/content, rename files, store outside web root, never execute uploads.

### Important Security Headers
| Header | Purpose |
|---|---|
| `Strict-Transport-Security` (HSTS) | Forces browsers to use HTTPS |
| `Content-Security-Policy` (CSP) | Controls which scripts/resources may load (stops XSS) |
| `X-Content-Type-Options: nosniff` | Stops MIME-type guessing |
| `X-Frame-Options` / `frame-ancestors` | Prevents clickjacking |
| `Referrer-Policy` | Controls referrer info leakage |
| `Permissions-Policy` | Restricts browser features (camera, geolocation) |

### Authentication and Session Best Practices
- Hash passwords with **bcrypt, scrypt or Argon2** (with salt), never store plain text or fast hashes like MD5/SHA-1.
- Enforce strong passwords and offer MFA.
- Rate-limit and lock out repeated failed logins.
- Regenerate session ID after login; expire sessions; invalidate on logout.
- Use secure password reset flows (short-lived, single-use tokens).
- Don't reveal whether a username exists in error messages.

### API Security
- Authenticate (API keys, OAuth 2.0, JWT) and authorize every endpoint.
- Rate limit and validate all input.
- Don't expose more data than needed.
- Use HTTPS only; never put secrets in URLs or frontend code.

---

## 10. Cryptography Basics

### Types
| Type | Keys | Speed | Use | Examples |
|---|---|---|---|---|
| **Symmetric** | One shared secret key | Fast | Encrypting bulk data | AES, ChaCha20 |
| **Asymmetric** | Public + private key pair | Slower | Key exchange, signatures | RSA, ECC |
| **Hashing** | No key; one-way | Fast | Integrity, password storage | SHA-256, bcrypt, Argon2 |

### Concepts
- **Encryption** is reversible with a key; **hashing** is not reversible.
- **Salt:** random data added before hashing so identical passwords give different hashes.
- **Digital signature:** Sender signs with a private key; anyone verifies with the public key (proves origin and integrity).
- **Public Key Infrastructure (PKI):** System of CAs and certificates that establishes trust.
- **End-to-end encryption:** Only the communicating users can read messages, not even the service provider.
- **Encoding is not encryption:** Base64 can be decoded by anyone.
- **Encryption at rest vs in transit:** protect stored data and moving data respectively.

---

## 11. Secure Web Development Checklist

### Input and Output
- [ ] Validate input on the server (client-side checks are only for convenience).
- [ ] Use parameterized queries for all database access.
- [ ] Encode/escape output based on context (HTML, JS, URL).
- [ ] Limit upload size and types.

### Authentication and Sessions
- [ ] Hash passwords with a modern algorithm.
- [ ] Support MFA.
- [ ] Use `HttpOnly`, `Secure`, `SameSite` cookies.
- [ ] Add CSRF protection to state-changing requests.

### Transport and Headers
- [ ] HTTPS everywhere, with HSTS.
- [ ] Set CSP and other security headers.
- [ ] Configure CORS narrowly.

### Data and Secrets
- [ ] Encrypt sensitive data at rest.
- [ ] Keep secrets in environment variables or a vault, never in Git or frontend code.
- [ ] Collect and keep only the data you need.

### Maintenance and Operations
- [ ] Update frameworks and dependencies regularly; scan for vulnerabilities.
- [ ] Hide stack traces; log errors privately.
- [ ] Log security events and monitor them.
- [ ] Back up data and test restores.
- [ ] Apply least privilege to servers, databases and API keys.
- [ ] Run security tests (code review, scanners, penetration tests) before launch.

### Common Mistakes to Avoid
- Trusting data from the client (hidden fields, cookies, headers).
- Leaving debug mode or default credentials on in production.
- Rolling your own cryptography.
- Committing `.env` files or API keys to public repos.
- Using outdated plugins/libraries.

---

## 12. Tools of the Trade

### For Web Developers
| Tool | Use |
|---|---|
| Browser **DevTools** | Inspect DOM, network, cookies, performance |
| **Postman / curl** | Test APIs and HTTP requests |
| **Git / GitHub** | Version control |
| **VS Code** | Code editor |
| **Lighthouse** | Audit speed, SEO, accessibility |
| **Docker** | Containerize applications |

### For Cybersecurity
| Tool | Use |
|---|---|
| **Wireshark** | Capture and analyze network packets |
| **Nmap** | Scan hosts and open ports |
| **Burp Suite / OWASP ZAP** | Test web apps (intercept and modify requests) |
| **Metasploit** | Exploitation framework for authorized testing |
| **Nessus / OpenVAS** | Vulnerability scanning |
| **Kali Linux** | Distro packed with security tools |
| **John the Ripper / Hashcat** | Password auditing |
| **Have I Been Pwned** | Check if an account appeared in a breach |

### Handy Commands
```bash
ping example.com          # Test connectivity
nslookup example.com      # Query DNS
dig example.com           # Detailed DNS lookup
traceroute example.com    # Show the path packets take (tracert on Windows)
curl -I https://example.com   # View HTTP response headers
netstat -an               # Show connections and listening ports
ipconfig / ifconfig       # Show IP configuration
```
> **Legal note:** Only scan, test or attack systems you own or have **written permission** to test. Unauthorized testing is illegal.

---

## 13. Cheat Sheet

**Networking**
- Internet = network of networks; Web = service on top.
- IP = address; DNS = name to IP; ports = services; NAT = share one public IP.
- TCP = reliable; UDP = fast. Handshake: SYN, SYN-ACK, ACK.
- OSI 7 layers: Physical, Data Link, Network, Transport, Session, Presentation, Application.

**Web**
- HTTP is stateless; cookies/sessions/JWT add memory.
- Status: 2xx success, 3xx redirect, 4xx client error, 5xx server error.
- HTTPS = HTTP + TLS (encryption, authentication, integrity).
- Frontend: HTML/CSS/JS. Backend: server + database + APIs.

**Security**
- CIA = Confidentiality, Integrity, Availability.
- Top web flaws: Injection, XSS, CSRF, Broken Access Control, Misconfiguration.
- Fixes: parameterized queries, output escaping, CSRF tokens, server-side authorization, HTTPS, updates.
- Passwords: hash + salt (bcrypt/Argon2) and MFA.
- Principles: least privilege, defense in depth, zero trust.
- **Golden rule: never trust user input.**

---

## 14. Practice Questions with Answers

**1. What is the difference between the Internet and the World Wide Web?**
The Internet is the global network infrastructure; the Web is one service (websites via HTTP) that runs on it. Email and FTP also use the Internet but are not the Web.

**2. What happens when you type a URL and press Enter?**
Browser checks cache, DNS resolves the domain to an IP, a TCP connection is made (and TLS for HTTPS), the browser sends an HTTP request, the server responds, and the browser renders the HTML/CSS/JS.

**3. Why does DNS matter, and how can it be attacked?**
It maps names to IPs so users don't memorize numbers. It can be attacked via cache poisoning/spoofing, hijacking and DDoS; defenses include DNSSEC, DoH/DoT and registrar MFA.

**4. Compare TCP and UDP.**
TCP is connection-oriented, reliable and ordered (web, email). UDP is connectionless and faster but unreliable (streaming, gaming, DNS).

**5. What do status codes 301, 403, 404 and 500 mean?**
301 = moved permanently, 403 = forbidden (no permission), 404 = not found, 500 = server error.

**6. What is the difference between authentication and authorization?**
Authentication verifies *who you are*; authorization decides *what you can access*.

**7. How does HTTPS protect users?**
TLS encrypts the data, verifies the server via a certificate, and ensures the data isn't altered in transit.

**8. Explain SQL injection and its prevention.**
Attacker input alters a database query. Prevent it with parameterized queries, input validation and least-privilege DB accounts.

**9. What is XSS, and how do you stop it?**
Malicious scripts execute in other users' browsers. Stop it with output encoding, sanitization, CSP and `HttpOnly` cookies.

**10. How is CSRF different from XSS?**
XSS runs attacker code *inside* the trusted site. CSRF tricks the user's browser into sending an unwanted request *to* the trusted site using their logged-in session.

**11. Why should passwords be hashed, not encrypted?**
Hashing is one-way, so even if the database leaks, passwords can't be directly reversed. Use slow, salted algorithms like bcrypt or Argon2.

**12. What is the principle of least privilege?**
Give users, programs and systems only the minimum access they need to do their job.

**13. What are `HttpOnly`, `Secure` and `SameSite` cookie flags?**
`HttpOnly` blocks JavaScript access, `Secure` sends only over HTTPS, and `SameSite` restricts cross-site sending (helps against CSRF).

**14. What is a CDN and why use it?**
A network of servers worldwide that serve cached content from the location closest to the user, improving speed, reliability and DDoS resistance.

**15. Name three ways to defend against phishing.**
User awareness training, email/spam filtering, and MFA (so stolen passwords alone aren't enough). Also verify URLs and sender addresses before clicking.
