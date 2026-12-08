# বাংলাদেশ ব্যাংক AD (ICT) প্রিলিমিনারি — সম্পূর্ণ ফাইনাল রিভিশন নোট (বাংলায়)

> **সিলেবাস ও মার্কস বণ্টন (১০০ মার্কস):**  
> * **IT & Engineering Part:** **৭০ মার্কস** (CSE Core + Security/Cloud/AI + Digital Logic & Basic EEE/Hardware)  
> * **Mathematics & Mental Ability:** **২০ মার্কস** (গণিত + বিশ্লেষণাত্মক/মানসিক দক্ষতা)  
> * **General Knowledge (GK):** **১০ মার্কস** (বাংলাদেশ, ব্যাংকিং ও অর্থনীতি, আন্তর্জাতিক ও সাম্প্রতিক)  
> * *(বাংলা ও ইংরেজি অংশ সিলেবাসে নেই)*
>
> **২০২৬ সালের প্রশ্ন বিশ্লেষণের মূল সারসংক্ষেপ:** ১৬ অক্টোবর (`ANE`), ৩১ অক্টোবর (`AP`) ও ২৭ নভেম্বর (`AME`)-এর পরীক্ষাগুলোতে **ঠিক এই ফরম্যাটেই** (বাংলা-ইংরেজি ছাড়া IT + Math/Analytical + GK) প্রশ্ন হয়েছে এবং **BB-AD (ICT) ২০২৫** ও **২০২৬-এর সব পরীক্ষায়** সরাসরি সংজ্ঞার পাশাপাশি **হিসাব (Calculation), কোড ট্রেসিং, বাস্তব ব্যাংকিং দৃশ্যপট ও আধুনিক টেকনোলজি (AI/LLM, Cloud, Docker/K8s, Cybersecurity)** থেকে বড় অংশ এসেছে।

---

# অংশ ১: IT & Engineering Core (৭০ মার্কস)

---

## ১.১ Computer Networks, Protocols, Ports & Subnetting

### ক. পরীক্ষায় বারবার আসা পোর্ট নম্বর (Must-Memorize Port Table)
| পোর্ট নম্বর | প্রোটোকল | কাজের ধরন |
| :---: | :--- | :--- |
| **20 / 21** | **FTP** | ফাইল ট্রান্সফার (20 = Data, 21 = Control) |
| **22** | **SSH** | নিরাপদ (Encrypted) রিমোট Linux সার্ভার লগইন ও অ্যাডমিনিস্ট্রেশন |
| **23** | **Telnet** | অনিরাপদ (Plaintext) রিমোট লগইন |
| **25 / 587** | **SMTP** | ইমেইল পাঠানো (25 = Server-to-Server, 587 = Client Mail Submission) |
| **53** | **DNS** | ডোমেইন নাম $\to$ IP ঠিকানা অনুবাদ (UDP = সাধারণ কুয়েরি, TCP = জোন ট্রান্সফার) |
| **67 / 68** | **DHCP (UDP)** | স্বয়ংক্রিয়ভাবে IP বরাদ্দ (67 = Server, 68 = Client) |
| **80** | **HTTP** | সাধারণ (Unencrypted) ওয়েব ব্রাউজিং |
| **110 / 995** | **POP3** | সার্ভার থেকে ইমেইল ডাউনলোড করে পড়া (সাধারণত সার্ভার থেকে মুছে যায়) |
| **143 / 993** | **IMAP** | একাধিক ডিভাইসে ইমেইল সিংক করে পড়া (মেইল সার্ভারেই থাকে) |
| **161 / 162** | **SNMP** | রাউটার/সুইচ/সার্ভার মনিটরিং ও ম্যানেজমেন্ট |
| **443** | **HTTPS** | TLS/SSL এনক্রিপশনসহ নিরাপদ ওয়েব ব্রাউজিং |

### খ. OSI ও TCP/IP মডেল + মূল প্রোটোকলসমূহ
* **OSI ৭ লেয়ার (নিচ থেকে ওপরে):** Physical (Bits, Hub, Repeater, Fiber/Cable) $\to$ Data Link (Frames, Switch, MAC, STP, ARP) $\to$ Network (Packets, Router, IP, ICMP, NAT, OSPF/RIP) $\to$ Transport (Segments, **TCP/UDP**) $\to$ Session $\to$ Presentation (Encryption/Compression) $\to$ Application (HTTP, DNS, DHCP, SMTP, SSH).
* **TCP/IP ৪ লেয়ার:** **Network Access Layer** (= OSI Physical + Data Link) $\to$ **Internet Layer** $\to$ **Transport Layer** $\to$ **Application Layer**.
* **গুরুত্বপূর্ণ প্রোটোকল:**
  * **ARP:** IP ঠিকানা জানা থাকলে **MAC ঠিকানা** খুঁজে বের করে।
  * **DHCP (`DORA` প্রক্রিয়া):** **D**iscover (Broadcast) $\to$ **O**ffer $\to$ **R**equest $\to$ **A**cknowledge। **Lease Time** = কত সময়ের জন্য IP পাওয়া যাবে। ভিন্ন সাবনেটে পাঠাতে **DHCP Relay Agent** লাগে।
  * **DNS Lookup ক্রম:** **Resolver $\to$ Root $\to$ TLD $\to$ Authoritative**।
    * **DNS Records:** `A` (নাম $\to$ IPv4), `AAAA` (IPv6), `MX` (Mail Server), `CNAME` (Alias/উপনাম), `NS` (Name Server), `PTR` (IP $\to$ নাম)। **TTL** = উত্তর কতক্ষণ ক্যাশে থাকবে।
  * **ICMP:** ত্রুটি ও ডায়াগনস্টিক মেসেজ (`ping`, `traceroute`)। **ICMP Type 3, Code 3** = *Destination Unreachable: Port Unreachable*।
  * **Routing Protocols:** **RIP** = Distance-vector (মেট্রিক: *Hop count*); **OSPF** = Link-state (*Dijkstra* অ্যালগরিদম); **BGP** = Path-vector (ইন্টারনেটের AS-গুলোর মধ্যে)।
  * **STP (Spanning Tree Protocol):** Layer 2 (Switch)-এ লুপ (Broadcast storm) বন্ধ করে।
  * **VPN ও QoS (২০২৬ হট টপিক):** **WireGuard** = UDP-ভিত্তিক আধুনিক ও ছোট কোডবেসের VPN; **IPsec** = Site-to-site VPN। **QoS LLQ (Low Latency Queuing)** = ভয়েস/VoIP কলকে Strict Priority Queue দিয়ে Jitter ও প্যাকেট ড্রপ কমায়।
  * **TCP vs UDP Header:** TCP সর্বনিম্ন **20 bytes** (Connection-oriented, Reliable); UDP ফিক্সড **8 bytes** (Fast, Connectionless)।

