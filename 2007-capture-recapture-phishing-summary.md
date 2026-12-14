### Fishing for Phishes: Applying Capture-Recapture Methods to Estimate Phishing Populations

### Executive Summary (Résumé)

This 2007 research paper by Rhiannon Weaver and M. Patrick Collins (CERT Network Situational Awareness Group) applies **capture-recapture analysis**—a statistical technique originally developed for wildlife population estimation—to measure the true extent of phishing activity on the Internet.

Using 80 days of phishing report data (January 1 – March 21, 2007) from two independent sources (**NetCraft** and **CastleCops**), the authors address the challenge of counting dynamic, obfuscated phishing attacks by clustering individual URL records into distinct "scams" and grouping hosting IP addresses into `/24` CIDR netblocks. Their stratified analysis reveals that while these two major reporting sources only capture roughly **40% of active scams** (and ~21% of daily scam births), they successfully identify approximately **80% of the `/24` netblocks** hosting phishing infrastructure—indicating that phishing operations are heavily concentrated within a limited number of malicious or poorly administered network blocks.

---

### Extracted Cybersecurity Concepts

#### 1. Threats, Attack Vectors & Adversary Tactics

* **Phishing & Impersonation:** Fraudulent websites that mimic legitimate institutions (e.g., banks, eBay, PayPal) to deceive users into surrendering credentials and identities.


* **Phishing Kits & Toolkits (e.g., Rock Phish):** Standardized software packages used to rapidly deploy large-scale phishing campaigns. Specifically, the **Rock Phish toolkit** dynamically imitates multiple target brands on a single phishing site and generates massive clusters of closely related URLs.


* **URL Obfuscation & Dynamic Generation:** Injecting random strings of characters or digits into URLs (e.g., `signin.ebay.com.h9lwhws.03iana.com`) to evade signature-based detection, firewalls, and clustering algorithms.


* **Fast-Flux Hosting:** A DNS/hosting evasion technique mentioned as an emerging trend where malicious domains and phishing clusters rapidly shift across different IP addresses and network spaces to resist takedowns.


* **Clandestine Hosting & Unpatched Exploits:** Adversaries compromising vulnerable, poorly administered web servers to host phishing pages, leading to repeated short-term infections ("Bursty" networks) or long-term persistent compromises ("Corrupt" networks).


* **Botnets & Spam Distribution:** Mentioned in relation to mass-mailing phishing lures, botnet command-and-control (IRC/DNS tracking), and how bots react to blacklisting.


* **Distributed Denial of Service (DDoS) & IP Spoofing:** Contrasted with phishing; DDoS attacks can use spoofed source IP addresses and generate "backscatter" traffic, whereas phishing requires publicly advertising a reachable, functional web server.


* **Network Scanning:** Mentioned as a stealthy reconnaissance activity that, unlike phishing, is difficult to reliably attribute from third-party reports.


* **Underground Economy:** The illicit ecosystem of black-market phishing kits, compromised hosts, and distribution networks.



#### 2. Network & Infrastructure Concepts

* **IP Address Uncleanliness:** A CERT/NetSA metric measuring the likelihood that a specific IP address or network block is being used to launch hostile activities.


* **CIDR Netblocks (`/24`, `/16`, `/8`):** Classless Inter-Domain Routing aggregations used to group contiguous IP addresses (specifically `/24` blocks of 256 addresses) to measure network-level concentration and simplify threat mitigation.


* **Host-to-Domain Resolution Ambiguity:** The challenge where a single legitimate domain resolves to hundreds of global servers, or conversely, a single compromised IP address hosts multiple distinct phishing scams.


* **Netblock Behavioral Classification:** Categorizing networks based on compromise frequency and duration into **Isolated** (clean networks that patch quickly), **Persistent** (poorly administered networks with long-lived infections), **Bursty** (chronically vulnerable networks repeatedly hit by short-lived exploits), and **Corrupt** (attacker-controlled infrastructure).



#### 3. Defense, Detection & Threat Intelligence

* **Phishing Watchdogs & Takedown Operations:** Organizations and volunteer communities (e.g., NetCraft, CastleCops PIRT, PhishTank) that track, validate, and coordinate with ISPs/system administrators to shut down malicious sites.