### গ. সাবনেটিং (Subnetting) ও নেটওয়ার্ক হিসাব (নিশ্চিত ১–৩ মার্কস!)
1. **Usable Hosts সূত্র:** $2^{32 - \text{CIDR}} - 2$
   * `/24` (`255.255.255.0`) = **254** hosts
   * `/25` (`...128`) = **126** hosts | `/26` (`...192`) = **62** hosts | `/27` (`...224`) = **30** hosts
   * `/28` (`...240`) = **14** hosts | `/29` (`...248`) = **6** hosts | `/30` (`...252`) = **2** hosts (Point-to-point)
   * **পরীক্ষার প্রশ্ন:** ৫টি হোস্টের জন্য সবচেয়ে সাশ্রয়ী মাস্ক? `/29` ($2^3 - 2 = 6 \ge 5$)। ২৫৪ হোস্টের জন্য? `/24`।
2. **Network ও Broadcast Address বের করার শর্টকাট (উদাহরণ: `172.16.45.200/20`):**
   * `/20` = `255.255.240.0` (৩য় অকটেটে কাজ হচ্ছে)।
   * **Block Size** = $256 - 240 = \mathbf{16}$। ৩য় অকটেটের ব্লকগুলো: `0, 16, 32, 48...`।
   * এখানে ৩য় অকটেটে আছে `45`, যা `32` এবং `48`-এর মাঝে পড়ে! তাই Network Address = **`172.16.32.0`**।
3. **সাবনেট বিভাজন (যেমন `/24` থেকে `/28`):** ধার করা বিট $= 28 - 24 = 4$। মোট সাবনেট = $2^4 = \mathbf{16}$, প্রতি সাবনেটে হোস্ট = $2^4 - 2 = \mathbf{14}$।
4. **Private IP রেঞ্জ:**
   * **IPv4:** `10.0.0.0/8` (Class A), `172.16.0.0–172.31.255.255` (`/12`, Class B), `192.168.0.0/16` (Class C)। **NAT** প্রাইভেট IP-কে পাবলিক IP-তে রূপান্তর করে।
   * **IPv6 Private:** **Unique Local (`FC00::/7`)**। (Link-local = `FE80::/10`, Global Unicast = `2000::/3`)।

### ঘ. অপটিক্যাল ফাইবার, চ্যানেল ক্যাপাসিটি ও CLI টুলস (ANE ২০২৬ প্যাটার্ন)
* **Shannon Capacity:** $C = B \log_2(1 + \text{SNR})$। *উদাহরণ:* $B = 3\text{ MHz}, \text{SNR} = 31 \implies 3 \times \log_2(32) = 3 \times 5 = \mathbf{15\text{ Mbps}}$।
* **PCM Bit Rate:** $\text{Rate} = \text{Sampling Rate} \times \text{Bits/Sample}$। *উদাহরণ:* $8\text{ kHz} \times 8\text{ bits} = \mathbf{64\text{ kbps}}$।
* **Fiber Power Loss:** $P_{\text{out}} = P_{\text{in}} \times 10^{-\text{Loss(dB)}/10}$। *উদাহরণ:* $20\text{ km} \times 0.5\text{ dB/km} = 10\text{ dB}$ লস। $10\text{ mW} \div 10^1 = \mathbf{1.0\text{ mW}}$।
* **CLI ও Wireshark:** `ping` (Connectivity), `ipconfig /all` (IP+MAC), `netstat` (Ports/Connections), `tracert`/`traceroute` (Path), `nbtstat` (NetBIOS), `tcpdump -i eth0 -n "tcp port 80 and host ..."` (`-n` = IP রিজল্ভ বন্ধ)। **Wireshark:** `SYN` $\to$ `SYN-ACK` $\to$ `RST` = **Port Scanning**।
* **Cisco Extended ACL:** `access-list 101 deny tcp any host 172.16.1.50 eq 80` (Extended ACL রেঞ্জ `100–199`)।

---

## ১.২ Cyber Security, Cryptography & Software Security

### ক. নিরাপত্তা নীতি ও Access Control
* **CIA Triad:** **Confidentiality** (গোপনীয়তা — *Encryption*), **Integrity** (অখণ্ডতা — *Hash/No falsification*), **Availability** (সচলতা — *DDoS*-এ নষ্ট হয়)। **Non-repudiation** = প্রেরক অস্বীকার করতে পারবে না (*Digital Signature*)।
* **Authentication (`401`) vs Authorization (`403`):** পরিচয় যাচাই হলো Authentication (৩ ফ্যাক্টর: *Know* = Password/PIN, *Have* = Smart Card/OTP, *Are* = **Fingerprint**); আর রোল অনুযায়ী অনুমতি যাচাই হলো Authorization (`Viewer` অ্যাডমিন পেজে `403 Forbidden` পায়)।
* **Least Privilege:** কাজ করার জন্য কেবল ন্যূনতম প্রয়োজনীয় অনুমতি দেওয়া।

### খ. প্রধান সাইবার আক্রমণ ও প্রতিরোধ (২০২৬-এ সবচেয়ে বেশি আসা)
| আক্রমণ / ধারণা | মূল কাজ | প্রতিরোধ / সমাধান |
| :--- | :--- | :--- |
| **SQL Injection (SQLi)** | ইনপুট ফিল্ডে SQL কোড ঢুকিয়ে ডেটাবেজ হ্যাক করা | **Parameterized Queries (Prepared Statements)** + Input Validation + **WAF** |
| **CSRF** | লগইন করা ইউজারের ব্রাউজার দিয়ে তার অজান্তে রিকোয়েস্ট পাঠানো | **CSRF Token** + `SameSite` Cookie |
| **XSS** | ওয়েবপেজে ক্ষতিকর JavaScript ঢুকিয়ে কুকি চুরি | Output Encoding + CSP + `HttpOnly` Cookie |
| **Phishing vs Pharming** | **Phishing** = ভুয়া ইমেইল/লিংক; **Pharming** = DNS/hosts বদলে নকল সাইটে রিডাইরেক্ট | **Security Awareness Training** (Social Engineering প্রতিরোধে) |
| **Password Attacks** | **Dictionary** = শব্দতালিকা; **Password Spraying** = কমন পাসওয়ার্ড অনেক অ্যাকাউন্টে চেষ্টা (লকআউট এড়াতে) | **Salted Hashing** (Rainbow table আটকায়) + **Account Lockout Policy** + **2FA** |
| **Prompt Injection** | LLM-এর ইনপুটে গোপন নির্দেশনা দিয়ে অননুমোদিত টুল কল বা ডেটা চুরি | Input/Output guardrails, Least-privilege tool access |
| **Evil Twin** | হ্যাকারের তৈরি ভুয়া Wi-Fi Access Point | WPA2/WPA3 (AES-CCMP), VPN |

### গ. ক্রিপ্টোগ্রাফি, ম্যালওয়্যার ও নেটওয়ার্ক সিকিউরিটি
* **Symmetric vs Asymmetric vs Hash:** **AES / DES** = Symmetric (একই কী); **RSA / Diffie-Hellman** = Asymmetric (Public + Private Key; **Digital Signature** ব্যবহার করে **RSA / Asymmetric** ও হ্যাশ); **SHA-256 / MD5** = One-way Hash; **TLS** = ইমেইল/ওয়েব ইন-ট্রানজিট এনক্রিপশন।
* **Malware:** **Bug** ম্যালওয়্যার নয় (কোডের ত্রুটি, যা Vulnerability তৈরি করে)। **Trojan Horse** = বৈধ অ্যাপের ছদ্মবেশ; **Ransomware** = ফাইল এনক্রিপ্ট করে মুক্তিপণ চায়; **Backdoor** = গোপন রিমোট পথ; **Rootkit** = ব্যাকডোর + লগ/চিহ্ন লুকায়; **Stealth Virus** = মেমোরিতে লুকায়।
* **নেটওয়ার্ক ডিফেন্স:** **WAF** (HTTP/SQLi/XSS ব্লক), **DMZ** (পাবলিক সার্ভারকে Internal LAN থেকে আলাদা রাখে), **IDS** (Passive অ্যালার্ট দেয়) vs **IPS** (Inline প্যাকেট ড্রপ করে), **WPA2** = AES-CCMP। **Incident Response:** Containment $\to$ **Eradication** (ম্যালওয়্যার নির্মূল) $\to$ Recovery।

---

## ১.৩ Server, Virtualization, Data Center & Cloud Computing

* **Server Hardware:** **ECC RAM** (সিঙ্গেল-বিট ত্রুটি ধরে ও ঠিক করে), **Hot-swappable drives** (সার্ভার বন্ধ না করে ডিস্ক বদল), **SMART** (ডিস্কের স্বাস্থ্য মনিটর), **SAS** (এন্টারপ্রাইজ সার্ভার স্টোরেজে সেরা)।
* **RAID Levels (অবশ্যই পড়বেন):**
  * **RAID 0:** Striping — **সর্বোচ্চ গতি**, কোনো নিরাপত্তা নেই (১টি নষ্ট হলেই সব শেষ)।
  * **RAID 1:** Mirroring — প্যারিটি ছাড়াই হুবহু কপি (১টি ডিস্ক নষ্ট হলেও সেফ, ৫০% স্পেস)।
  * **RAID 5:** Block-level striping + **Distributed Parity** (ন্যূনতম ৩ ডিস্ক, **১টি ডিস্ক সেফ**)।
  * **RAID 6:** Dual Parity (**২টি ডিস্ক সেফ**)।
  * **RAID 10 (1+0):** Striping + Mirroring। **হিসাব:** ৪টি `2 TB` ডিস্ক $\implies$ মোট $8\text{ TB} \div 2 = \mathbf{4\text{ TB}}$ Usable।
* **Virtualization & Containers:**
  * **Hypervisor (VMM):** **Type 1 (Bare-metal):** *VMware ESXi, Hyper-V, Xen*; **Type 2 (Hosted):** *VirtualBox, VMware Workstation*। **Host** = ফিজিক্যাল সার্ভার, **Guest** = VM।
  * **Docker (OS-level virtualization):** সব কন্টেইনার **একই OS Kernel** শেয়ার করে; **Docker Hub** = ইমেজ রেজিস্ট্রি। **Kubernetes (K8s)** = Container Orchestration।
  * **VDI** = Desktop Virtualization; **Thin Client** = পুরোপুরি সার্ভার ও নেটওয়ার্ক নির্ভর।
* **Data Center & Disaster Recovery:**
  * **Uptime Tiers:** **Tier 1** (`99.671%`), **Tier 2** (`99.741%`), **Tier 3** (`99.982%` — *Concurrently Maintainable*), **Tier 4** (`99.995%` — সর্বোচ্চ)।
  * **ইনফ্রা মেট্রিক:** **Ideal PUE** = `1.0`, **1U** = `1.75 inch`, **DCIM** = Data Center Infrastructure Management, **UPS** = ব্যাকআপ পাওয়ার, **Colocation** = অন্যের ডেটা সেন্টারে র‍্যাক ভাড়া। **Physical Security** = Fingerprint + CCTV।
  * **DR Sites & High Availability:** **Hot Site** (রিয়েল-টাইম রেডি) vs **Warm** vs **Cold Site**। **Fail-safe** (ক্ষতি ঠেকাতে নিরাপদে বন্ধ) vs **Fail-over** (স্বয়ংক্রিয়ভাবে স্ট্যান্ডবাই সার্ভারে সুইচ)। **Snapshot** (Point-in-time কপি); **Incremental Backup** (পরিবর্তিত ফাইল + bit reset)।
  * **Parallel Availability সূত্র:** $1 - (1 - b)^n$। (যেমন সার্ভার $a$, ২টি প্যারালাল ক্লায়েন্ট $b$, প্রিন্টার $c \implies a(1-(1-b)^2)c$)।