* **Anti-Phishing Toolbars:** Browser-based user protection tools (like NetCraft's) that validate URLs in real time against known phishing databases.


* **Blacklisting & En Masse IP Blocking:** Defending networks by blocking entire IP ranges or domains via DNSBLs (DNS-based Blackhole Lists) and alerting ISPs when a netblock shows concentrated malicious activity.


* **Adversarial Reaction to Detection ("Trap Effects"):** How threat actors alter their behavior once blacklisted—abandoning flagged hosts and migrating infrastructure to avoid recapture.


* **Threat Intelligence Correlation & Clustering:** Merging telemetry from disparate feeds using covariates (target brand, IP distance, and Levenshtein string distance on URLs) to deduplicate alerts and measure true threat prevalence despite collection biases.



### UPDATE TO DEC-2026 REALITY


Since the 2007 Weaver & Collins study, almost every foundational assumption about phishing infrastructure, evasion, and measurement has been upended. While the core statistical challenge—estimating hidden threats from incomplete, biased telemetry—remains relevant, modern threat research shows that both the adversaries and the defenses have fundamentally evolved:

### 1. Infrastructure & Hosting: From `/24` Netblocks to Disposable Cloud & Edge

* **Then (2007):** The study found that 80% of phishing was concentrated in a small number of `/24` CIDR netblocks ("Corrupt" or "Bursty" networks), making IP-range blacklisting an effective, low-cost mitigation strategy.
* **Today (2026):** Blocking IP ranges is largely obsolete. Phishing campaigns now rely on **disposable cloud infrastructure, Content Delivery Networks (CDNs), compromised legitimate websites, and abused SaaS/link-shortening domains** (such as `t.co`, TinyURL, or cloud storage buckets). Because malicious pages sit behind shared, reputable IP space, blocking an IP address or `/24` block would cause massive collateral damage to legitimate web traffic.

### 2. Phishing Toolkits: From "Rock Phish" to AiTM Phishing-as-a-Service (PhaaS)

* **Then (2007):** Toolkits like **Rock Phish** focused on static credential harvesting—hosting fake login forms on a single server to capture usernames and passwords.
* **Today (2026):** Commercialized **Phishing-as-a-Service (PhaaS)** platforms (such as *Tycoon2FA* and *EvilTokens*) operate via **Adversary-in-the-Middle (AiTM)** reverse proxies. Rather than just mimicking a login page, they sit live between the victim and the real service, intercepting session cookies and OAuth/device-code tokens in real time to bypass traditional Multi-Factor Authentication (MFA). Furthermore, even when law enforcement disrupts major PhaaS operations, their modular infrastructure allows them to rebound within weeks.

### 3. Obfuscation & Evasion: Breaking Static URL Clustering

* **Then (2007):** The authors clustered campaigns using **Levenshtein string distance** on URLs and IP proximity, noting early signs of URL string injection and predicting the rise of fast-flux DNS.
* **Today (2026):** Simple string-distance clustering fails completely against modern polymorphic evasion:
* **Generative AI Polymorphism:** LLMs generate thousands of unique, context-aware email variants and dynamically tailored lures so that no two victims receive the exact same message or URL structure.
* **Multi-Hop & CAPTCHA Gating:** Campaigns routinely use multi-step redirect chains, QR codes (**quishing**), and **CAPTCHA gates** (like Cloudflare Turnstile lookalikes) to block automated security crawlers and sandbox scanners from ever reaching the phishing payload.
* **Ephemeral Lifespans:** While the 2007 paper noted scams lasting several days on average, modern phishing URLs often stay active for **mere hours or minutes**—frequently launching during peak business hours ("End-of-Day Blur") to maximize clicks before blocklists update.

### 4. Attack Surfaces: Beyond Email and Banking

* **Then (2007):** 85% of observed scams targeted just three brands—**banks, eBay, and PayPal**—delivered almost exclusively via email.
* **Today (2026):** Phishing is **multichannel and identity-centric**. Attackers heavily target corporate SSO/SaaS ecosystems, collaboration platforms (like **Microsoft Teams** external chat and calendar invites), SMS (**smishing**), and real-time voice/video (**vishing** and callback phishing enhanced by AI voice cloning and deepfakes).

### 5. Detection & Measurement: From Watchdog Lists to In-Browser AI & Telemetry

* **Then (2007):** Defense relied on crowdsourced takedown boards (CastleCops), static browser toolbars (NetCraft), and post-hoc ISP abuse reports.
* **Today (2026):** Because blocklists are always a step behind ephemeral, AI-generated sites, modern research focuses on **real-time, client-side, and behavioral detection**:
* **Browser-Resident Machine Learning:** Lightweight models (often compiled to WebAssembly) analyze DOM structure, visual brand similarity, and lexical features directly inside the user's browser in real time without relying on prior blacklist reports.
* **Identity & Cryptographic Defenses:** Shifting from reactive URL takedowns to **phishing-resistant MFA (FIDO2/Passkeys)** and conditional access policies that bind session tokens to specific hardware devices, neutralizing credential and session theft.
* **AI-Driven SOC Triage:** Defenders use autonomous AI agents to correlate cross-channel telemetry (email, endpoint, identity logs, and passive DNS) rather than relying on manual URL-matching heuristics.