* **Cloud & Distributed Systems:**
  * **IaaS** (VM/Storage/Net: *AWS EC2, Azure VM*) | **PaaS** (*OpenShift, Heroku*) | **SaaS** (*Microsoft 365*)। (*CaaS কোনো স্ট্যান্ডার্ড NIST লেয়ার নয়*)।
  * **Vertical Scaling** = একই সার্ভারে RAM/CPU বাড়ানো; **Horizontal Scaling** = নতুন সার্ভার যোগ করা।
  * **Rehosting** ("Lift & Shift") = কোড না বদলে ক্লাউডে নেওয়া; **Portability** = এক ক্লাউড থেকে অন্য ক্লাউডে সহজে নেওয়া।
  * **Microservices** = স্বাধীনভাবে ডিপ্লয় ও স্কেলযোগ্য; **Sharding** = ডেটাবেজ একাধিক নোডে ভাগ; **CAP Theorem** = পার্টিশনে উভয় দিক সার্ভ করলে (**AP**) **Consistency** ত্যাগ হয়।

---

## ১.৪ DBMS & SQL

* **SQL Execution Order:** `FROM` (সবার আগে) $\to$ `WHERE` $\to$ `GROUP BY` $\to$ `HAVING` (Aggregate ফাংশনের পর ফিল্টার করে) $\to$ `SELECT` $\to$ `ORDER BY` (`DESC`/`ASC`)।
* **Commands:** **DDL** (`CREATE`, `ALTER`, `DROP`, `TRUNCATE` — সব রো মুছে টেবিলের কাঠামো রাখে); **DML** (`SELECT`, `INSERT`, `UPDATE`, `DELETE`); **DCL** (`GRANT`, `REVOKE`); **TCL** (`COMMIT`, `ROLLBACK`)।
* **ER & Keys:** **Rectangle** = Entity; **Diamond** = Relationship; **Oval** = Attribute। **Primary Key** (Unique + Not Null), **Foreign Key** (অন্য টেবিলের PK-কে রেফার করে)।
* **Normalization:** **1NF** (Atomic মান), **2NF** (**Partial dependency** দূর করে), **3NF** (**Transitive dependency** দূর করে), **BCNF** (প্রতিটি determinant একটি candidate key)।
* **Transactions & Concurrency:**
  * **ACID:** **Atomicity** (ব্যাংক ট্রান্সফারে ডেবিট হয়ে ক্রেডিট না হলে Rollback করে), Consistency, Isolation, Durability।
  * **Dirty Read:** একটি ট্রানজ্যাকশন Commit করার আগেই অন্য ট্রানজ্যাকশন সেই পরিবর্তন পড়ে ফেলা।
  * **2PL (Two-Phase Locking):** **Growing phase** ও **Shrinking phase**।
  * **Conflict-Serializable Schedule:** এর Precedence Graph অবশ্যই **Acyclic** (কোনো চক্র থাকবে না) হতে হবে।
  * **Indexing:** ডেটা দ্রুত খুঁজে পাওয়া (Access speed বাড়ানো)।

---

## ১.৫ Operating Systems, Linux & Windows Admin

* **Process States & Threads:** I/O-এর জন্য অপেক্ষা করলে প্রসেস **Waiting (Blocked)** স্টেটে যায়। একই প্রসেসের থ্রেডগুলো Code, Heap, Global Variable ও File Descriptor শেয়ার করে, কিন্তু প্রতিটি থ্রেডের নিজের **Stack** ও Register আলাদা থাকে। **Context Switching** ঘটে **CPU**-তে।
* **Deadlock ৪টি শর্ত (Coffman):** Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait। (শুরুতেই সব রিসোর্স চাইলে *Hold and Wait* প্রতিরোধ হয়)।
* **CPU Scheduling ও ম্যাথ:**
  * **FCFS:** আগে আসলে আগে। *উদাহরণ:* Burst Time `6, 8, 3` (Arrival = 0) $\implies$ Waiting Time: $P_1=0, P_2=6, P_3=14 \implies \text{Avg WT} = \frac{0+6+14}{3} = \mathbf{20/3\text{ ms}}$।
  * **SJF:** ন্যূনতম গড় Waiting Time দেয়। **Round Robin:** ফিক্সড Time Quantum।
  * **Priority:** লো-প্রায়োরিটি প্রসেসের **Starvation** হতে পারে $\to$ সমাধান হলো **Aging** (সময়ের সাথে প্রায়োরিটি বাড়ানো)।
  * **TAT সূত্র:** $\text{Turnaround Time} = \text{Completion Time} - \text{Arrival Time}$; $\text{Waiting Time} = \text{TAT} - \text{Burst Time}$।
* **Memory Management:**
  * **Page Offset Bits:** $\text{Page Size} = 4\text{ KB} = 2^{12}\text{ bytes} \implies \mathbf{12\text{ bits}}$।
  * **Page Replacement:** **Belady's Anomaly** (ফ্রেম বাড়ালেও পেজ ফল্ট বাড়া) ঘটে **FIFO**-তে।
  * **Memory Allocation:** **Best Fit** = সবচেয়ে ছোট ফ্রি ব্লক যেটাতে কাজটি আঁটে। **Dirty bit** সেট হয় **Write** অপারেশনের আগে। **Thrashing** = অত্যধিক পেজিংয়ে CPU কাজ কমে যাওয়া। **TLB** = Virtual-to-Physical অ্যাড্রেস দ্রুত অনুবাদ করে।
* **Linux & Windows Commands:**
  * **Linux:** `chmod 640` (`rw-r-----`: `r=4, w=2, x=1`), `df -h` (ডিস্ক স্পেস), `top` (রানিং প্রসেস), `blkid` (পার্টিশন/ফাইলসিস্টেম তথ্য), `/etc/hosts` (লোকাল IP ম্যাপিং), `/var/log/auth.log` (Debian Auth লগ), `/var/log` (সিস্টেম লগ)।
  * **Windows:** `sfc /scannow` (দুর্নীতিগ্রস্ত সিস্টেম ফাইল মেরামত), **Group Policy** (কেন্দ্রীয় নীতি), **Safe Mode** (ন্যূনতম ড্রাইভারে ট্রাবলশুটিং), `Win + P` (প্রজেক্টর ডিসপ্লে মোড)।

---

## ১.৬ Programming, OOP, DSA, Web & Software Engineering

* **C/C++ ও কোড ট্রেসিং ট্র্যাপ:**
  * `printf("0")` স্ক্রিনে `0` প্রিন্ট করে এবং কয়টি ক্যারেক্টার প্রিন্ট হয়েছে (`1`) তা রিটার্ন করে; তাই `if (printf("0"))` মানে `if (1)` = **True**!
  * `continue` বর্তমান লুপ ইটারেশন স্কিপ করে পরের ধাপে যায়।
  * **Pointers:** `int *p = a; p++; *p = *p + 5;` হলে `p` অ্যারের ২য় উপাদান `a[1]`-কে বদলায়। `free()` ডাইনামিক মেমোরি মুক্ত করে।
  * C++-এ `<<` (Insertion operator) **Global function** হিসেবে ওভারলোড করতে হয়।
  * **Recursion ট্রেসিং:** `f(n)` যদি `f(n-1); print n; f(n-1);` চালায়, তবে `n=3`-তে মোট প্রিন্ট সংখ্যা $2^3 - 1 = \mathbf{7}$।
* **DSA Quick Complexity & Use-Case Table:**
  * **Stack:** Recursion, Balanced Parentheses, Function Calls, Expression Evaluation।
  * **Queue:** **BFS** (Unweighted graph-এ Shortest path দেয়)।
  * **Heap:** **Priority Queue** বাস্তবায়নে সেরা।
  * **BST Traversal:** **Inorder** = Ascending (ছোট থেকে বড়) ক্রমে সাজানো মান দেয়।
  * **Sorting & Searching:** **Merge Sort** = Worst-case $O(n \log n)$। **Binary Search** = 1024 উপাদানে সর্বোচ্চ $\log_2 1024 = \mathbf{10}$ তুলনা। **Linear Search** আনসর্টেড অ্যারেতেও চলে। **Sorted Linked List**-এ $n$ উপাদান ইনসার্টের Worst Case = $\Theta(n^2)$।
  * **Graph & DP:** **Dijkstra** (অঋণাত্মক ওয়েটেড Shortest Path), **Tarjan** (Strongly Connected Components), **0/1 Knapsack** = **Dynamic Programming** (Greedy সর্বদা অপটিমাল দেয় না)। সাধারণ গ্রাফে সর্বোচ্চ এজ = $\frac{n(n-1)}{2}$।
* **OOP, SOLID & Web/SE:**
  * **SOLID:** **SRP** (একটি ক্লাসের পরিবর্তনের কেবল ১টি কারণ থাকবে), **OCP** (*Open for extension, Closed for modification* — `if-else` চেইন বারবার বদলানো OCP ভঙ্গ করে)।
  * **Design Pattern:** **Singleton** (একটি ক্লাসের কেবল ১টি অবজেক্ট + গ্লোবাল অ্যাক্সেস)। ভাল ডিজাইনে থাকে **High Cohesion & Low Coupling**। **Global variable** ব্যবহার করলে **Encapsulation** ভঙ্গ হয়।
  * **Cyclomatic Complexity:** $V(G) = E - N + 2P$। (*উদাহরণ:* $E=14, N=11, P=1 \implies 14 - 11 + 2 = \mathbf{5}$)।
  * **Testing & SDLC:** **Integration testing** (মডিউলের মধ্যে ইন্টারঅ্যাকশন), **Acceptance testing** (ক্লায়েন্ট গ্রহণ করবে কি না), **Adaptive maintenance** (নতুন আইন/রেগুলেশন মানতে পরিবর্তন)।
  * **REST & HTTP:** **Stateless** প্রোটোকল; **WebSocket** = Persistent two-way যোগাযোগ; **gRPC** = Strong contract RPC; **REST Status Codes:** `200` OK, `201` Created (`POST`), `202` Accepted, `401` Unauthenticated, `403` Forbidden, `404` Not Found, `500` Internal Server Error।

---

## ১.৭ AI, Machine Learning & LLM (২০২৬-এর হট টপিক — নিশ্চিত ২–৪ মার্কস!)

* **Transformer Architecture:** আধুনিক LLM (যেমন GPT, Gemini)-এর মূল ভিত্তি।
* **LLM Token:** মডেল যে ক্ষুদ্র টেক্সট এককে লেখা প্রসেস করে। **Temperature:** মডেলের উত্তরের Randomness/Creativity নিয়ন্ত্রণ করে।
* **MCP Server (Model Context Protocol):** AI অ্যাপ্লিকেশনের কাছে এক্সটার্নাল **Tools, Resources এবং Prompts** উন্মুক্ত করে।
* **Prompt Injection:** এক্সটার্নাল টুলসহ LLM ব্যবহারের সবচেয়ে বড় নিরাপত্তা ঝুঁকি।
* **Supervised vs Unsupervised:** **Supervised** = Labelled ডেটা (*Decision Tree*, Classification); **Unsupervised** = Unlabelled ডেটা (*K-means* Clustering, *PCA*)।
* **Neural Network & Metrics:** শেখার অ্যালগরিদম = **Backpropagation**; Hidden layer activation = **ReLU**; **F1-score** = Precision ও Recall-এর Harmonic Mean।
* **Cosine Similarity হিসাব:** $\cos\theta = \frac{\vec{A}\cdot\vec{B}}{\|\vec{A}\|\|\vec{B}\|}$। *উদাহরণ:* $(1,2,2)$ ও $(2,1,2)$ $\implies \frac{2+2+4}{\sqrt{9}\sqrt{9}} = \mathbf{8/9}$।

---

## ১.৮ Digital Logic Circuits & Basic EEE / Hardware (BB-AD ICT স্পেশাল)

### ক. Digital Logic Quick Rules
* **Number Conversions:** Hex $\leftrightarrow$ **4-bit Binary**; Octal $\leftrightarrow$ **3-bit Binary**।
* **2's Complement (8-bit):** ডান থেকে প্রথম `1` রেখে বাকি সব উল্টে দিন; MSB `1` হলে সংখ্যাটি ঋণাত্মক (`11111111 = -1`, `11111101 = -3`)।
  * **Signed Overflow:** রেঞ্জ `−128 থেকে +127`। একই চিহ্নের দুটি সংখ্যা যোগ করে বিপরীত চিহ্ন পেলে Overflow হয়।
* **Logic Gates:** **XOR** (*Anticoincidence*: ইনপুট ভিন্ন হলে `1`), **XNOR** (*Equivalence*: ইনপুট সমান হলে `1`)।
  * **Universal Gates:** **NAND** ও **NOR**। (NAND দিয়ে NOT = `1`, AND = `2`, OR = `3`, XOR = `4`টি গেট)।
  * **Boolean Laws:** $A + A'B = A + B$; $A + AB = A$; $(X \cdot Y)' = X' + Y'$ (De Morgan)।
* **Combinational vs Sequential:**
  * **Combinational (No feedback/memory):** **Full Adder** = **3 inputs, 2 outputs** ($C_{out} = xy + xz + yz$); **$2^n \times 1$ MUX** = $n$ select lines (8-to-1 MUX $\implies$ 3 select); **$n$-to-$2^n$ Decoder** (4 input $\implies$ 16 output); **Encoder** (Coded output); **PLA** (Custom combinational)।
  * **Sequential (Feedback + Memory):** **Latch** = *Level-triggered* vs **Flip-Flop** = *Edge-triggered* (**1-bit** স্টোরেজ)। **D-FF:** $Q_{next}=D$; **JK-FF:** `J=1, K=1` $\implies$ **Toggle**, `J=0, K=1` $\implies$ **Reset (`Q=0`)**। **4-bit BCD Counter** = `10` states (`0–9`); $256\text{ kHz} \to 2\text{ kHz}$ Counter = $\text{MOD-}128$ (`0–127`)।

### খ. Basic EEE ও Hardware (BB-AD ICT ২০২৫ & ২০২৬-এ আসা প্রশ্ন)
* **Parallel Resistors ও Ohm's Law:** সমান্তরাল রোধ $\frac{1}{R_{eq}} = \frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3}$, তারপর $I = \frac{V}{R_{eq}}$। *(উদাহরণ: $10\Omega, 20\Omega, 30\Omega$ প্যারালাল + $60\text{V} \implies \frac{60}{10}+\frac{60}{20}+\frac{60}{30} = 6+3+2 = 11\text{A}$ — সরাসরি শাখা কারেন্ট যোগ করাই সবচেয়ে সহজ শর্টকাট!)*
* **Semiconductor & Devices:** **Rectifier** = AC $\to$ DC রূপান্তর করে; **Zener Diode** = **Reverse Breakdown** অঞ্চলে কাজ করে (ভোল্টেজ রেগুলেটর, দ্বিমুখী পরিবাহিতা); **BJT টার্মিনাল** = *Emitter, Base, Collector*; **Silicon** = প্রধান সেমিকন্ডাক্টর; **Inductance** নির্ভর করে কয়েলের পাকসংখ্যা, কোর পারমিয়েবিলিটি ও ক্ষেত্রফলের ওপর।
* **Electrical Safety & Hardware:** **Circuit Breaker** = অতিরিক্ত কারেন্ট থেকে সুরক্ষা; **Megger** = ইনসুলেশন রেজিস্ট্যান্স মাপে; **SMPS** = কম্পিউটারের ভোল্টেজ রেগুলেট করে (**ATX হলুদ তার = `+12 V`**); **CMOS Battery** = BIOS ও ঘড়ি ধরে রাখে; **DDR4 DIMM** = `288 pins`; **Chipset** = CPU-RAM-স্টোরেজ যোগাযোগ চালায়; **Hyper-Threading** = ১ ফিজিক্যাল কোরে একাধিক থ্রেড; **Dot Matrix Printer** = ব্যাংকের কার্বন-কপি রিসিট; **Laser Printer Fuser** = টোনার গলিয়ে কাগজে বসায় (স্মিয়ার হলে Fuser নষ্ট); **H.265 & Dome Camera** = আধুনিক ব্যাংক CCTV।

---

# অংশ ২: Mathematics & Mental Ability (২০ মার্কস)

> **২০২৬-এর গ্যারান্টেড স্ট্র্যাটেজি:** অক্টোবরের-নভেম্বরের পরীক্ষাগুলোতে ঠিক **নিচের ১০টি গণিতের প্যাটার্ন** থেকেই বারবার প্রশ্ন এসেছে, সাথে কিছু মানসিক দক্ষতা (Analytical/Puzzle/Clock/Sequence) যুক্ত হয়েছে।

---

## ২.১ বারবার আসা ১০টি গাণিতিক প্যাটার্ন (সূত্র ও উদাহরণ)

1. **চক্রবৃদ্ধি ও সরল মুনাফার পার্থক্য (২ বছরের জন্য):**  
   $$\text{Diff} = P \left(\frac{r}{100}\right)^2$$  
   *উদাহরণ:* $r = 8\%$ এবং ২ বছরে CI–SI পার্থক্য `192` টাকা হলে: $192 = P \times \frac{64}{10000} \implies P = 3 \times 10000 = \mathbf{30,000\text{ টাকা}}$।
2. **দাম বাড়িয়ে ছাড় দিলে নিট লাভ/ক্ষতি (%):**  
   $$\text{Net } \% = m - d - \frac{m \times d}{100}$$  
   *উদাহরণ:* `50%` দাম বাড়িয়ে `20%` ছাড় দিলে: $50 - 20 - \frac{1000}{100} = 30 - 10 = \mathbf{20\%\text{ লাভ}}$।
3. **২-সেট ভেন ডায়াগ্রাম (উভয়/কেউই না):**  
   $$\text{Total} = n(A) + n(B) - \text{Both} + \text{Neither}$$  
   *উদাহরণ:* `60` জনের মধ্যে `38` জন ইংরেজি, `30` জন আরবি, `8` জন কোনোটিই না $\implies 60 = 38 + 30 - \text{Both} + 8 \implies \text{Both} = \mathbf{16}$।
4. **নৌকা ও স্রোত:**  
   $$\text{স্থির পানিতে নৌকার বেগ} = \frac{\text{অনুকূলের বেগ} + \text{প্রতিকূলের বেগ}}{2}$$  
   *উদাহরণ:* অনুকূলে $72\text{ km} / 4\text{ h} = 18$, প্রতিকূলে $48\text{ km} / 6\text{ h} = 8 \implies \frac{18+8}{2} = \mathbf{13\text{ km/h}}$।
5. **পিতা-পুত্রের বয়স ও অনুপাত:** বর্তমান অনুপাত $3x : x$ ধরে $t$ বছর পর বা আগে শর্ত বসিয়ে $x$ বের করা। *(উদাহরণ: পিতা পুত্রের ৩ গুণ, ১২ বছর পর ২ গুণ $\implies \frac{3x+12}{x+12} = 2 \implies x = \mathbf{12}$ বছর)*।
6. **নল-চৌবাচ্চা ও সময়-কাজ:**  
   একসাথে পূর্ণ হওয়ার সময় $= \frac{a \times b}{a + b}$। *(উদাহরণ: `20` মিনিট ও `30` মিনিট $\implies \frac{600}{50} = \mathbf{12\text{ মিনিট}}$)*।
7. **বীজগাণিতিক অভেদ ও দ্বিঘাত সমীকরণ:**
   * $(a-b)^2 = (a+b)^2 - 4ab$ এবং $a^2+b^2+c^2 = (a+b+c)^2 - 2(ab+bc+ca)$।
   * $ax^2 + bx + c = 0$-এর মূলদ্বয় **সমান (Equal)** হলে নিশ্চায়ক $b^2 - 4ac = 0$। মূলদ্বয়ের পার্থক্য $1$ হলে $(r_1-r_2)^2 = p^2 - 4q = 1 \implies p^2 = 4q + 1$।
8. **লগারিদম (Logarithm):** $\log(x^a y^b) = a\log x + b\log y$। *(যদি $\log x=2, \log y=3$, তবে $\log(x^2y) = 2(2)+3 = \mathbf{7}$)*।
9. **বহুভুজ (Polygon) জ্যামিতি:**
   * অন্তঃস্থ কোণের সমষ্টি $= (n - 2) \times 180^\circ$ (পঞ্চভুজ = $540^\circ$, ষড়ভুজ = $720^\circ$)।
   * কর্ণের সংখ্যা $= \frac{n(n - 3)}{2}$। *(অন্তঃস্থ কোণ $135^\circ \implies$ বহিঃস্থ কোণ $45^\circ \implies n = \frac{360}{45} = 8 \implies \text{কর্ণ} = \frac{8 \times 5}{2} = \mathbf{20}$)*।
10. **ল.সা.গু ও অবশেষ (LCM + Remainder):** সবসময় অবশেষ $r$ থাকলে সংখ্যাটি $= k \times \text{LCM} + r$। *(যেমন `5, 6, 8`-এর LCM `120`; `120k + 4` যা `11` দ্বারা বিভাজ্য $\implies k=4$-এ $\mathbf{484}$)*।

---

## ২.২ Mental Ability ও Analytical Reasoning শর্টকাট

1. **ঘড়ির কাঁটার মধ্যবর্তী কোণ (Clock Angle):**  
   $$\theta = |30H - 5.5M|$$  
   *(যদি উত্তর $180^\circ$-এর বেশি হয়, তবে $360^\circ - \theta$ নিন)*। *উদাহরণ:* `8:25` $\implies |30(8) - 5.5(25)| = |240 - 137.5| = \mathbf{102.5^\circ}$।
2. **দিক ও দূরত্ব (Direction & Pythagoras):** উত্তর-দক্ষিণ বিয়োগ এবং পূর্ব-পশ্চিম বিয়োগ করে $\sqrt{\Delta x^2 + \Delta y^2}$। *(উদাহরণ: `5m N, 3m E, 2m S` $\implies \Delta y = 3, \Delta x = 3 \implies \sqrt{3^2+3^2} = \sqrt{18} \approx \mathbf{4.24\text{ m}}$)*।
3. **ব্যালেন্সিং/ওজন ধাঁধা (Weighing Puzzle):** $N$ টি বলের মধ্যে ১টি ভারী/হালকা বের করতে ন্যূনতম ওজন = $\lceil \log_3 N \rceil$ (যেহেতু এক পাল্লায় $3$ ভাগ করা যায়: বাম, ডান, বাইরে)। *উদাহরণ:* `8` বা `9` বল $\implies \mathbf{2\text{ বার}}$ (`3 vs 3`, তারপর `1 vs 1`)।
4. **ধারার প্রশ্ন (Number Sequence):** পরপর দুই সংখ্যার পার্থক্য দেখুন (`+4, +9, +16, +25...` বর্গ পার্থক্য অথবা $\times 2 + 1$ প্যাটার্ন)।
5. **আয়না ও পানির প্রতিবিম্ব (Mirror/Water Image):** আয়নাতে ঘড়ির সময় $= 11:60 - \text{সময়}$; পানিতে $= 18:30 - \text{সময়}$।
6. **হ্যান্ডশেক ও ম্যাচ:** $n$ জন পরস্পর হ্যান্ডশেক করলে $= \frac{n(n-1)}{2}$।

---

# অংশ ৩: General Knowledge — বাংলাদেশ, ব্যাংকিং ও আন্তর্জাতিক (১০ মার্কস)

### ৩.১ বাংলাদেশ ব্যাংক, অর্থনীতি ও ব্যাংকিং (সর্বাধিক গুরুত্বপূর্ণ)
* **বাংলাদেশ ব্যাংকের পূর্বনাম:** **State Bank of Pakistan** (প্রতিষ্ঠা: ১৬ ডিসেম্বর ১৯৭১; প্রথম গভর্নর: এ. এন. এম. হামিদুল্লাহ)।
* **Clearing House:** বাংলাদেশে সব তফসিলি ব্যাংকের ক্লিয়ারিং হাউস হিসেবে কাজ করে **বাংলাদেশ ব্যাংক**।
* **ব্যাংকিং টার্মস:** **RTGS** = *Real-Time Gross Settlement*; **CBS** = *Core Banking Solution*; **BACH / BEFTN / NPSB** = পেমেন্ট সিস্টেম।
* **প্রথম বেসরকারি ব্যাংক:** **AB Bank Limited** (১৯৮২)।
* **নিয়ন্ত্রক ও সূচক:** শেয়ারবাজার নিয়ন্ত্রক = **BSEC**; মুদ্রাস্ফীতি পরিমাপক = **CPI** (*Consumer Price Index*); বাংলাদেশ সরকারের আয়ের বৃহত্তম একক উৎস = **VAT (মূল্য সংযোজন কর)**; **ECNEC**-এর সভাপতি = **প্রধানমন্ত্রী**।
* **অর্থবছর (Fiscal Year):** ১ জুলাই – ৩০ জুন। **১০০০ টাকার নোট চালু:** ২০০৮ সালে। **বৃহত্তম বাণিজ্যিক অংশীদার:** চীন।

### ৩.২ বাংলাদেশ ও মুক্তিযুদ্ধ (মৌলিক তথ্য)
* **ঢাকা ছিল:** মুক্তিযুদ্ধের **২ নম্বর সেক্টরে**।
* **জাতিসংঘ সদস্যপদ:** **১৯৭৪ সালে** (১৩৬তম সদস্য)। **৭মার্চ / সুন্দরবন:** সুন্দরবন ১৯৯৭ সালে **UNESCO World Heritage**।
* **সর্বোচ্চ শৃঙ্গ:** তাজিংডং / সাকা হাফং / ডুমলং (পরীক্ষার অপশন অনুযায়ী সতর্ক থাকুন; ২০২৫ BB-AD কী-তে **ডুমলং** দেওয়া হয়েছিল)। **একমাত্র প্রবাল দ্বীপ:** সেন্ট মার্টিন। **বাংলাদেশ-মিয়ানমার সীমান্ত নদী:** নাফ নদী। **তিস্তা বিরোধ:** শুষ্ক মৌসুমে পানির ন্যায্য বণ্টন।
* **পাটের জিনোম রহস্য উদ্ঘাটন:** **অধ্যাপক মাকসুদুল আলম**। **সমতলের ক্ষুদ্র নৃগোষ্ঠী:** সাঁওতাল (বিরিশিরি একাডেমি = নেত্রকোনা)। **পদ্মা সেতু:** `6.15 km`।

### ৩.৩ আন্তর্জাতিক ও ২০২৫–২০২৬ সাম্প্রতিক (Recent Affairs)
* **১৩তম জাতীয় সংসদ নির্বাচন:** ২০২৬ সালে অনুষ্ঠিত।
* **ইউরোপীয় ইউনিয়নের নীতি:** **The European Green Deal** (জলবায়ু ও কার্বন নিরপেক্ষতা)।
* **নোবেল শান্তি পুরস্কার:** **২০২৪** = **Nihon Hidankyo** (জাপানি পারমাণবিক অস্ত্রবিরোধী সংস্থা) — *২০২৫/২০২৬-এর সর্বশেষ নোবেল বিজয়ীদের নামও পরীক্ষার আগের দিন একনজর দেখে নেবেন*।
* **খেলাধুলা ২০২৬:** **AFC Women's Asian Cup 2026** = *অস্ট্রেলিয়া*; **FIFA ASEAN Cup 2026** (হোস্ট সংক্রান্ত সাম্প্রতিক তথ্য); বাংলাদেশের হয়ে প্রথম **১০০ টেস্ট** = **মুশফিকুর রহিম**।
* **সদর দপ্তর ও ভূগোল:** World Bank = *Washington D.C.*, SAARC = *Kathmandu*। **সুয়েজ খাল** যুক্ত করেছে *ভূমধ্যসাগর ও লোহিত সাগর*। গভীরতম হ্রদ = *বৈকাল হ্রদ*। সরকারি রাজধানী নেই এমন দেশ = *নাউরু*। **Treaty of Westphalia (1648)** = *রাষ্ট্রের সার্বভৌমত্ব (Sovereignty of states)*। **SoftBank** = জাপানের বহুজাতিক বিনিয়োগ কোম্পানি।

---

# অংশ ৪: পরীক্ষার হলের ১০০ মিনিটের স্মার্ট স্ট্র্যাটেজি

1. **২-পাস টেকনিক (Two-Pass Rule):**
   * **প্রথম ৪০–৪৫ মিনিট (Pass 1):** কোনো ক্যালকুলেশন বা কঠিন কোড ট্রেসিংয়ে না আটকে পুরো ১০০ প্রশ্নের মধ্যে **GK (১০) + সরাসরি IT/Security/Cloud/AI/SQL/Networking (৫০–৫৫টি)** সব নিশ্চিত প্রশ্ন দাগিয়ে ফেলুন। এতে শুরুতেই `৫০–৫৫+` নিরাপদ মার্কস নিশ্চিত হবে।
   * **পরের ৪৫–৫০ মিনিট (Pass 2):** এবার শান্ত মাথায় **Math + Mental Ability (২০)** এবং IT-এর অঙ্কগুলো (Subnetting, OS Waiting Time, 2's Complement, Ohm's Law, Cosine Similarity, C Recursion ট্রেস) সমাধান করুন।
2. **নেগেটিভ মার্কিং নিয়ন্ত্রণ:** ১০০% কনফিউজিং প্রশ্ন অনুমান করে দাগাবেন না (সাধারণত প্রতি ভুলের জন্য `0.25` কাটা যায়)। ২ অপশনে নেমে আসলে তবেই ক্যালকুলেটেড রিস্ক নিন।
3. **রিভিশন ক্রম (শেষ ১ দিন):**
   1. পোর্ট নম্বর, সাবনেটিং, `AI/LLM`, `Cybersecurity` ও `Server/Cloud` টেবিল
   2. `Digital Logic` + `Basic EEE` (Parallel Resistor, Zener, Rectifier)
   3. `১০টি রিপিটেড গণিত ফর্মুলা` + ঘড়ি/দিক/ভেন ডায়াগ্রাম
   4. `বাংলাদেশ ব্যাংক & সাম্প্রতিক GK`

**শুভকামনা! শান্ত মাথায় ২-পাস ফর্মুলা মেনে পরীক্ষা দিন — সাফল্য নিশ্চিত।**
