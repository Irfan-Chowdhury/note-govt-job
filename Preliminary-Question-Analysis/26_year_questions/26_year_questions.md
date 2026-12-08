# 2026 Year Question Bank — Exam-Wise & Custom Topic-Wise Organized (with Bangla Explanations)

> **নোট:** প্রতিটি ২০২৬ পরীক্ষার তারিখ ও প্রশ্ন আলাদা রাখা হয়েছে (কোনো তারিখের প্রশ্ন অন্য তারিখের সাথে মেশানো হয়নি)। প্রতিটি পরীক্ষার ভেতরে প্রশ্নগুলো আপনার দেওয়া ১৫টি টপিকের ক্রম অনুযায়ী সাজিয়ে ধারাবাহিকভাবে নম্বর দেওয়া হয়েছে।

---

## Latest: AME (Combined Bank - 27.11.2026) — 100 Questions

### Data Structures, Algorithms & Theory of Computation (1)

<span style="color: #1D4ED8;">**Q1. Which algorithm explores a graph level by level?**</span>
* A. DFS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. BFS**</span>
* C. Greedy search
* D. Backtracking

> **ব্যাখ্যা:** **BFS (Breadth-First Search)** অ্যালগরিদম গ্রাফ বা ট্রি-র শুরুর নোড (root) থেকে যাত্রা করে প্রথমে এর সব সরাসরি প্রতিবেশী নোড (Level 1) ঘুরে দেখে, তারপর তার পরের স্তরের নোডগুলোতে (Level 2) যায়—অর্থাৎ এটি **স্তর অনুযায়ী (level by level)** অনুসন্ধান করে। এটি বাস্তবায়নের জন্য **Queue** ডেটা স্ট্রাকচার ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **DFS (Depth-First Search):** পাশাপাশি সব স্তর না দেখে একটি পথ ধরে একদম শেষ গভীরতা পর্যন্ত চলে যায়, তারপর ফিরে আসে (Stack ব্যবহার করে)।
> * **Greedy search:** প্রতিটি ধাপে তাৎক্ষণিকভাবে যেটা সবচেয়ে ভালো মনে হয় সেই পথ বেছে নেয়।
> * **Backtracking:** সব সম্ভাব্য সমাধান পরীক্ষা করতে করতে কোনো পথে ব্যর্থ হলে আগের ধাপে ফিরে গিয়ে অন্য পথ চেষ্টা করে।

### Web Technologies & APIs (1)

<span style="color: #1D4ED8;">**Q2. Which data format is commonly used in REST API communication?**</span>
* A. CSV
* B. XML
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. JSON**</span>
* D. BSON

> **ব্যাখ্যা:** আধুনিক **REST API** যোগাযোগে সার্ভার ও ক্লায়েন্টের মধ্যে ডেটা আদান-প্রদানের জন্য **JSON (JavaScript Object Notation)** সবচেয়ে বেশি ব্যবহৃত হয়, কারণ এটি হালকা (lightweight), মানুষ ও মেশিন উভয়ের জন্য পড়া সহজ এবং JavaScript ও প্রায় সব আধুনিক প্রোগ্রামিং ভাষায় সহজে পার্স করা যায়। **উদাহরণ:** ব্যাংকের মোবাইল অ্যাপ থেকে ব্যালেন্স চেক করলে API উত্তর দেয় `{"account": "101", "balance": 50000}` আকারের JSON ফরম্যাটে।

> **অন্যান্য অপশনের কাজ:**
> * **CSV (Comma-Separated Values):** কমা-সেপারেটেড টেবিল ডেটা (মূলত স্প্রেডশিট ও এক্সপোর্ট/ইমপোর্টে ব্যবহৃত, নেস্টেড API (Application Programming Interface) ডেটার জন্য উপযুক্ত নয়)।
> * **XML (eXtensible Markup Language):** আগে SOAP (Simple Object Access Protocol) ওয়েব সার্ভিসে বেশি ব্যবহৃত হতো; ট্যাগ বেশি থাকায় JSON (JavaScript Object Notation)-এর চেয়ে ভারী।
> * **BSON (Binary JSON):** বাইনারি JSON (JavaScript Object Notation), যা মূলত MongoDB ডেটাবেজের ভেতরে ডেটা স্টোর করার জন্য ব্যবহৃত হয়।

### Computer Networks & Data Communication (17)

<span style="color: #1D4ED8;">**Q3. Which OSI layer is responsible for logical addressing and routing?**</span>
* A. Data Link layer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Network layer**</span>
* C. Transport layer
* D. Session layer

> **ব্যাখ্যা:** OSI মডেলের ৭টি স্তরের মধ্যে **Network layer (Layer 3)** ডিভাইসগুলোকে লজিক্যাল অ্যাড্রেস (IP Address) প্রদান করে এবং এক নেটওয়ার্ক থেকে আরেক নেটওয়ার্কে ডেটা প্যাকেট যাওয়ার সেরা পথ নির্ধারণ বা **Routing** করে (যেমন Router)। **উদাহরণ:** এক শহর থেকে আরেক শহরে চিঠি পাঠাতে পোস্ট অফিস যেমন ঠিকানা দেখে পথ ঠিক করে, Network layer-ও IP দেখে ডেটা পাঠায়।

> **অন্যান্য অপশনের কাজ:**
> * **Data Link layer (Layer 2):** একই লোকাল নেটওয়ার্কে MAC (Media Access Control) address (Physical addressing) ব্যবহার করে Frame ডেলিভারি করে (যেমন Switch)।
> * **Transport layer (Layer 4):** প্রসেস-টু-প্রসেস ডেটা ডেলিভারি, সেগমেন্টেশন, ফ্লো কন্ট্রোল ও এরর রিকভারি (TCP/UDP (Transmission Control Protocol / User Datagram Protocol)) করে।
> * **Session layer (Layer 5):** দুটি অ্যাপ্লিকেশনের মধ্যে সেশন বা সংযোগ স্থাপন, নিয়ন্ত্রণ ও সমাপ্ত করে।

<span style="color: #1D4ED8;">**Q4. What is the default port number of HTTPS?**</span>
* A. 22
* B. 80
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 443**</span>
* D. 25

> **ব্যাখ্যা:** **HTTPS (Hypertext Transfer Protocol Secure)**-এর ডিফল্ট পোর্ট নম্বর হলো **443**। এটি TLS/SSL এনক্রিপশন ব্যবহার করে ওয়েব ব্রাউজার ও সার্ভারের মধ্যে নিরাপদ যোগাযোগ নিশ্চিত করে। **উদাহরণ:** যেকোনো ব্যাংকের ওয়েবসাইট বা ইন্টারনেট ব্যাংকিং ব্যবহারের সময় ব্রাউজার অদৃশ্যভাবে `443` পোর্ট দিয়ে এনক্রিপ্টেড সংযোগ তৈরি করে।

> **অন্যান্য অপশনের কাজ:**
> * **22:** **SSH (Secure Shell)** এবং SFTP (SSH File Transfer Protocol)-এর ডিফল্ট পোর্ট।
> * **80:** সাধারণ **HTTP** (এনক্রিপশন ছাড়া ওয়েব ট্রাফিক)-এর ডিফল্ট পোর্ট।
> * **25:** **SMTP (Simple Mail Transfer Protocol)**-এর ডিফল্ট পোর্ট (ইমেইল পাঠানোর জন্য)।

<span style="color: #1D4ED8;">**Q5. Which protocol automatically assigns IP addresses to network devices?**</span>
* A. DNS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. DHCP**</span>
* C. SMTP
* D. FTP

> **ব্যাখ্যা:** **DHCP (Dynamic Host Configuration Protocol)** নেটওয়ার্কে যুক্ত প্রতিটি ডিভাইসকে (পিসি, ফোন, প্রিন্টার) ম্যানুয়ালি সেট না করেই স্বয়ংক্রিয়ভাবে **IP address**, Subnet Mask, Default Gateway এবং DNS Server-এর তথ্য সরবরাহ করে। **উদাহরণ:** অফিসে বা বাসায় Wi-Fi-তে ফোন কানেক্ট করার সাথে সাথেই ইন্টারনেট চালু হয়ে যাওয়ার পেছনে রাউটারের DHCP সার্ভার কাজ করে।

> **অন্যান্য অপশনের কাজ:**
> * **DNS (Domain Name System):** ডোমেইন নামকে (যেমন `google.com`) IP (Internet Protocol) address-এ রূপান্তর করে।
> * **SMTP (Simple Mail Transfer Protocol):** এক সার্ভার থেকে আরেক সার্ভারে ইমেইল পাঠানোর প্রোটোকল।
> * **FTP (File Transfer Protocol):** নেটওয়ার্কের মাধ্যমে ফাইল আপলোড ও ডাউনলোড করার প্রোটোকল।

<span style="color: #1D4ED8;">**Q6. How many usable host addresses are available in a conventional IPv4 /27 subnet?**</span>
* A. 14
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 30**</span>
* C. 32
* D. 62

> **ব্যাখ্যা:** একটি IPv4 `/27` সাবনেটে মোট ব্যবহারযোগ্য হোস্ট অ্যাড্রেস সংখ্যা বের করার **ধাপে ধাপে হিসাব:**
> ১. একটি IPv4 অ্যাড্রেস মোট **32 বিটের** হয়।
> ২. `/27` মানে প্রথম **27 বিট** হলো Network অংশ।
> ৩. তাহলে Host অংশের জন্য বাকি থাকে = $32 - 27 = 5\text{ বিট}$।
> ৪. 5 বিট দিয়ে মোট IP তৈরি করা যায় = $2^5 = 32\text{টি}$।
> ৫. প্রথম IP (Network Address) এবং শেষ IP (Broadcast Address) ডিভাইসকে দেওয়া যায় না, তাই $2$ বিয়োগ করতে হবে।
> ৬. **ব্যবহারযোগ্য হোস্ট সংখ্যা** = $32 - 2 = \mathbf{30\text{টি}}$।
> **উদাহরণ:** ব্যাংকের একটি ছোট শাখায় ২৫টি কম্পিউটারের জন্য `/27` সাবনেট নিলে ৩০টি হোস্ট পাওয়া যাবে, যা যথেষ্ট।

<span style="color: #1D4ED8;">**Q7. Which command is commonly used to test network connectivity between two hosts?**</span>
* A. format
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. ping**</span>
* C. chkdsk
* D. netstat

> **ব্যাখ্যা:** নেটওয়ার্কে দুটি ডিভাইস বা হোস্টের মধ্যে সংযোগ (connectivity) ঠিক আছে কি না তা পরীক্ষা করার সবচেয়ে প্রচলিত কমান্ড হলো **`ping`**। এটি লক্ষ্য ডিভাইসে ICMP Echo Request পাঠায় এবং Echo Reply এলে বোঝা যায় সংযোগ সচল আছে। **উদাহরণ:** ইন্টারনেট কাজ না করলে প্রথমে `ping 8.8.8.8` বা রাউটারের IP পিং করে দেখা হয় সংযোগ পাচ্ছে কি না।

> **অন্যান্য অপশনের কাজ:**
> * **format:** হার্ডডিস্ক বা পেনড্রাইভ মুছে নতুন ফাইল সিস্টেম তৈরি করার কমান্ড।
> * **chkdsk:** Windows-এ ডিস্কের ফাইল সিস্টেম ও ব্যাড সেক্টর পরীক্ষা ও মেরামতের কমান্ড।
> * **netstat:** সিস্টেমের সচল নেটওয়ার্ক কানেকশন, রাউটিং টেবিল ও ওপেন পোর্ট দেখায়।

<span style="color: #1D4ED8;">**Q8. Which protocol translates domain names into IP addresses?**</span>
* A. FTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. DNS**</span>
* C. SNMP
* D. SSH

> **ব্যাখ্যা:** **DNS (Domain Name System)** মানুষের মনে রাখার উপযোগী ডোমেইন নামকে (যেমন `bb.org.bd`) কম্পিউটারের বোঝার উপযোগী **IP address**-এ রূপান্তর করে। এটিকে ইন্টারনেটের ফোনবুক বলা হয়। **উদাহরণ:** ফোনের কন্টাক্টে বন্ধুর নাম টিপলে যেমন ফোন নম্বর ডায়াল হয়, ব্রাউজারে ওয়েবসাইটের নাম লিখলে DNS তার IP খুঁজে বের করে।

> **অন্যান্য অপশনের কাজ:**
> * **FTP (File Transfer Protocol):** নেটওয়ার্কে ফাইল আদান-প্রদানের প্রোটোকল।
> * **SNMP (Simple Network Management Protocol):** নেটওয়ার্ক ডিভাইস (রাউটার, সুইচ, সার্ভার) মনিটর ও পরিচালনা করার প্রোটোকল।
> * **SSH (Secure Shell):** দূরবর্তী সার্ভার বা ডিভাইসে নিরাপদে এনক্রিপ্টেড কমান্ড-লাইন লগইনের প্রোটোকল।

<span style="color: #1D4ED8;">**Q9. Which IPv4 address belongs to a private IP address range?**</span>
* A. 8.8.8.8
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 172.20.10.5**</span>
* C. 203.0.113.10
* D. 1.1.1.1

> **ব্যাখ্যা:** RFC 1918 অনুযায়ী ইন্টারনেটে সরাসরি রাউট হয় না এমন তিনটি **Private IPv4 রেঞ্জ** নির্ধারিত আছে:
> * Class A: `10.0.0.0` – `10.255.255.255` (`/8`)
> * Class B: `172.16.0.0` – `172.31.255.255` (`/12`)
> * Class C: `192.168.0.0` – `192.168.255.255` (`/16`)
> প্রদত্ত **`172.20.10.5`** অ্যাড্রেসটি Class B প্রাইভেট রেঞ্জ (`172.16.0.0` থেকে `172.31.255.255`)-এর ভেতরে পড়ে। **উদাহরণ:** অফিস বা বাসার LAN-এর ভেতরের কম্পিউটারগুলোতে এমন প্রাইভেট IP দেওয়া হয়।

> **অন্যান্য অপশনের কাজ:**
> * **8.8.8.8:** এটি Google-এর পাবলিক DNS (Domain Name System) সার্ভারের **Public IP (Internet Protocol)**।
> * **203.0.113.10:** এটি ডকুমেন্টেশন ও উদাহরণের জন্য সংরক্ষিত (TEST-NET-3) **Public IP (Internet Protocol)** ব্লকের অংশ, প্রাইভেট নয়।
> * **1.1.1.1:** এটি Cloudflare-এর পাবলিক DNS (Domain Name System) সার্ভারের **Public IP (Internet Protocol)**।

<span style="color: #1D4ED8;">**Q10. Which small-form-factor fiber connector is commonly used in SFP/SFP+ transceivers?**</span>
* A. ST
* B. SC
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. LC**</span>
* D. BNC

> **ব্যাখ্যা:** **LC (Lucent Connector)** হলো একটি ছোট আকারের (Small Form-Factor বা SFF) ফাইবার অপটিক কানেক্টর, যাতে পিন-ল্যাচ (push-pull latch) থাকে। আকারে ছোট হওয়ায় উচ্চ ঘনত্বের নেটওয়ার্ক সুইচের **SFP / SFP+ ট্রান্সসিভারে** এটি সবচেয়ে বেশি ব্যবহৃত হয়। **উদাহরণ:** ডেটা সেন্টারের ফাইবার সুইচে এক পোর্টে পাশাপাশি দুটি ফাইবার ক্যাবল লাগানোর জন্য LC ডুপ্লেক্স কানেক্টর ব্যবহার হয়।

> **অন্যান্য অপশনের কাজ:**
> * **ST (Straight Tip):** পুরনো বায়োনেট-লক (টুইস্ট করে আটকানো) ফাইবার কানেক্টর, আকারে বড়।
> * **SC (Subscriber/Square Connector):** বর্গাকার ও তুলনামূলক বড় ফাইবার কানেক্টর (সাধারণত বাসাবাড়ির FTTH ONU-তে দেখা যায়)।
> * **BNC:** ফাইবার নয়, বরং কো-অ্যাক্সিয়াল (coaxial) তামার ক্যাবলের কানেক্টর (যেমন সিসিটিভি ক্যামেরায় ব্যবহৃত হয়)।

<span style="color: #1D4ED8;">**Q11. Which VPN protocol uses UDP-based tunneling and modern cryptography with a relatively small codebase?**</span>
* A. PPTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. WireGuard**</span>
* C. Telnet
* D. FTP

> **ব্যাখ্যা:** **WireGuard** হলো আধুনিক, অত্যন্ত দ্রুত ও হালকা ওপেন-সোর্স **VPN প্রোটোকল**। এটি **UDP** টানেলিং এবং আধুনিক ক্রিপ্টোগ্রাফি (যেমন ChaCha20, Curve25519) ব্যবহার করে এবং এর কোডবেজ মাত্র কয়েক হাজার লাইনের (খুব ছোট ও সহজে অডিটযোগ্য)। **উদাহরণ:** পুরনো OpenVPN বা IPsec-এর চেয়ে দ্রুত ও কম ব্যাটারি খরচে মোবাইলে বা ক্লাউডে নিরাপদ VPN কানেকশন তৈরি করতে WireGuard জনপ্রিয়।

> **অন্যান্য অপশনের কাজ:**
> * **PPTP:** খুবই পুরনো ও নিরাপত্তায় দুর্বল (broken) VPN (Virtual Private Network) প্রোটোকল, বর্তমানে ব্যবহার নিরুৎসাহিত করা হয়।
> * **Telnet:** কোনো VPN (Virtual Private Network) নয়; এটি আন-এনক্রিপ্টেড রিমোট কমান্ড-লাইন প্রোটোকল।
> * **FTP (File Transfer Protocol):** ফাইল ট্রান্সফার প্রোটোকল, VPN (Virtual Private Network) টানেল তৈরি করে না।

<span style="color: #1D4ED8;">**Q12. Which connector is commonly used for a wired Ethernet network connection?**</span>
* A. VGA
* B. HDMI
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. RJ-45**</span>
* D. PS/2

> **ব্যাখ্যা:** তারযুক্ত (Wired) Ethernet নেটওয়ার্কে টুইস্টেড-পেয়ার ক্যাবলের (যেমন Cat5e, Cat6) মাথায় ৮-পিনের যে কানেক্টর লাগানো থাকে, তাকে **RJ-45 (Registered Jack 45)** বলে। এটি পিসি, রাউটার ও নেটওয়ার্ক সুইচের LAN পোর্টে যুক্ত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **VGA (Video Graphics Array):** মনিটর বা প্রজেক্টরে অ্যানালগ ভিডিও সংযোগের পুরনো ১৫-পিনের কানেক্টর।
> * **HDMI (High-Definition Multimedia Interface):** মনিটর বা টিভিতে একই সাথে হাই-ডেফিনিশন ডিজিটাল ভিডিও ও অডিও পাঠানোর কানেক্টর।
> * **PS/2:** পুরনো কম্পিউটারে কিবোর্ড (বেগুনি) ও মাউস (সবুজ) লাগানোর গোল ৬-পিনের পোর্ট।

<span style="color: #1D4ED8;">**Q13. Which protocol is used to retrieve email from a mail server?**</span>
* A. SMTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. POP3**</span>
* C. ARP
* D. DHCP

> **ব্যাখ্যা:** **POP3 (Post Office Protocol version 3)** হলো মেইল সার্ভার থেকে ব্যবহারকারীর ইমেইল ক্লায়েন্টে (যেমন Outlook/Thunderbird) ইমেইল ডাউনলোড বা সংগ্রহ (retrieve) করার প্রোটোকল (ডিফল্ট পোর্ট `110`, সুরক্ষিত `995`)। (একই কাজে আরও আধুনিক **IMAP** প্রোটোকলও ব্যবহৃত হয়।) **উদাহরণ:** চিঠি পাঠাতে যেমন ডাকঘরে যেতে হয় (SMTP), আর নিজের ডাকবাক্স থেকে চিঠি তুলে আনতে POP3 কাজ করে।

> **অন্যান্য অপশনের কাজ:**
> * **SMTP (Simple Mail Transfer Protocol):** ইমেইল **পাঠানোর (send/relay)** প্রোটোকল, রিট্রিভ করার নয়।
> * **ARP (Address Resolution Protocol):** স্থানীয় নেটওয়ার্কে IP (Internet Protocol) অ্যাড্রেস থেকে MAC (Media Access Control) অ্যাড্রেস খুঁজে বের করে।
> * **DHCP (Dynamic Host Configuration Protocol):** নেটওয়ার্ক ডিভাইসকে স্বয়ংক্রিয়ভাবে IP (Internet Protocol) অ্যাড্রেস বরাদ্দ দেয়।

<span style="color: #1D4ED8;">**Q14. Which protocol resolves an IPv4 address to a MAC address on a local network?**</span>
* A. DNS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. ARP**</span>
* C. DHCP
* D. Default gateway

> **ব্যাখ্যা:** একই লোকাল নেটওয়ার্কে (LAN) ডেটা পাঠানোর জন্য প্রেরক ডিভাইস যদি গন্তব্যের **IPv4 address** জানে কিন্তু ফিজিক্যাল **MAC address** না জানে, তখন **ARP (Address Resolution Protocol)** পুরো নেটওয়ার্কে ব্রডকাস্ট করে ওই IP-এর মালিকের MAC address খুঁজে বের করে। **উদাহরণ:** ক্লাসরুমে নাম ধরে ডেকে (IP) ছাত্রের বসার সিট নম্বর (MAC) জেনে নেওয়ার মতো।

> **অন্যান্য অপশনের কাজ:**
> * **DNS (Domain Name System):** ডোমেইন নামকে (যেমন `example.com`) IP (Internet Protocol) অ্যাড্রেসে রূপান্তর করে।
> * **DHCP (Dynamic Host Configuration Protocol):** ডিভাইসকে স্বয়ংক্রিয়ভাবে IP (Internet Protocol) অ্যাড্রেস প্রদান করে।
> * **Default gateway:** এটি কোনো প্রোটোকল নয়, বরং লোকাল নেটওয়ার্কের বাইরে ডেটা পাঠানোর জন্য রাউটারের IP (Internet Protocol) অ্যাড্রেস।

<span style="color: #1D4ED8;">**Q15. Which protocol is used by the ping utility to test network reachability?**</span>
* A. FTP
* B. HTTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. ICMP**</span>
* D. SMTP

> **ব্যাখ্যা:** **`ping`** টুল নেটওয়ার্কের কোনো হোস্ট চালু বা পৌঁছানোর যোগ্য (reachable) কি না তা পরীক্ষা করতে **ICMP (Internet Control Message Protocol)** ব্যবহার করে। এটি গন্তব্যে *ICMP Echo Request* পাঠায় এবং ফিরে আসা *ICMP Echo Reply* থেকে সময় (latency/RTT) ও প্যাকেট লস হিসাব করে। **উদাহরণ:** সার্ভার ডাউন কি না তা যাচাই করতে আমরা যে `ping` করি, তা পেছনে ICMP প্যাকেট পাঠায়।

> **অন্যান্য অপশনের কাজ:**
> * **FTP (File Transfer Protocol):** নেটওয়ার্কে ফাইল আদান-প্রদান করার প্রোটোকল।
> * **HTTP (HyperText Transfer Protocol):** ওয়েবপেজ ও API (Application Programming Interface) ডেটা আদান-প্রদানের প্রোটোকল।
> * **SMTP (Simple Mail Transfer Protocol):** ইমেইল পাঠানোর প্রোটোকল।

<span style="color: #1D4ED8;">**Q16. Which port is used by DNS by default?**</span>
* A. 25
* B. 80
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 53**</span>
* D. 110

> **ব্যাখ্যা:** **DNS (Domain Name System)** ডিফল্টভাবে **পোর্ট 53** ব্যবহার করে। সাধারণ DNS কুয়েরির (domain থেকে IP খোঁজা) জন্য দ্রুতগতির **UDP পোর্ট 53** এবং বড় ডেটা বা Zone Transfer-এর জন্য **TCP পোর্ট 53** ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **25:** **SMTP** (ইমেইল পাঠানো)-এর ডিফল্ট পোর্ট।
> * **80:** **HTTP** (সাধারণ ওয়েব ব্রাউজিং)-এর ডিফল্ট পোর্ট।
> * **110:** **POP3** (ইমেইল সংগ্রহ করা)-এর ডিফল্ট পোর্ট।

<span style="color: #1D4ED8;">**Q17. Which protocol is commonly used to synchronize network device clocks?**</span>
* A. SMTP
* B. LDAP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. NTP**</span>
* D. TFTP

> **ব্যাখ্যা:** **NTP (Network Time Protocol)** (UDP পোর্ট `123`) নেটওয়ার্কের সব কম্পিউটার, সার্ভার, রাউটার ও সুইচের ঘড়ির সময়কে কেন্দ্রীয় টাইম সার্ভারের সাথে মিলিয়ে একরকম (synchronize) রাখে। **উদাহরণ:** ব্যাংকের বিভিন্ন শাখা ও সার্ভারের লগ ও ট্রানজ্যাকশন টাইমস্ট্যাম্প যেন ঠিক একই সময় দেখায় (অডিট ও সিকিউরিটির জন্য), সেজন্য NTP অপরিহার্য।

> **অন্যান্য অপশনের কাজ:**
> * **SMTP (Simple Mail Transfer Protocol):** ইমেইল পাঠানোর প্রোটোকল।
> * **LDAP:** ডিরেক্টরি সার্ভিস (যেমন Active Directory) থেকে ইউজার ও তথ্য খোঁজা/অথেনটিকেশন করার প্রোটোকল।
> * **TFTP (Trivial File Transfer Protocol):** অথেনটিকেশন ছাড়াই সাধারণ ও ছোট ফাইল (যেমন রাউটারের ফার্মওয়্যার/বুট ফাইল) স্থানান্তরের হালকা প্রোটোকল।

<span style="color: #1D4ED8;">**Q18. Which protocol is commonly used for secure site-to-site VPN connectivity?**</span>
* A. DHCP
* B. HTTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. IPsec**</span>
* D. ARP

> **ব্যাখ্যা:** **IPsec (Internet Protocol Security)** হলো নেটওয়ার্ক লেয়ারের (Layer 3) একটি শক্তিশালী সিকিউরিটি প্রোটোকল স্যুট, যা পাবলিক ইন্টারনেটের ওপর দিয়ে দুটি ভিন্ন অফিস বা ডেটা সেন্টারের মধ্যে এনক্রিপ্টেড **Site-to-Site VPN** টানেল তৈরি করতে সবচেয়ে বেশি ব্যবহৃত হয়। **উদাহরণ:** ব্যাংকের প্রধান কার্যালয়ের নেটওয়ার্কের সাথে ঢাকার বাইরের শাখা অফিসের নেটওয়ার্ক নিরাপদভাবে যুক্ত করতে উভয় রাউটারের মাঝে IPsec VPN টানেল করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **DHCP (Dynamic Host Configuration Protocol):** ডিভাইসকে স্বয়ংক্রিয়ভাবে IP (Internet Protocol) অ্যাড্রেস দেয়।
> * **HTTP (HyperText Transfer Protocol):** ওয়েব ব্রাউজিং প্রোটোকল, VPN (Virtual Private Network) টানেল তৈরি করে না।
> * **ARP (Address Resolution Protocol):** স্থানীয় নেটওয়ার্কে IP (Internet Protocol) থেকে MAC (Media Access Control) অ্যাড্রেস খুঁজে বের করে।

<span style="color: #1D4ED8;">**Q19. Which technology delivers content and applications through geographically distributed servers?**</span>
* A. DHCP
* B. VLAN
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. CDN**</span>
* D. RAID

> **ব্যাখ্যা:** **CDN (Content Delivery Network)** হলো ভৌগোলিকভাবে বিশ্বের বিভিন্ন স্থানে ছড়িয়ে থাকা প্রক্সি সার্ভারের (Edge Servers) একটি নেটওয়ার্ক, যা ওয়েবসাইটের ছবি, ভিডিও, CSS/JS ফাইল ক্যাশ করে রাখে। ফলে ব্যবহারকারী মূল সার্ভারের বদলে তার সবচেয়ে কাছের সার্ভার থেকে দ্রুত কন্টেন্ট পায় এবং মূল সার্ভারের চাপ কমে। **উদাহরণ:** YouTube বা কোনো নিউজ পোর্টালের সার্ভার আমেরিকায় থাকলেও ঢাকার ব্যবহারকারী Cloudflare/Akamai-এর ঢাকা বা সিঙ্গাপুর Edge সার্ভার থেকে মুহূর্তেই ভিডিও বা পেজ লোড করতে পারেন।

> **অন্যান্য অপশনের কাজ:**
> * **DHCP (Dynamic Host Configuration Protocol):** লোকাল নেটওয়ার্কে স্বয়ংক্রিয়ভাবে IP (Internet Protocol) অ্যাড্রেস বরাদ্দ দেয়।
> * **VLAN (Virtual Local Area Network):** একটি ফিজিক্যাল সুইচকে লজিক্যালি একাধিক আলাদা নেটওয়ার্কে ভাগ করে।
> * **RAID (Redundant Array of Independent Disks):** একাধিক হার্ডডিস্ক যুক্ত করে স্টোরেজের গতি বা নিরাপত্তা বাড়ায়।

### Database Management Systems (DBMS & SQL) (2)

<span style="color: #1D4ED8;">**Q20. Which technique distributes database data across multiple nodes?**</span>
* A. Normalization
* B. Caching
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Sharding**</span>
* D. Indexing

> **ব্যাখ্যা:** **Sharding** হলো একটি বিশাল ডেটাবেজকে (horizontal partitioning-এর মাধ্যমে) ছোট ছোট অংশে ভাগ করে একাধিক আলাদা সার্ভার বা নোডে (nodes) ছড়িয়ে রাখা। প্রতিটি নোডে ডেটার একটি নির্দিষ্ট অংশ থাকে বলে একটি সার্ভারের ওপর অতিরিক্ত চাপ পড়ে না। **উদাহরণ:** একটি ব্যাংকের ১০ কোটি গ্রাহকের তথ্য এক সার্ভারে না রেখে গ্রাহক আইডি অনুযায়ী ৪টি আলাদা ডেটাবেজ সার্ভারে ভাগ করে রাখা।

> **অন্যান্য অপশনের কাজ:**
> * **Normalization:** ডেটাবেজ টেবিলের অপ্রয়োজনীয় পুনরাবৃত্তি (redundancy) দূর করে ডেটাকে সুসংগঠিত করা।
> * **Caching:** বারবার ব্যবহৃত ডেটা দ্রুত পাওয়ার জন্য RAM (Random Access Memory) বা দ্রুতগতির মেমোরিতে (যেমন Redis) সাময়িকভাবে জমা রাখা।
> * **Indexing:** বইয়ের সূচিপত্রের মতো ডেটাবেজ থেকে নির্দিষ্ট রেকর্ড দ্রুত খুঁজে বের করার ডেটা স্ট্রাকচার।

<span style="color: #1D4ED8;">**Q21. Which SQL command removes records from a table?**</span>
* A. ALTER
* B. DROP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. DELETE**</span>
* D. REMOVE

> **ব্যাখ্যা:** SQL-এ কোনো টেবিল থেকে নির্দিষ্ট সারি বা রেকর্ড (rows/records) মুছে ফেলার জন্য **`DELETE`** কমান্ড (DML) ব্যবহার করা হয়—যেমন `DELETE FROM customers WHERE id = 5;`। এতে টেবিলের কাঠামো ঠিক থাকে, কেবল ডেটা বা রেকর্ড মুছে যায়। **উদাহরণ:** ব্যাংকিং ডেটাবেজে কোনো ভুল বা ডুপ্লিকেট লেনদেনের সারি মুছতে `DELETE` ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **ALTER:** টেবিলের কাঠামো পরিবর্তন করে (যেমন নতুন কলাম যোগ বা বাদ দেওয়া)।
> * **DROP:** পুরো টেবিল বা ডেটাবেজকেই কাঠামোসহ চিরতরে মুছে ফেলে (DDL (Data Definition Language))।
> * **REMOVE:** এটি স্ট্যান্ডার্ড SQL (Structured Query Language)-এ টেবিলের রেকর্ড মোছার কোনো কমান্ড নয়।

### Operating Systems & System Administration (18)

<span style="color: #1D4ED8;">**Q22. Which technique helps prevent starvation in priority scheduling?**</span>
* A. Thrashing
* B. Spooling
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Aging**</span>
* D. Swapping

> **ব্যাখ্যা:** Priority Scheduling-এ কম অগ্রাধিকার (low-priority) পাওয়া প্রসেসগুলো দীর্ঘক্ষণ অপেক্ষা করেও CPU না পেতে পারে—একে **Starvation** বলে। **Aging** হলো এমন একটি কৌশল যেখানে একটি প্রসেস যত বেশি সময় অপেক্ষা করে, তার priority ধীরে ধীরে বাড়িয়ে দেওয়া হয়, যাতে একসময় সেটি অবশ্যই CPU পায়। **উদাহরণ:** ব্যাংকের কাউন্টারে ভিআইপি গ্রাহকদের কারণে একজন সাধারণ গ্রাহক অনেকক্ষণ দাঁড়িয়ে থাকলে নির্দিষ্ট সময় পর তাকে অগ্রাধিকার দিয়ে সেবা দেওয়া।

> **অন্যান্য অপশনের কাজ:**
> * **Thrashing:** মেমোরি (RAM (Random Access Memory)) কম থাকায় সিস্টেম আসল কাজের চেয়ে ডিস্ক থেকে পেজ অদলবদল (page fault) করতেই বেশি সময় নষ্ট করে।
> * **Spooling:** প্রিন্টারের মতো ধীরগতির ডিভাইসে পাঠানোর আগে ডেটা বাফারে/ডিস্কে সিরিয়াল অনুযায়ী জমা রাখা।
> * **Swapping:** মেমোরি খালি করতে কোনো প্রসেসকে সাময়িকভাবে RAM (Random Access Memory) থেকে ডিস্কে (Swap space) সরিয়ে নেওয়া ও পরে ফেরত আনা।

<span style="color: #1D4ED8;">**Q23. Which condition is necessary for deadlock?**</span>
* A. Preemption
* B. Resource sharing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Circular wait**</span>
* D. CPU utilization

> **ব্যাখ্যা:** **Deadlock** ঘটার জন্য ৪টি শর্ত (Coffman Conditions) একই সাথে পূরণ হওয়া আবশ্যক: (১) Mutual Exclusion, (২) Hold and Wait, (৩) No Preemption এবং (৪) **Circular Wait**। Circular Wait মানে প্রসেসগুলো একটি বৃত্তাকার চক্রে একে অপরের দখল করা রিসোর্সের জন্য অপেক্ষা করতে থাকে। **উদাহরণ:** প্রসেস A প্রিন্টার ধরে রেখে স্ক্যানার চাইছে, আর প্রসেস B স্ক্যানার ধরে রেখে প্রিন্টার চাইছে—ফলে কেউই কাজ শেষ করতে পারছে না।

| Condition | সহজ অর্থ |
|---|---|
| Mutual Exclusion | একটি Resource একজনই ব্যবহার করবে |
| Hold and Wait | একটি Resource ধরে রেখে অন্যটির জন্য অপেক্ষা |
| No Preemption | জোর করে Resource কেড়ে নেওয়া যাবে না |
| Circular Wait | একে অপরের Resource-এর জন্য চক্রাকারে অপেক্ষা |

> **অন্যান্য অপশনের কাজ:**
> * **Preemption:** জোরপূর্বক রিসোর্স কেড়ে নেওয়ার সুযোগ থাকলে Deadlock তৈরি হতে পারে না (Deadlock-এর শর্ত হলো **No** Preemption)।
> * **Resource sharing:** সবাই একসাথে রিসোর্স ব্যবহার করতে পারলে কাড়াকাড়ি বা Mutual Exclusion থাকে না, তাই Deadlock হয় না।
> * **CPU (Central Processing Unit) utilization:** CPU কত শতাংশ সময় কাজ করছে তার পরিমাপ, এটি Deadlock-এর শর্ত নয়।

<span style="color: #1D4ED8;">**Q24. Which memory allocation strategy selects the smallest free block that fits a request?**</span>
* A. First Fit
* B. Worst Fit
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Best Fit**</span>
* D. Next Fit

> **ব্যাখ্যা:** মেমোরি ম্যানেজমেন্টে **Best Fit** পদ্ধতিতে পুরো ফ্রি মেমোরি তালিকা খুঁজে এমন **সবচেয়ে ছোট ফাঁকা ব্লক (smallest free block)** বেছে নেওয়া হয়, যাতে অনুরোধকৃত মেমোরিটি ঠিকমতো এঁটে যায়। এতে মেমোরির অপচয় (internal fragmentation) তুলনামূলক কম হয়। **উদাহরণ:** আপনার কাছে 50 MB, 20 MB ও 12 MB-এর তিনটি ফাঁকা জায়গা থাকলে 10 MB ফাইল রাখার জন্য Best Fit বেছে নেবে 12 MB-এর জায়গাটি।

> **অন্যান্য অপশনের কাজ:**
> * **First Fit:** শুরু থেকে খুঁজতে গিয়ে প্রথমে যে ফাঁকা ব্লকে জায়গা হবে, সেটিই বরাদ্দ দেয় (দ্রুততম)।
> * **Worst Fit:** সবসময় সবচেয়ে বড় ফাঁকা ব্লকটি বেছে নেয়, যাতে বাকি থাকা অংশ বড় থাকে।
> * **Next Fit:** First Fit-এর মতোই, তবে শুরু থেকে না খুঁজে সর্বশেষ যেখানে মেমোরি দেওয়া হয়েছিল তার পরের অবস্থান থেকে খোঁজা শুরু করে।

<span style="color: #1D4ED8;">**Q25. What is the primary function of POST (Power-On Self-Test)?**</span>
* A. Load the operating system
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Check hardware components during startup**</span>
* C. Format the hard disk
* D. Update BIOS

> **ব্যাখ্যা:** কম্পিউটারের পাওয়ার বাটন চাপার সাথে সাথেই BIOS/UEFI প্রথমে **POST (Power-On Self-Test)** চালায়। এর মূল কাজ হলো সিস্টেম চালু হওয়ার সময় CPU, RAM, গ্রাফিক্স কার্ড, কিবোর্ড ও স্টোরেজের মতো হার্ডওয়্যার যন্ত্রাংশ ঠিকঠাক কাজ করছে কি না তা পরীক্ষা করা। কোনো সমস্যা পেলে এটি স্ক্রিনে এরর বা বিপ সাউন্ড (beep code) দেয়। **উদাহরণ:** গাড়ি স্টার্ট দেওয়ার সময় ড্যাশবোর্ডের সব সেন্সর ও বাতি চেক হয়ে নেওয়ার মতো।

> **অন্যান্য অপশনের কাজ:**
> * **Load the operating system:** POST সফলভাবে শেষ হওয়ার পর **Bootloader** (যেমন GRUB (Grand Unified Bootloader) বা Windows Boot Manager) এই কাজটি করে।
> * **Format the hard disk:** ডিস্কে নতুন ফাইল সিস্টেম তৈরি করা (OS (Operating System) বা ডিস্ক টুলের কাজ)।
> * **Update BIOS (Basic Input/Output System):** মাদারবোর্ডের ফার্মওয়্যার আপগ্রেড করা, যা ব্যবহারকারী বা ম্যানুফ্যাকচারার টুল দিয়ে আলাদাভাবে করা হয়।

<span style="color: #1D4ED8;">**Q26. Which Linux command displays running processes in real time?**</span>
* A. mkdir
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. top**</span>
* C. pwd
* D. chmod

> **ব্যাখ্যা:** Linux টার্মিনালে **`top`** কমান্ড চালালে রিয়েল-টাইমে (লাইভ) চলমান সব প্রসেস, প্রতিটি প্রসেস কত শতাংশ CPU ও RAM ব্যবহার করছে এবং সিস্টেমের মোট লোড (load average) দেখা যায়। **উদাহরণ:** সার্ভার হঠাৎ স্লো হয়ে গেলে অ্যাডমিন `top` (বা `htop`) চালিয়ে দেখেন কোন প্রসেসটি ১০০% CPU খাচ্ছে।

> **অন্যান্য অপশনের কাজ:**
> * **mkdir:** নতুন ডিরেক্টরি বা ফোল্ডার তৈরি করে।
> * **pwd:** বর্তমানে আপনি কোন ফোল্ডারে (Print Working Directory) আছেন তা দেখায়।
> * **chmod:** ফাইল বা ডিরেক্টরির অ্যাক্সেস পারমিশন (read, write, execute) পরিবর্তন করে।

<span style="color: #1D4ED8;">**Q27. Which Linux command modifies file permissions?**</span>
* A. chown
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. chmod**</span>
* C. passwd
* D. grep

> **ব্যাখ্যা:** Linux-এ **`chmod` (Change Mode)** কমান্ড দিয়ে কোনো ফাইল বা ডিরেক্টরির পারমিশন (Read, Write, Execute) পরিবর্তন করা হয়—কে ফাইলটি পড়তে, লিখতে বা চালাতে পারবে তা ঠিক করা যায় (যেমন `chmod 755 script.sh`)। **উদাহরণ:** একটি ব্যাকআপ স্ক্রিপ্ট রান করার জন্য অ্যাডমিন `chmod +x backup.sh` দিয়ে তাতে execute অনুমতি দেন।

> **অন্যান্য অপশনের কাজ:**
> * **chown:** ফাইল বা ফোল্ডারের মালিক (Owner) এবং গ্রুপ (Group) পরিবর্তন করে।
> * **passwd:** ইউজার অ্যাকাউন্টের পাসওয়ার্ড পরিবর্তন করে।
> * **grep:** কোনো ফাইল বা আউটপুটের ভেতর থেকে নির্দিষ্ট টেক্সট বা প্যাটার্ন খুঁজে বের করে।

<span style="color: #1D4ED8;">**Q28. Which Linux command displays free and used disk space on mounted filesystems in human-readable format?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. df -h**</span>
* B. du -p
* C. ls -l
* D. free -m

> **ব্যাখ্যা:** Linux-এ **`df -h`** (`df` = Disk Free, `-h` = Human-readable) কমান্ডটি মাউন্ট করা সব ফাইলসিস্টেম বা পার্টিশনে মোট, ব্যবহৃত ও ফাঁকা ডিস্ক স্পেস সহজবোধ্য এককে (KB, MB, GB) দেখায়। **উদাহরণ:** ব্যাংকের সার্ভারের `/var` বা `/` পার্টিশন ভরে গেছে কি না দেখতে `df -h` চালানো হয়।

> **অন্যান্য অপশনের কাজ:**
> * **du -p:** `du` কমান্ড কোনো ফোল্ডার/ফাইলের ডিস্ক ব্যবহার দেখায় (তবে `-p` এর কোনো স্ট্যান্ডার্ড ফ্ল্যাগ নয়; ডিরেক্টরির মোট সাইজ দেখতে `du -sh` ব্যবহার হয়)।
> * **ls -l:** বর্তমান ফোল্ডারের ফাইলগুলোর বিস্তারিত তালিকা (পারমিশন, সাইজ, তারিখ) দেখায়।
> * **free -m:** ডিস্ক স্পেস নয়, বরং সিস্টেমের RAM (Random Access Memory) ও Swap মেমোরির ব্যবহার মেগাবাইটে (MB) দেখায়।

<span style="color: #1D4ED8;">**Q29. Which Windows startup mode loads the operating system with minimal drivers and services for troubleshooting?**</span>
* A. Hibernate Mode
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Safe Mode**</span>
* C. Sleep Mode
* D. Audit Mode

> **ব্যাখ্যা:** **Safe Mode** হলো Windows-এর একটি বিশেষ ডায়াগনস্টিক স্টার্টআপ মোড, যেখানে শুধুমাত্র অতি প্রয়োজনীয় ন্যূনতম ড্রাইভার ও সার্ভিস নিয়ে OS চালু হয়। কোনো নতুন ড্রাইভার বা সফটওয়্যারের কারণে Windows স্বাভাবিকভাবে চালু হতে না পারলে বা ক্র্যাশ করলে Safe Mode-এ ঢুকে তা আনইনস্টল বা ঠিক করা যায়। **উদাহরণ:** ভুল গ্রাফিক্স ড্রাইভার ইনস্টল করার পর পিসি নীল স্ক্রিন (BSOD) দিলে Safe Mode-এ ঢুকে ড্রাইভারটি রিমুভ করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Hibernate Mode:** চলমান সব কাজ RAM (Random Access Memory) থেকে হার্ডডিস্কে সেভ করে পিসি সম্পূর্ণ বন্ধ করে রাখে (বিদ্যুৎ খরচ শূন্য)।
> * **Sleep Mode:** কাজগুলো RAM (Random Access Memory)-এ রেখে পিসিকে কম বিদ্যুৎ খরচের স্ট্যান্ডবাই অবস্থায় রাখে।
> * **Audit Mode:** পিসি প্রস্তুতকারক বা আইটি অ্যাডমিনরা OS (Operating System) ডিপ্লয় করার আগে কাস্টম সফটওয়্যার ও ড্রাইভার ইনস্টল করার জন্য এই মোড ব্যবহার করেন।

<span style="color: #1D4ED8;">**Q30. Where are system and kernel log files primarily stored in Linux?**</span>
* A. /etc/log
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. /var/log**</span>
* C. /usr/bin/log
* D. /opt/sys

> **ব্যাখ্যা:** Linux ফাইলসিস্টেম হায়ারার্কি (FHS) অনুযায়ী সিস্টেম লগ, কার্নেল লগ, অ্যাপ্লিকেশন ও অথেনটিকেশন-সংক্রান্ত সব লগ ফাইল মূলত **`/var/log`** ডিরেক্টরিতে সংরক্ষিত থাকে (কারণ `/var` মানে Variable files, যেগুলোর আকার নিয়মিত বাড়ে)। **উদাহরণ:** Apache/Nginx ওয়েব সার্ভারের এরর লগ বা সিস্টেম ক্র্যাশের লগ দেখতে অ্যাডমিন সরাসরি `/var/log` ফোল্ডারে যান।

> **অন্যান্য অপশনের কাজ:**
> * **/etc/log, /usr/bin/log, /opt/sys:** এগুলো Linux-এর স্ট্যান্ডার্ড লগ ডিরেক্টরি নয়; সাধারণত `/etc`-তে কনফিগারেশন ফাইল, `/usr/bin`-এ ব্যবহারকারীর প্রোগ্রাম বাইনারি এবং `/opt`-এ থার্ড-পার্টি সফটওয়্যার থাকে।

<span style="color: #1D4ED8;">**Q31. Which Linux command can identify filesystem and block-device information for a partition?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. blkid**</span>
* B. whoami
* C. hostname
* D. echo

> **ব্যাখ্যা:** Linux-এ **`blkid`** (Block ID) কমান্ডটি চালালে সংযুক্ত স্টোরেজ ডিভাইস ও পার্টিশনগুলোর ব্লক-ডিভাইস তথ্য—যেমন **UUID**, ফাইলসিস্টেমের ধরন (`ext4`, `xfs`, `ntfs`) এবং পার্টিশন লেবেল—দেখায়। `/etc/fstab` ফাইলে অটো-মাউন্ট সেট করার সময় ডিস্কের UUID জানতে এটি খুব কাজে লাগে। **উদাহরণ:** সার্ভারে নতুন একটি ডিস্ক যোগ করার পর সেটির UUID বের করে স্থায়ীভাবে মাউন্ট করতে `blkid` চালানো হয়।

> **অন্যান্য অপশনের কাজ:**
> * **whoami:** বর্তমানে কোন ইউজারনেম দিয়ে টার্মিনালে লগইন করা আছে তা দেখায়।
> * **hostname:** কম্পিউটার বা সার্ভারটির নেটওয়ার্ক নাম (hostname) দেখায়।
> * **echo:** স্ক্রিনে কোনো লেখা বা ভেরিয়েবলের মান প্রিন্ট করে।

<span style="color: #1D4ED8;">**Q32. A computer powers on, but there is no display and POST fails. Which listed component is a likely cause?**</span>
* A. Printer
* B. Mouse
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. RAM**</span>
* D. Speaker

> **ব্যাখ্যা:** কম্পিউটার অন (পাওয়ার লাইট জ্বলে, ফ্যান ঘোরে) হওয়ার পরও যদি মনিটরে কোনো ডিসপ্লে না আসে এবং **POST** ব্যর্থ হয় (অনেক সময় বিপ সাউন্ড দেয়), তবে এর অন্যতম প্রধান কারণ হলো **RAM** ঠিকমতো স্লটে বসেনি, স্লটে ময়লা জমেছে বা RAM মডিউলটি নষ্ট হয়ে গেছে। **উদাহরণ:** পিসির ডিসপ্লে না এলে টেকনিশিয়ান প্রথমেই RAM খুলে রাবার দিয়ে পিন পরিষ্কার করে আবার লাগিয়ে দেখেন। (Printer, Mouse বা Speaker-এর কারণে কম্পিউটারের POST বা ডিসপ্লে বন্ধ হয় না।)

<span style="color: #1D4ED8;">**Q33. What permissions does chmod 640 assign?**</span>
* A. Owner rwx, group r, others none
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Owner rw, group r, others none**</span>
* C. Owner r, group rw, others r
* D. Owner rwx, group rw, others rw

> **ব্যাখ্যা:** Linux-এ `chmod`-এর ৩টি সংখ্যা যথাক্রমে **Owner (মালিক)**, **Group (গ্রুপ)** এবং **Others (অন্যান্য)**-এর পারমিশন নির্দেশ করে। **ধাপে ধাপে হিসাব:**
> প্রতিটি সংখ্যার জন্য মান নির্ধারিত: Read (`r`) = `4`, Write (`w`) = `2`, Execute (`x`) = `1`।
> ১. প্রথম অঙ্ক **`6` (Owner):** $4 + 2 = 6 \implies$ **`rw-`** (পড়া ও লেখার অনুমতি, চালানোর নয়)।
> ২. দ্বিতীয় অঙ্ক **`4` (Group):** $4 = 4 \implies$ **`r--`** (শুধু পড়ার অনুমতি)।
> ৩. তৃতীয় অঙ্ক **`0` (Others):** $0 \implies$ **`---`** (কোনো অনুমতি নেই)।
> অতএব, `chmod 640` মানে হলো **Owner rw, group r, others none** (`-rw-r-----`)।

<span style="color: #1D4ED8;">**Q34. Which protocol is commonly used to securely access and manage a remote Linux server?**</span>
* A. Telnet
* B. FTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SSH**</span>
* D. HTTP

> **ব্যাখ্যা:** **SSH (Secure Shell)** হলো একটি ক্রিপ্টোগ্রাফিক নেটওয়ার্ক প্রোটোকল (ডিফল্ট পোর্ট `22`), যা দিয়ে নিরাপদ ও এনক্রিপ্টেড চ্যানেলের মাধ্যমে দূরবর্তী (remote) Linux সার্ভার অ্যাক্সেস ও পরিচালনা করা হয়। এতে পাসওয়ার্ড ও কমান্ড সব এনক্রিপ্টেড থাকে। **উদাহরণ:** ব্যাংকের প্রধান কার্যালয়ে বসে সিস্টেম অ্যাডমিনিস্ট্রেটর ডেটা সেন্টারে থাকা Linux সার্ভারে SSH করে কনফিগারেশন পরিবর্তন করেন।

> **অন্যান্য অপশনের কাজ:**
> * **Telnet:** এটিও রিমোট কমান্ড-লাইন প্রোটোকল, তবে কোনো এনক্রিপশন নেই (পাসওয়ার্ড প্লেইনটেক্সটে যায়, তাই অনিরাপদ)।
> * **FTP (File Transfer Protocol):** শুধু ফাইল আপলোড/ডাউনলোডের জন্য, এবং এটিও এনক্রিপ্ট করা নয়।
> * **HTTP (HyperText Transfer Protocol):** ওয়েবসাইটের পেজ দেখার প্রোটোকল, রিমোট সার্ভার অ্যাডমিনিস্ট্রেশনের জন্য নয়।

<span style="color: #1D4ED8;">**Q35. Which Windows command displays the current IP configuration?**</span>
* A. net user
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. ipconfig**</span>
* C. diskpart
* D. ping

> **ব্যাখ্যা:** Windows অপারেটিং সিস্টেমে Command Prompt-এ **`ipconfig`** চালালে কম্পিউটারের বর্তমান IPv4/IPv6 অ্যাড্রেস, Subnet Mask এবং Default Gateway দেখা যায়। বিস্তারিত তথ্য (যেমন MAC অ্যাড্রেস, DNS সার্ভার) দেখতে `ipconfig /all` ব্যবহার করা হয়। **উদাহরণ:** অফিসে ইন্টারনেট না পেলে পিসি আদৌ রাউটার থেকে IP পেয়েছে কি না দেখতে প্রথম কমান্ড হলো `ipconfig`।

> **অন্যান্য অপশনের কাজ:**
> * **net user:** Windows-এ ইউজার অ্যাকাউন্ট দেখা, তৈরি বা পাসওয়ার্ড পরিবর্তনের কমান্ড।
> * **diskpart:** হার্ডডিস্কের পার্টিশন তৈরি, ডিলিট বা ফরম্যাট করার অ্যাডভান্সড কমান্ড-লাইন টুল।
> * **ping:** অন্য ডিভাইসের সাথে নেটওয়ার্ক সংযোগ পরীক্ষা করে, নিজের IP (Internet Protocol) কনফিগারেশন দেখায় না।

<span style="color: #1D4ED8;">**Q36. Which Windows command scans and repairs corrupted system files using cached copies?**</span>
* A. chkdsk /f
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. sfc /scannow**</span>
* C. ipconfig /flushdns
* D. diskpart

> **ব্যাখ্যা:** Windows-এ **`sfc /scannow`** (System File Checker) কমান্ডটি অ্যাডমিনিস্ট্রেটর মোডে চালালে এটি Windows-এর গুরুত্বপূর্ণ সিস্টেম ফাইলগুলো স্ক্যান করে এবং কোনো ফাইল নষ্ট বা পরিবর্তিত হলে ক্যাশ করা ভালো কপি (Component Store) দিয়ে স্বয়ংক্রিয়ভাবে মেরামত করে। **উদাহরণ:** Windows আপডেট বা ভাইরাস আক্রমণের পর সিস্টেমে অদ্ভুত এরর দেখাতে থাকলে `sfc /scannow` দিয়ে সিস্টেম ফাইল ঠিক করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **chkdsk /f:** হার্ডডিস্কের ফাইল সিস্টেম এরর ও ডিস্ক স্ট্রাকচার পরীক্ষা করে মেরামত করে (Windows সিস্টেম ফাইলের কপি রিপ্লেস করে না)।
> * **ipconfig /flushdns:** কম্পিউটারে জমা থাকা পুরনো DNS (Domain Name System) ক্যাশ মুছে ফেলে।
> * **diskpart:** ডিস্ক ও পার্টিশন ম্যানেজমেন্টের কমান্ড-লাইন টুল।

<span style="color: #1D4ED8;">**Q37. Which Windows command displays active network connections and listening ports?**</span>
* A. dir
* B. copy
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. netstat**</span>
* D. cls

> **ব্যাখ্যা:** Windows (এবং Linux)-এ **`netstat`** (Network Statistics) কমান্ড ব্যবহার করে বর্তমানে কম্পিউটারে কোন কোন নেটওয়ার্ক কানেকশন চালু (ESTABLISHED) আছে এবং কোন কোন পোর্ট লিসেনিং (LISTENING) অবস্থায় আছে তা দেখা যায় (যেমন `netstat -ano`)। **উদাহরণ:** সন্দেহজনক কোনো ম্যালওয়্যার গোপনে বাইরের কোনো সার্ভারে ডেটা পাঠাচ্ছে কি না বা কোনো পোর্ট দখল করে রেখেছে কি না তা ধরতে `netstat` ব্যবহার হয়।

> **অন্যান্য অপশনের কাজ:**
> * **dir:** Windows Command Prompt-এ বর্তমান ফোল্ডারের ফাইল ও সাবফোল্ডারের তালিকা দেখায়।
> * **copy:** এক জায়গা থেকে আরেক জায়গায় ফাইল কপি করে।
> * **cls:** Command Prompt-এর স্ক্রিন পরিষ্কার (Clear Screen) করে।

<span style="color: #1D4ED8;">**Q38. Which technology allows a processor to execute multiple threads simultaneously within one physical core?**</span>
* A. RAID
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Hyper-Threading**</span>
* C. Virtual memory
* D. Overclocking

> **ব্যাখ্যা:** **Hyper-Threading** (Intel-এর SMT বা Simultaneous Multithreading প্রযুক্তি) একটি সিঙ্গেল ফিজিক্যাল প্রসেসর কোরকে অপারেটিং সিস্টেমের কাছে দুটি লজিক্যাল কোর হিসেবে দেখায়, যাতে একসাথে দুটি থ্রেড সমান্তরালভাবে কাজ করতে পারে এবং CPU-এর ফাঁকা সময় কাজে লাগে। **উদাহরণ:** একজন শেফ একই সাথে একটি পাত্রে রান্না বসিয়ে আরেক হাতে সবজি কাটার মতো—একটি ফিজিক্যাল মানুষ (core), কিন্তু একসাথে দুটি কাজ (threads) এগিয়ে নিচ্ছে।

> **অন্যান্য অপশনের কাজ:**
> * **RAID (Redundant Array of Independent Disks):** একাধিক হার্ডডিস্ককে একত্র করে গতি বা ডেটা নিরাপত্তা বাড়ানোর স্টোরেজ প্রযুক্তি।
> * **Virtual memory:** RAM (Random Access Memory) ভরে গেলে হার্ডডিস্কের অংশকে অস্থায়ী মেমোরি হিসেবে ব্যবহারের OS (Operating System) কৌশল।
> * **Overclocking:** প্রসেসরের ডিফল্ট ক্লক স্পিডের চেয়ে বেশি গতিতে জোরপূর্বক চালানো।

<span style="color: #1D4ED8;">**Q39. Which Windows Server feature manages users and computers through centralized policies?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Group Policy**</span>
* B. Disk Cleanup
* C. Windows Defender
* D. Task Scheduler

> **ব্যাখ্যা:** Windows Server (Active Directory পরিবেশে) **Group Policy** ব্যবহার করে কেন্দ্রীয়ভাবে শত শত ইউজার ও কম্পিউটারের ওপর নিয়মনীতি প্রয়োগ করা হয়—যেমন পাসওয়ার্ডের জটিলতা ঠিক করা, USB ড্রাইভ ব্লক করা, ওয়ালপেপার সেট করা বা সফটওয়্যার ইনস্টল করা। **উদাহরণ:** ব্যাংকের সব শাখার কম্পিউটারে ৫ মিনিট কাজ না করলে অটোমেটিক স্ক্রিন লক হবে—এই নিয়মটি হেড অফিস থেকে Group Policy-র মাধ্যমে এক ক্লিকে চালু করা যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Disk Cleanup:** অপ্রয়োজনীয় টেম্পোরারি ফাইল মুছে হার্ডডিস্কের জায়গা খালি করার টুল।
> * **Windows Defender:** ভাইরাস ও ম্যালওয়্যার থেকে কম্পিউটারকে সুরক্ষা দেওয়ার বিল্ট-ইন অ্যান্টিভাইরাস।
> * **Task Scheduler:** নির্দিষ্ট সময় বা ইভেন্ট অনুযায়ী স্বয়ংক্রিয়ভাবে কোনো প্রোগ্রাম বা স্ক্রিপ্ট চালানোর টুল।

### Computer Architecture, Hardware, Digital Logic Design & EEE (15)

<span style="color: #1D4ED8;">**Q40. Which component regulates the voltage supplied to computer components?**</span>
* A. RAM
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SMPS**</span>
* C. CMOS battery
* D. Heat sink

> **ব্যাখ্যা:** **SMPS (Switched-Mode Power Supply)** দেয়ালের সকেট থেকে আসা উচ্চ ভোল্টেজের AC বিদ্যুৎকে কম্পিউটারের অভ্যন্তরীণ যন্ত্রাংশের উপযোগী নিয়ন্ত্রিত ও স্থিতিশীল নিম্ন ভোল্টেজের DC বিদ্যুতে (+12V, +5V, +3.3V) রূপান্তর ও নিয়ন্ত্রণ (regulate) করে। **উদাহরণ:** মেইন লাইনে ভোল্টেজ ওঠানামা করলেও SMPS মাদারবোর্ড ও প্রসেসরকে সঠিক পরিমাণে বিদ্যুৎ সরবরাহ করে নিরাপদ রাখে।

> **অন্যান্য অপশনের কাজ:**
> * **RAM (Random Access Memory):** চলমান প্রোগ্রাম ও ডেটা সাময়িকভাবে ধরে রাখার অস্থায়ী (volatile) মেমোরি।
> * **CMOS (Complementary Metal-Oxide-Semiconductor) battery:** পিসি বন্ধ থাকলেও মাদারবোর্ডের ঘড়ি ও BIOS (Basic Input/Output System) সেটিংস ধরে রাখার ছোট ব্যাটারি।
> * **Heat sink:** প্রসেসর বা চিপ থেকে উৎপন্ন তাপ শোষণ করে বাতাসে ছড়িয়ে ঠান্ডা রাখার ধাতব যন্ত্রাংশ।

<span style="color: #1D4ED8;">**Q41. Which component maintains the system clock and BIOS/UEFI settings when a computer is powered off?**</span>
* A. RAM
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. CMOS battery**</span>
* C. CPU cache
* D. GPU

> **ব্যাখ্যা:** কম্পিউটার বন্ধ বা বিদ্যুৎ সংযোগ বিচ্ছিন্ন থাকলেও মাদারবোর্ডে থাকা **CMOS battery** (সাধারণত CR2032 কয়েন ব্যাটারি) রিয়েল-টাইম ঘড়ি (RTC) এবং BIOS/UEFI সেটিংস (যেমন বুট অর্ডার, তারিখ-সময়) সচল রাখে। এই ব্যাটারি নষ্ট হয়ে গেলে প্রতিবার পিসি চালু করার সময় তারিখ ও সময় রিসেট হয়ে যায়।

> **অন্যান্য অপশনের কাজ:**
> * **RAM (Random Access Memory):** বিদ্যুৎ চলে গেলেই এর সব ডেটা মুছে যায় (Volatile memory)।
> * **CPU (Central Processing Unit) cache:** প্রসেসরের ভেতরের অত্যন্ত দ্রুতগতির অস্থায়ী মেমোরি; পিসি বন্ধ হলে এতে কিছু থাকে না।
> * **GPU (Graphics Processing Unit):** গ্রাফিক্স বা ভিজ্যুয়াল ডেটা প্রসেস করার ইউনিট, সেটিংস বা ঘড়ি ধরে রাখে না।

<span style="color: #1D4ED8;">**Q42. A computer frequently restarts under heavy processing loads. Which hardware issue should be investigated first?**</span>
* A. Faulty mouse
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Overheating or insufficient power supply**</span>
* C. Incorrect screen resolution
* D. Corrupted browser cache

> **ব্যাখ্যা:** ভারী প্রসেসিংয়ের (heavy load) সময় CPU ও GPU-তে প্রচুর তাপ উৎপন্ন হয় এবং বিদ্যুতের চাহিদা বেড়ে যায়। কুলিং ফ্যান/থার্মাল পেস্ট নষ্ট হয়ে **Overheating** হলে সুরক্ষার জন্য কম্পিউটার নিজে থেকেই রিস্টার্ট হয়; আবার **Power supply (PSU)** পর্যাপ্ত ওয়াট সরবরাহ করতে না পারলেও সিস্টেম হঠাৎ রিস্টার্ট বা বন্ধ হয়ে যায়। **উদাহরণ:** গেম খেলা বা বড় ডেটাবেজ প্রসেস করার সময় পিসি হঠাৎ বন্ধ হয়ে আবার চালু হওয়া। (মাউস, স্ক্রিন রেজল্যুশন বা ব্রাউজার ক্যাশের কারণে হার্ডওয়্যার রিস্টার্ট হয় না।)

<span style="color: #1D4ED8;">**Q43. Which motherboard component manages communication between the CPU, RAM, storage, and other hardware?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Chipset**</span>
* B. CMOS battery
* C. Heat sink
* D. Power connector

> **ব্যাখ্যা:** মাদারবোর্ডের **Chipset** হলো কেন্দ্রীয় ট্রাফিক কন্ট্রোলার, যা CPU, RAM, স্টোরেজ (SATA/NVMe), USB ও অন্যান্য পেরিফেরাল ডিভাইসের মধ্যে ডেটা আদান-প্রদান ও যোগাযোগ নিয়ন্ত্রণ করে। **উদাহরণ:** যেমন বড় অফিসে রিসেপশনিস্ট বা ডিসপ্যাচার সব বিভাগের মধ্যে সমন্বয় করেন, মাদারবোর্ডে Chipset ঠিক সেই ভূমিকা পালন করে।

> **অন্যান্য অপশনের কাজ:**
> * **CMOS (Complementary Metal-Oxide-Semiconductor) battery:** পিসি বন্ধ অবস্থায় সিস্টেম ঘড়ি ও BIOS (Basic Input/Output System) সেটিংস সচল রাখে।
> * **Heat sink:** প্রসেসর বা চিপের তাপ কমিয়ে ঠান্ডা রাখে।
> * **Power connector:** SMPS (Switched-Mode Power Supply) থেকে মাদারবোর্ডে বিদ্যুৎ পৌঁছে দেওয়ার পোর্ট বা সংযোগ।

<span style="color: #1D4ED8;">**Q44. How many pins does a standard desktop DDR4 DIMM module have?**</span>
* A. 184 pins
* B. 240 pins
* C. 260 pins
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 288 pins**</span>

> **ব্যাখ্যা:** স্ট্যান্ডার্ড ডেস্কটপ **DDR4 DIMM** (Dual In-line Memory Module) র‍্যাম মডিউলে মোট **288টি পিন** থাকে। পিনের সংখ্যা প্রজন্ম ভেদে আলাদা হয় যাতে ভুল স্লটে র‍্যাম লাগানো না যায়।

> **অন্যান্য অপশনের কাজ:**
> * **184 pins:** পুরনো **DDR1** ডেস্কটপ DIMM (Dual In-line Memory Module) র‍্যামে ১৮৪টি পিন থাকত।
> * **240 pins:** **DDR2** এবং **DDR3** ডেস্কটপ DIMM (Dual In-line Memory Module) র‍্যামে ২৪০টি পিন থাকে।
> * **260 pins:** ল্যাপটপের ছোট **DDR4 (Double Data Rate 4) SO-DIMM (Dual In-line Memory Module)** র‍্যামে ২৬০টি পিন থাকে।

<span style="color: #1D4ED8;">**Q45. A laser printer produces pages where toner smears when touched. Which component has likely failed?**</span>
* A. Drum unit
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Fuser assembly**</span>
* C. Pickup roller
* D. Toner cartridge wiper blade

> **ব্যাখ্যা:** লেজার প্রিন্টারে কাগজের ওপর টোনারের গুঁড়ো (powder) বসার পর তা স্থায়ীভাবে কাগজের সাথে গলিয়ে বসিয়ে দেয় **Fuser assembly** (যাতে প্রচুর তাপ ও চাপ থাকে)। প্রিন্ট করা কাগজ বের হওয়ার পর হাত দিলে যদি কালি/টোনার ঘষে উঠে যায় (smear), তার মানে **Fuser assembly** যথেষ্ট গরম হচ্ছে না বা নষ্ট হয়েছে। **উদাহরণ:** কাপড়ে প্রিন্ট বসাতে ইস্ত্রি গরম না হলে রঙ কাপড়ে না লেগে হাতে লেগে যাওয়ার মতো।

> **অন্যান্য অপশনের কাজ:**
> * **Drum unit:** লেজারের আলোয় কাগজে ইমেজ তৈরি করে টোনারকে কাগজে স্থানান্তর করে (সমস্যা হলে কাগজে দাগ বা হালকা প্রিন্ট আসে)।
> * **Pickup roller:** কাগজের ট্রে থেকে একটি করে কাগজ টেনে প্রিন্টারের ভেতরে ঢোকায় (নষ্ট হলে paper jam বা কাগজ না টানা সমস্যা হয়)।
> * **Toner cartridge wiper blade:** ড্রামের ওপর জমে থাকা বাড়তি টোনার পরিষ্কার করে (নষ্ট হলে কাগজে লম্বা কালো দাগ পড়ে)।

<span style="color: #1D4ED8;">**Q46. What does DPI stand for in scanner or printer resolution?**</span>
* A. Data Per Inch
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Dots Per Inch**</span>
* C. Digital Pixel Index
* D. Density Per Image

> **ব্যাখ্যা:** প্রিন্টার বা স্ক্যানারের রেজল্যুশন মাপার একক **DPI**-এর পূর্ণরূপ হলো **Dots Per Inch**। অর্থাৎ প্রতি ১ ইঞ্চি দৈর্ঘ্যে প্রিন্টার কতগুলো ক্ষুদ্র কালির বিন্দু (dots) বসাতে পারে বা স্ক্যানার কতগুলো বিন্দু পড়তে পারে। DPI যত বেশি হবে, ছবি বা লেখা তত বেশি স্পষ্ট ও নিখুঁত দেখাবে। **উদাহরণ:** 300 DPI প্রিন্টারের চেয়ে 1200 DPI প্রিন্টারে ছবির মান অনেক বেশি ঝকঝকে হয়।

<span style="color: #1D4ED8;">**Q47. Convert binary 110101 to decimal.**</span>
* A. 43
* B. 45
* C. 47
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 53**</span>

> **ব্যাখ্যা:** বাইনারি সংখ্যা **`110101`**-কে ডেসিমেলে রূপান্তরের **ধাপে ধাপে হিসাব:**
> ডানদিক থেকে বামদিকে প্রতিটি বিটের স্থানীয় মান হলো $2^0, 2^1, 2^2, 2^3, 2^4, 2^5$ (অর্থাৎ `1, 2, 4, 8, 16, 32`):
> * $(1 \times 2^5) + (1 \times 2^4) + (0 \times 2^3) + (1 \times 2^2) + (0 \times 2^1) + (1 \times 2^0)$
> * $= (1 \times 32) + (1 \times 16) + (0 \times 8) + (1 \times 4) + (0 \times 2) + (1 \times 1)$
> * $= 32 + 16 + 0 + 4 + 0 + 1$
> * $= \mathbf{53}$।
> **শর্টকাট টিপস:** শুধু যেসব ঘরে `1` আছে সেই স্থানীয় মানগুলো যোগ করুন: $32 + 16 + 4 + 1 = 53$।

<span style="color: #1D4ED8;">**Q48. What is the primary purpose of preventive maintenance?**</span>
* A. Increase user accounts
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Reduce hardware failures**</span>
* C. Increase storage usage
* D. Replace operating systems

> **ব্যাখ্যা:** **Preventive Maintenance (প্রতিরোধমূলক রক্ষণাবেক্ষণ)** হলো কোনো যন্ত্রপাতি বা সিস্টেম নষ্ট হয়ে যাওয়ার আগেই নিয়মিত বিরতিতে পরিষ্কার করা, আপডেট রাখা ও পরীক্ষা করা—যাতে হঠাৎ হার্ডওয়্যার নষ্ট হওয়ার ঝুঁকি ও ডাউনটাইম কমে (**Reduce hardware failures**)। **উদাহরণ:** সার্ভার রুমের ধুলাবালি পরিষ্কার করা, কুলিং ফ্যান ঠিক আছে কি না দেখা ও UPS ব্যাটারি নিয়মিত চেক করা, যাতে অফিস চলাকালে সার্ভার বন্ধ না হয়ে যায়।

<span style="color: #1D4ED8;">**Q49. Which bus is primarily used to connect high-speed expansion devices such as GPUs?**</span>
* A. SATA
* B. USB
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. PCIe**</span>
* D. IDE

> **ব্যাখ্যা:** **PCIe (Peripheral Component Interconnect Express)** হলো মাদারবোর্ডের সবচেয়ে দ্রুতগতির সিরিয়াল এক্সপানশন বাস, যা গ্রাফিক্স কার্ড (**GPU**), হাই-স্পিড **NVMe SSD**, এবং ১০/১০০ গিগাবিট নেটওয়ার্ক কার্ড সংযুক্ত করতে ব্যবহৃত হয়। **উদাহরণ:** AI/ML ট্রেনিং বা গেমিংয়ের জন্য শক্তিশালী GPU সবসময় মাদারবোর্ডের `PCIe x16` স্লটে লাগানো হয়।

> **অন্যান্য অপশনের কাজ:**
> * **SATA (Serial ATA):** তুলনামূলক ধীরগতির স্টোরেজ ইন্টারফেস (সাধারণ HDD (Hard Disk Drive) ও ২.৫ ইঞ্চি SSD (Solid State Drive)-এর জন্য)।
> * **USB (Universal Serial Bus):** পেনড্রাইভ, কিবোর্ড, মাউস, প্রিন্টারের মতো বাহ্যিক (external) ডিভাইস যুক্ত করার বাস।
> * **IDE (PATA):** অত্যন্ত পুরনো প্যারালাল কেবল ইন্টারফেস, যা আগে হার্ডডিস্ক ও সিডি ড্রাইভে ব্যবহৃত হতো।

<span style="color: #1D4ED8;">**Q50. Which RAID level provides fault tolerance through disk mirroring without parity?**</span>
* A. RAID 0
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. RAID 1**</span>
* C. RAID 5
* D. RAID 10

> **ব্যাখ্যা:** **RAID 1 (Mirroring)** কোনো Parity হিসাব ছাড়াই একটি ডিস্কের হুবহু কপি দ্বিতীয় ডিস্কে তৈরি করে। ফলে একটি ডিস্ক নষ্ট হলেও দ্বিতীয় ডিস্কে সম্পূর্ণ ডেটা অক্ষত থাকে এবং সিস্টেম চালু থাকে। **উদাহরণ:** গুরুত্বপূর্ণ পরীক্ষার নোটস দুটি আলাদা খাতায় হুবহু লিখে রাখার মতো—একটি খাতা হারিয়ে গেলেও অন্যটি থেকে সব পাওয়া যাবে।

> **অন্যান্য অপশনের কাজ:**
> * **RAID (Redundant Array of Independent Disks) 0:** ডেটা ভাগ করে সব ডিস্কে লেখে (Striping) যাতে গতি বাড়ে, কিন্তু কোনো ব্যাকআপ বা fault tolerance নেই।
> * **RAID (Redundant Array of Independent Disks) 5:** এতে Mirroring নয়, বরং অন্তত ৩টি ডিস্কে **Distributed Parity** রেখে ১টি ডিস্ক ব্যর্থতা সামলানো হয়।
> * **RAID (Redundant Array of Independent Disks) 10:** এটি Mirroring + Striping-এর সমন্বয় (কমপক্ষে ৪টি ডিস্ক লাগে)।

<span style="color: #1D4ED8;">**Q51. Which memory type is commonly used in servers to detect and correct memory errors?**</span>
* A. SRAM
* B. SDRAM
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. ECC RAM**</span>
* D. VRAM

> **ব্যাখ্যা:** **ECC (Error-Correcting Code) RAM** হলো সার্ভারের জন্য তৈরি বিশেষ মেমোরি, যা ডেটা সংরক্ষণের সময় কোনো বিট (`0` থেকে `1` বা `1` থেকে `0`) ভুলবশত উল্টে গেলে তা স্বয়ংক্রিয়ভাবে শনাক্ত করে এবং ঠিক করে দেয়। **উদাহরণ:** ব্যাংকের কোর সার্ভারে ১ কোটির বদলে ভুল বিটের কারণে হিসাব নষ্ট হওয়া বা সার্ভার ক্র্যাশ হওয়া ঠেকাতে ECC RAM ব্যবহার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **SRAM (Static RAM (Random Access Memory)):** অত্যন্ত দ্রুতগতির ও দামি মেমোরি, যা সাধারণত CPU (Central Processing Unit)-এর ভেতরে **Cache Memory** হিসেবে থাকে।
> * **SDRAM (Synchronous DRAM (Dynamic RAM)):** সাধারণ ডেস্কটপ/ল্যাপটপের মেইন মেমোরি, যা নিজে বিট এরর ঠিক করতে পারে না।
> * **VRAM (Video RAM (Random Access Memory)):** গ্রাফিক্স কার্ড (GPU (Graphics Processing Unit))-এর নিজস্ব মেমোরি, যা স্ক্রিনে ছবি বা ভিডিও রেন্ডার করতে ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q52. A server has four 2 TB disks configured in RAID 10. What is the approximate usable capacity?**</span>
* A. 8 TB
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 4 TB**</span>
* C. 6 TB
* D. 2 TB

> **ব্যাখ্যা:** ৪টি `2 TB` ডিস্ক দিয়ে **RAID 10** কনফিগার করলে ব্যবহারযোগ্য ক্ষমতা বের করার **ধাপে ধাপে হিসাব:**
> ১. মোট ডিস্ক = $4\text{টি}$, প্রতিটির ক্ষমতা = $2\text{ TB}$।
> ২. সবগুলো ডিস্কের মোট কাঁচা (Raw) স্পেস = $4 \times 2\text{ TB} = 8\text{ TB}$।
> ৩. **RAID 10 (RAID 1 + 0)**-এ প্রথমে জোড়ায় জোড়ায় ডিস্ক হুবহু কপি (**Mirroring**) করা হয়, তাই মোট স্পেসের ঠিক অর্ধেক (**50%**) ব্যাকআপ/রিডান্ড্যান্সিতে ব্যবহৃত হয়।
> ৪. **ব্যবহারযোগ্য ক্ষমতা (Usable Capacity)** = $\frac{8\text{ TB}}{2} = \mathbf{4\text{ TB}}$।
> *(নোট: একই ৪টি ডিস্কে RAID 0 করলে 8 TB, এবং RAID 5 করলে 6 TB পাওয়া যেত।)*

<span style="color: #1D4ED8;">**Q53. What is the primary advantage of hot-swappable server drives?**</span>
* A. Increased CPU speed
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Drive replacement without shutting down**</span>
* C. Automatic encryption
* D. Reduced RAM usage

> **ব্যাখ্যা:** **Hot-swappable** সার্ভার ড্রাইভের মূল সুবিধা হলো সার্ভার **চালু থাকা অবস্থাতেই** (সিস্টেম বন্ধ বা shutdown না করেই) নষ্ট হওয়া হার্ডড্রাইভ খুলে নতুন ড্রাইভ লাগানো যায়। **উদাহরণ:** ব্যাংকের এটিএম বা মোবাইল ব্যাংকিং সার্ভার ২৪ ঘণ্টা চালু থাকে—সেখানে কোনো একটি RAID ডিস্ক নষ্ট হলে পুরো ব্যাংকিং সেবা বন্ধ না করেই টেকনিশিয়ান চলন্ত সার্ভার থেকেই নষ্ট ডিস্ক পাল্টে দেন।

<span style="color: #1D4ED8;">**Q54. What does SMART primarily monitor in storage devices?**</span>
* A. Network speed
* B. CPU utilization
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Storage health indicators**</span>
* D. RAM capacity

> **ব্যাখ্যা:** **S.M.A.R.T. (Self-Monitoring, Analysis, and Reporting Technology)** হার্ডডিস্ক বা SSD-এর ভেতরের স্বাস্থ্য সূচক (**Storage health indicators**) পরীক্ষা করে—যেমন তাপমাত্রা, ব্যাড সেক্টর (reallocated sectors) এবং রিড/রাইট ত্রুটি—এবং ডিস্ক পুরোপুরি নষ্ট হয়ে ডেটা হারানোর আগেই সতর্ক করে। **উদাহরণ:** গাড়ির ড্যাশবোর্ডে ইঞ্জিন ওয়ার্নিং লাইট জ্বলে ওঠার মতো, SMART-ও আগেভাগে জানিয়ে দেয় ডিস্কটি দুর্বল হয়ে পড়েছে, দ্রুত ব্যাকআপ নিন।

### Cyber Security, Cryptography & Software Security (11)

<span style="color: #1D4ED8;">**Q55. Which disaster recovery site is ready to operate with minimal delay?**</span>
* A. Cold site
* B. Empty site
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Hot site**</span>
* D. Storage-only site

> **ব্যাখ্যা:** প্রাকৃতিক দুর্যোগ বা বড় দুর্ঘটনায় মূল ডেটা সেন্টার অচল হয়ে গেলে যেন ন্যূনতম দেরিতে (minimal delay) বা তাৎক্ষণিকভাবে কার্যক্রম চালু করা যায়, সেজন্য **Hot site** তৈরি রাখা হয়। এখানে সার্ভার, নেটওয়ার্ক, পাওয়ার ও রিয়েল-টাইম ডেটা রেপ্লিকেশন সবসময় প্রস্তুত ও চালু থাকে। **উদাহরণ:** ঢাকায় ব্যাংকের প্রাইমারি ডেটা সেন্টার বন্ধ হয়ে গেলে যশোরে থাকা Hot Site (DR Site) কয়েক মিনিটের মধ্যেই গ্রাহকসেবা চালু করে দেয়।

> **অন্যান্য অপশনের কাজ:**
> * **Cold site:** এখানে শুধু ভবন, বিদ্যুৎ ও কুলিং থাকে; কোনো সার্ভার বা ডেটা সেটআপ করা থাকে না, চালু করতে দিন বা সপ্তাহ লেগে যায়।
> * **Empty site / Storage-only site:** জরুরি অবস্থায় তাৎক্ষণিক অ্যাপ্লিকেশন চালানোর পূর্ণ অবকাঠামো এখানে থাকে না। *(এছাড়া **Warm site**-এ হার্ডওয়্যার থাকে কিন্তু ডেটা রিয়েল-টাইমে সিংক থাকে না, তাই চালু হতে কয়েক ঘণ্টা লাগে।)*

<span style="color: #1D4ED8;">**Q56. Which mechanism determines what an authenticated user is allowed to do?**</span>
* A. Authentication
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Authorization**</span>
* C. Accounting
* D. Auditing

> **ব্যাখ্যা:** **Authorization** নির্ধারণ করে একজন প্রমাণিত (authenticated) ব্যবহারকারী সিস্টেমে কী কী কাজ করার বা কোন রিসোর্স দেখার অনুমতি (permission) রাখে। এটি সবসময় Authentication-এর পর কাজ করে। **উদাহরণ:** ব্যাংকের পোর্টালে লগইন করার পর একজন সাধারণ কর্মকর্তা শুধু হিসাব দেখতে পারেন, কিন্তু বড় অঙ্কের অনুমোদন দিতে পারেন কেবল ব্রাঞ্চ ম্যানেজার—এটিই Authorization।

> **অন্যান্য অপশনের কাজ:**
> * **Authentication:** ব্যবহারকারী আসলেই কে তা যাচাই করা (যেমন Username, Password বা OTP (One-Time Password) দিয়ে পরিচয় নিশ্চিত করা)।
> * **Accounting:** ব্যবহারকারী সিস্টেমে কখন ঢুকল, কতক্ষণ থাকল এবং কী পরিমাণ রিসোর্স ব্যবহার করল তার হিসাব রাখা।
> * **Auditing:** নিরাপত্তা ও নিয়ম মেনে চলা যাচাই করার জন্য সিস্টেমের কার্যকলাপের রেকর্ড (logs) পরীক্ষা করা।

<span style="color: #1D4ED8;">**Q57. Which log file commonly stores authentication-related events on Debian-based Linux systems?**</span>
* A. /etc/passwd
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. /var/log/auth.log**</span>
* C. /etc/hostname
* D. /boot/grub/grub.cfg

> **ব্যাখ্যা:** Debian বা Ubuntu-ভিত্তিক Linux সিস্টেমে ইউজার লগইন, ব্যর্থ লগইন চেষ্টা, `sudo` ব্যবহার এবং SSH অ্যাক্সেসের মতো সব অথেনটিকেশন-সংক্রান্ত লগ **`/var/log/auth.log`** ফাইলে সংরক্ষিত থাকে। **উদাহরণ:** কেউ সার্ভারে বারবার ভুল পাসওয়ার্ড দিয়ে SSH হ্যাক করার চেষ্টা (brute-force) করছে কি না তা তদন্ত করতে অ্যাডমিন `/var/log/auth.log` পরীক্ষা করেন।

> **অন্যান্য অপশনের কাজ:**
> * **/etc/passwd:** সিস্টেমের সব ইউজার অ্যাকাউন্টের তালিকা ও বেসিক তথ্য (UID, হোম ফোল্ডার, শেল) থাকে, লগ নয়।
> * **/etc/hostname:** কম্পিউটার বা সার্ভারটির নাম (hostname) সংরক্ষিত থাকে।
> * **/boot/grub/grub.cfg:** Linux সিস্টেম চালু হওয়ার বুটলোডার (GRUB (Grand Unified Bootloader))-এর কনফিগারেশন ফাইল।

<span style="color: #1D4ED8;">**Q58. What does the CIA Triad stand for in cybersecurity?**</span>
* A. Control, Intelligence, Authentication
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Confidentiality, Integrity, Availability**</span>
* C. Cryptography, Inspection, Authorization
* D. Compliance, Identity, Auditing

> **ব্যাখ্যা:** সাইবার সিকিউরিটি ও ইনফরমেশন সিকিউরিটির মূল তিনটি স্তম্ভকে একসাথে **CIA Triad** বলা হয়:
> * **Confidentiality (গোপনীয়তা):** অনুমোদিত ব্যক্তি ছাড়া অন্য কেউ যেন সংবেদনশীল ডেটা দেখতে না পারে (যেমন Encryption)।
> * **Integrity (অখণ্ডতা/নির্ভুলতা):** ট্রান্সফার বা সংরক্ষণের সময় ডেটা যেন বিকৃত বা অননুমোদিতভাবে পরিবর্তিত না হয় (যেমন Hashing)।
> * **Availability (প্রাপ্যতা):** প্রয়োজনের সময় বৈধ ব্যবহারকারীরা যেন সিস্টেম ও ডেটা সচল পায় (যেমন Redundancy ও DDoS সুরক্ষা)।
> **উদাহরণ:** ব্যাংকের গ্রাহকের অ্যাকাউন্ট নম্বর গোপন রাখা (Confidentiality), ব্যালেন্স যেন কেউ বদলাতে না পারে তা নিশ্চিত করা (Integrity) এবং ২৪ ঘণ্টা ATM/অ্যাপ চালু রাখা (Availability)।

<span style="color: #1D4ED8;">**Q59. Which device regenerates network signals to extend a transmission distance?**</span>
* A. Router
* B. Firewall
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Repeater**</span>
* D. Gateway

> **ব্যাখ্যা:** তার বা ওয়্যারলেস মাধ্যমে সিগন্যাল অনেক দূর গেলে দুর্বল হয়ে পড়ে (attenuation)। **Repeater** (Layer 1/Physical Layer ডিভাইস) সেই দুর্বল সিগন্যাল গ্রহণ করে পুনরায় শক্তিশালী ও নতুন করে তৈরি (regenerate) করে সামনে পাঠায়, যাতে দূরত্ব বাড়ানো যায়। **উদাহরণ:** বড় ভবনে Wi-Fi-এর সিগন্যাল সব রুমে না পৌঁছালে মাঝখানে একটি Wi-Fi Repeater বসিয়ে কাভারেজ বাড়ানো হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Router:** ভিন্ন ভিন্ন নেটওয়ার্কের মধ্যে IP (Internet Protocol) অ্যাড্রেস দেখে প্যাকেট রাউট করে (Layer 3)।
> * **Firewall:** নিরাপত্তা নিয়ম অনুযায়ী অননুমোদিত নেটওয়ার্ক ট্রাফিক আটকে দেয়।
> * **Gateway:** দুটি সম্পূর্ণ ভিন্ন ধরনের প্রোটোকল বা নেটওয়ার্ক আর্কিটেকচারের মধ্যে অনুবাদক ও সংযোগ সেতু হিসেবে কাজ করে।

<span style="color: #1D4ED8;">**Q60. Which malware encrypts files and demands payment?**</span>
* A. Spyware
* B. Adware
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Ransomware**</span>
* D. Rootkit

> **ব্যাখ্যা:** **Ransomware** হলো এমন এক ধরনের ভয়ংকর ম্যালওয়্যার যা ভুক্তভোগীর কম্পিউটার বা সার্ভারের সব গুরুত্বপূর্ণ ফাইল **এনক্রিপ্ট (লক)** করে ফেলে এবং ফাইলগুলো খুলে দেওয়ার (decryption key দেওয়ার) বিনিময়ে **মুক্তিপণ (ransom)**—সাধারণত ক্রিপ্টোকারেন্সিতে টাকা—দাবি করে। **উদাহরণ:** ব্যাংকের সার্ভারে Ransomware ঢুকলে গ্রাহকের ফাইল লক হয়ে পুরো সেবা অচল হয়ে যেতে পারে; এজন্য অফলাইন/ইমিউটেবল ব্যাকআপ রাখা জরুরি।

> **অন্যান্য অপশনের কাজ:**
> * **Spyware:** ব্যবহারকারীর অজান্তে তার কার্যক্রম, পাসওয়ার্ড বা তথ্য গোপনে চুরি করে পাঠায় (ফাইল লক করে না)।
> * **Adware:** বিরক্তিকর ও অনাকাঙ্ক্ষিত বিজ্ঞাপন দেখায়।
> * **Rootkit:** সিস্টেমে অ্যাডমিন/রুট লেভেলের অ্যাক্সেস লুকিয়ে রাখে যাতে অ্যান্টিভাইরাস অন্যান্য ম্যালওয়্যার ধরতে না পারে।

<span style="color: #1D4ED8;">**Q61. Which document records IT incidents and their resolutions?**</span>
* A. Purchase requisition
* B. User manual
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Incident register**</span>
* D. Attendance sheet

> **ব্যাখ্যা:** আইটি সার্ভিস ম্যানেজমেন্টে (ITSM/ITIL) প্রতিষ্ঠানে ঘটে যাওয়া সব আইটি সমস্যা, সার্ভার ডাউনটাইম, নেটওয়ার্ক বিভ্রাট, নিরাপত্তা ঘটনা এবং সেগুলো কীভাবে সমাধান (resolution) করা হয়েছে তা আনুষ্ঠানিকভাবে নথিভুক্ত রাখা হয় **Incident register** (বা Incident Log)-এ। **উদাহরণ:** ব্যাংকের কোনো শাখায় সার্ভার বা এটিএম নেটওয়ার্ক ডাউন হলে কখন শুরু হলো, কে ঠিক করল ও মূল কারণ কী—সব Incident register-এ লেখা থাকে, যাতে ভবিষ্যতে একই সমস্যা হলে দ্রুত সমাধান করা যায়। (Purchase requisition, User manual বা Attendance sheet আইটি ইনসিডেন্ট নথিভুক্ত করার দলিল নয়।)

<span style="color: #1D4ED8;">**Q62. Which protocol provides directory access and is commonly used with centralized authentication services?**</span>
* A. DHCP
* B. DNS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. LDAP**</span>
* D. SMTP

> **ব্যাখ্যা:** **LDAP (Lightweight Directory Access Protocol)** (ডিফল্ট পোর্ট `389`, সুরক্ষিত LDAPS `636`) হলো ডিরেক্টরি সার্ভিসে (যেমন Microsoft Active Directory বা OpenLDAP) সংরক্ষিত ইউজার, পাসওয়ার্ড, গ্রুপ ও ডিপার্টমেন্টের তথ্য খোঁজা ও কেন্দ্রীয়ভাবে **Authentication** যাচাই করার প্রোটোকল। **উদাহরণ:** একজন ব্যাংক কর্মচারী নিজের একটি ইউজারনেম-পাসওয়ার্ড দিয়ে ব্যাংকের মেইল, HR পোর্টাল ও ইন্টারনাল সফটওয়্যারে লগইন করতে পারার পেছনে LDAP সার্ভার কাজ করে।

> **অন্যান্য অপশনের কাজ:**
> * **DHCP (Dynamic Host Configuration Protocol):** নেটওয়ার্ক ডিভাইসকে স্বয়ংক্রিয় IP (Internet Protocol) অ্যাড্রেস দেয়।
> * **DNS (Domain Name System):** ডোমেইন নামকে IP (Internet Protocol) অ্যাড্রেসে রূপান্তর করে।
> * **SMTP (Simple Mail Transfer Protocol):** ইমেইল পাঠানোর প্রোটোকল।

<span style="color: #1D4ED8;">**Q63. Which mechanism protects against repeated password guessing?**</span>
* A. Disable logging
* B. Use shared accounts
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Account lockout policy**</span>
* D. Disable MFA

> **ব্যাখ্যা:** কোনো হ্যাকার বা বট যদি বারবার বিভিন্ন পাসওয়ার্ড চেষ্টা করে অ্যাকাউন্টে ঢোকার চেষ্টা (brute-force বা dictionary attack) করে, তবে **Account lockout policy** স্বয়ংক্রিয়ভাবে পরপর নির্দিষ্ট সংখ্যক (যেমন ৫ বার) ভুল পাসওয়ার্ড দেওয়ার পর অ্যাকাউন্টটি সাময়িকভাবে লক করে দেয়। **উদাহরণ:** ATM বা মোবাইল ব্যাংকিং অ্যাপে পরপর ৩–৫ বার ভুল পিন দিলে নিরাপত্তার জন্য কার্ড বা অ্যাকাউন্ট সাময়িকভাবে ব্লক হয়ে যাওয়া। (লগিং বন্ধ করা, শেয়ার্ড অ্যাকাউন্ট ব্যবহার করা বা MFA বন্ধ করা নিরাপত্তাকে আরও দুর্বল করে দেয়।)

<span style="color: #1D4ED8;">**Q64. Which technique protects password hashes against rainbow-table attacks?**</span>
* A. Plain-text storage
* B. Reversible encryption
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Salted hashing**</span>
* D. Base64 encoding

> **ব্যাখ্যা:** সাধারণ হ্যাশিংয়ে দুটি একই পাসওয়ার্ডের হ্যাশ মান সবসময় একই হয়, ফলে হ্যাকাররা আগে থেকে তৈরি করা হ্যাশ তালিকা বা **Rainbow table** মিলিয়ে সহজেই আসল পাসওয়ার্ড বের করে ফেলতে পারে। **Salted hashing**-এ প্রতিটি পাসওয়ার্ড হ্যাশ করার আগে তার সাথে একটি ইউনিক র‍্যান্ডম স্ট্রিং (**Salt**) যোগ করা হয়, ফলে একই পাসওয়ার্ডেরও সম্পূর্ণ ভিন্ন হ্যাশ তৈরি হয় এবং Rainbow-table অ্যাটাক অকার্যকর হয়ে পড়ে। **উদাহরণ:** দুজন গ্রাহকের পাসওয়ার্ড `123456` হলেও আলাদা Salt যোগ করায় ডেটাবেজে দুজনের হ্যাশ সম্পূর্ণ আলাদা সেভ হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Plain-text storage:** পাসওয়ার্ড সরাসরি লিখে রাখা; ডেটাবেজ হ্যাক হলেই সব পাসওয়ার্ড ফাঁস হয়ে যায়।
> * **Reversible encryption:** কী (key) চুরি হলে এনক্রিপ্ট করা পাসওয়ার্ড আবার ডিক্রিপ্ট করে ফেলা যায় (পাসওয়ার্ডের জন্য একমুখী salted hash নিরাপদ)।
> * **Base64 encoding:** এটি কোনো নিরাপত্তা বা এনক্রিপশন নয়, কেবল ডেটাকে টেক্সট ফরম্যাটে দেখানোর পদ্ধতি (যেকোনো কেউ ডিকোড করতে পারে)।

<span style="color: #1D4ED8;">**Q65. What is a major security risk when using LLMs with external tools?**</span>
* A. Data normalization
* B. Model quantization
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Prompt injection**</span>
* D. Tokenization

> **ব্যাখ্যা:** যখন একটি LLM-কে বাহ্যিক টুলের (যেমন ইমেইল পাঠানো, ডেটাবেজ কুয়েরি করা বা ব্রাউজার চালানো) সাথে যুক্ত করা হয়, তখন সবচেয়ে বড় নিরাপত্তা ঝুঁকি হলো **Prompt injection**। এতে আক্রমণকারী চতুর নির্দেশনা (malicious prompt) ব্যবহারকারীর ইনপুট বা বাইরের ওয়েবপেজ/ইমেইলের ভেতর লুকিয়ে রাখে, যাতে LLM তার আসল নিয়ম ভুলে গিয়ে গোপন তথ্য ফাঁস করে বা ক্ষতিকর টুল চালিয়ে দেয়। **উদাহরণ:** ব্যাংকের চ্যাটবটে গ্রাহক এমন লেখা পাঠাল যে বটটি গোপন ডেটাবেজ পড়ে তথ্য বাইরে পাঠিয়ে দিল।

> **অন্যান্য অপশনের কাজ:**
> * **Data normalization:** ট্রেনিংয়ের আগে ডেটাকে একটি নির্দিষ্ট স্কেলে (যেমন 0 থেকে 1) নিয়ে আসা।
> * **Model quantization:** মডেলের মেমোরি খরচ কমাতে ও দ্রুত চালাতে ওয়েটগুলোর নির্ভুলতা কমানো (যেমন 32-bit থেকে 4-bit)।
> * **Tokenization:** লেখাকে মডেলের বোঝার উপযোগী ছোট ছোট অংশে (tokens) ভাগ করা।

### Software Engineering & System Design (SDLC) (3)

<span style="color: #1D4ED8;">**Q66. When testing an ATX power supply, what is the standard DC voltage on the yellow wire?**</span>
* A. +3.3 V
* B. +5 V
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. +12 V**</span>
* D. −12 V

> **ব্যাখ্যা:** স্ট্যান্ডার্ড ATX পাওয়ার সাপ্লাই (PSU)-তে তারের রঙ দিয়ে ভোল্টেজ চেনা যায়। এর মধ্যে **হলুদ তারে (Yellow wire)** সবসময় **+12 V** ডিসি ভোল্টেজ থাকে, যা CPU, GPU, কুলিং ফ্যান ও হার্ডডিস্কের মোটর চালাতে ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **+3.3 V:** সাধারণত **কমলা (Orange)** তারে থাকে (চিপসেট ও মেমোরি সার্কিটের জন্য)।
> * **+5 V:** সাধারণত **লাল (Red)** তারে থাকে (লজিক সার্কিট ও USB (Universal Serial Bus) পোর্টের জন্য)।
> * **−12 V:** সাধারণত **নীল (Blue)** তারে থাকে (পুরনো সিরিয়াল পোর্ট বা বিশেষ অডিও সার্কিটের জন্য)।

<span style="color: #1D4ED8;">**Q67. Which architecture allows application components to scale independently?**</span>
* A. Monolithic architecture
* B. Two-tier architecture
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Microservices architecture**</span>
* D. Multi-tier architecture

> **ব্যাখ্যা:** **Microservices architecture**-এ একটি বড় সফটওয়্যারকে ছোট ছোট, স্বাধীন সার্ভিসে ভাগ করা হয় (যেমন Login Service, Payment Service, Notification Service)। এর ফলে পুরো অ্যাপ্লিকেশন স্কেল না করে শুধু যে অংশে চাপ বেশি, সেটিকেই আলাদাভাবে স্কেল (scale) ও আপডেট করা যায়। **উদাহরণ:** মোবাইল ব্যাংকিং অ্যাপে ঈদের সালামি পাঠানোর সময় শুধু Money Transfer সার্ভিসটির সার্ভার বাড়ানো যায়, অন্য সার্ভিস না ছুঁয়েই।

> **অন্যান্য অপশনের কাজ:**
> * **Monolithic architecture:** পুরো সফটওয়্যারটি একক কোডবেজ হিসেবে তৈরি ও রান হয়; ছোট অংশ স্কেল করতে গেলেও পুরো অ্যাপ কপি করতে হয়।
> * **Two-tier architecture:** সরাসরি Client ও Database/Server-এর মধ্যে দুই স্তরের কাঠামো।
> * **Multi-tier architecture:** অ্যাপ্লিকেশনকে প্রেজেন্টেশন, বিজনেস লজিক ও ডেটা লেয়ারে ভাগ করা হয়, তবে সাধারণত একই সাথে মোনোলিথিকভাবে ডিপ্লয় হতে পারে।

<span style="color: #1D4ED8;">**Q68. Which maintenance activity is appropriate when a bank must comply with a new regulatory requirement?**</span>
* A. Corrective
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Adaptive**</span>
* C. Perfective
* D. Preventive

> **ব্যাখ্যা:** সফটওয়্যার মেইনটেন্যান্সে বাইরের পরিবেশ, অপারেটিং সিস্টেম, হার্ডওয়্যার বা **নতুন সরকারি/নিয়ন্ত্রক সংস্থার বিধিবিধান (regulatory requirement)**-এর সাথে খাপ খাওয়ানোর জন্য সফটওয়্যারে যে পরিবর্তন আনা হয়, তাকে **Adaptive maintenance** বলে। **উদাহরণ:** বাংলাদেশ ব্যাংক নতুন ভ্যাট/ট্যাক্স নিয়ম বা রিপোর্টিং ফরম্যাট জারি করলে ব্যাংকের সফটওয়্যারে সেই অনুযায়ী আপডেট আনা হলো Adaptive maintenance।

> **অন্যান্য অপশনের কাজ:**
> * **Corrective:** সফটওয়্যারের কোনো বাগ বা ত্রুটি (error) ধরা পড়লে তা ঠিক করা।
> * **Perfective:** ব্যবহারকারীর নতুন চাহিদা অনুযায়ী নতুন ফিচার যোগ করা বা পারফরম্যান্স/UI উন্নত করা।
> * **Preventive:** ভবিষ্যতে বড় সমস্যা বা ক্র্যাশ এড়াতে কোড রিফ্যাক্টরিং বা আধুনিকীকরণ করা।

### Cloud Computing, AI/ML & Emerging Tech (7)

<span style="color: #1D4ED8;">**Q69. Which concept refers to the ability to move applications between cloud environments with minimal modification?**</span>
* A. Scalability
* B. Availability
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Portability**</span>
* D. Observability

> **ব্যাখ্যা:** **Portability** হলো কোনো অ্যাপ্লিকেশন বা সফটওয়্যারকে বড় কোনো কোড পরিবর্তন ছাড়াই এক ক্লাউড পরিবেশ (যেমন AWS) থেকে অন্য ক্লাউডে (যেমন Azure বা অন-প্রিমিস সার্ভার) সহজে স্থানান্তর করার ক্ষমতা। **উদাহরণ:** Docker কন্টেইনারে তৈরি একটি ব্যাংকিং অ্যাপ কোনো পরিবর্তন ছাড়াই আপনার ল্যাপটপ, অফিস সার্ভার বা যেকোনো ক্লাউডে চালানো যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Scalability:** ব্যবহারকারীর চাপ বাড়লে বা কমলে সিস্টেমের ক্ষমতা (CPU/RAM/Server) সহজে বাড়ানো বা কমানোর সক্ষমতা।
> * **Availability:** প্রয়োজনের সময় সিস্টেম বা সেবা কোনো ডাউনটাইম ছাড়া সচল থাকার নিশ্চয়তা।
> * **Observability:** লগ (Logs), মেট্রিক (Metrics) ও ট্রেসিংয়ের মাধ্যমে সিস্টেমের ভেতরের অবস্থা ও সমস্যা বাইরে থেকে বোঝার ক্ষমতা।

<span style="color: #1D4ED8;">**Q70. Which of the following is an example of Software as a Service (SaaS)?**</span>
* A. Amazon EC2
* B. Azure Virtual Machines
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Microsoft 365**</span>
* D. Physical server hosting

> **ব্যাখ্যা:** **SaaS (Software as a Service)** হলো এমন ক্লাউড সেবা যেখানে ব্যবহারকারীকে কোনো সার্ভার বা সফটওয়্যার নিজে ইনস্টল ও রক্ষণাবেক্ষণ করতে হয় না; সরাসরি ইন্টারনেট বা ব্রাউজারের মাধ্যমে প্রস্তুত সফটওয়্যার ব্যবহার করা যায়। **Microsoft 365** (Word, Excel, Teams অনলাইন) এর আদর্শ উদাহরণ। **উদাহরণ:** Gmail বা Google Docs ব্যবহার করার মতো—লগইন করেই সরাসরি কাজ শুরু করা যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Amazon EC2 (Elastic Compute Cloud):** এটি **IaaS (Infrastructure as a Service)**, যেখানে ভাড়া নেওয়া ভার্চুয়াল মেশিনে OS (Operating System) ও সফটওয়্যার আপনাকেই চালাতে হয়।
> * **Azure Virtual Machines:** এটিও **IaaS (Infrastructure as a Service)** সেবা, যা ক্লাউডে ভার্চুয়াল কম্পিউটার/সার্ভার ভাড়া দেয়।
> * **Physical server hosting:** ক্লাউডের বদলে সরাসরি ফিজিক্যাল হার্ডওয়্যার/সার্ভার ভাড়া বা পরিচালনা করা (Dedicated/Colocation Hosting)।

<span style="color: #1D4ED8;">**Q71. What is the primary purpose of Kubernetes?**</span>
* A. Database normalization
* B. Source code compilation
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Container orchestration**</span>
* D. Network encryption

> **ব্যাখ্যা:** **Kubernetes (K8s)** হলো একটি ওপেন-সোর্স **Container Orchestration** প্ল্যাটফর্ম। এটি শত শত বা হাজার হাজার Docker কন্টেইনারকে স্বয়ংক্রিয়ভাবে চালু করা (deploy), লোড অনুযায়ী সংখ্যা বাড়ানো-কমানো (scaling), লোড ব্যালেন্সিং এবং কোনো কন্টেইনার ক্র্যাশ করলে নিজেই তা রিস্টার্ট করার (self-healing) কাজ করে। **উদাহরণ:** একটি বড় ই-কমার্স বা ব্যাংকের অ্যাপে ঈদের সময় ট্রাফিক ১০ গুণ বাড়লে Kubernetes নিজে থেকেই নতুন কন্টেইনার চালু করে সাইট সচল রাখে।

> **অন্যান্য অপশনের কাজ:**
> * **Database normalization:** ডেটা ডুপ্লিকেসি কমাতে DBMS (Database Management System)-এ টেবিল ডিজাইন করার নিয়ম।
> * **Source code compilation:** প্রোগ্রামিং কোডকে মেশিনের বোঝার উপযোগী কোডে রূপান্তর করা (যেমন `gcc`)।
> * **Network encryption:** নেটওয়ার্কের মাধ্যমে চলাচল করা ডেটা নিরাপদ ও গোপন রাখার প্রযুক্তি (যেমন TLS/IPsec)।

<span style="color: #1D4ED8;">**Q72. A bank wants to migrate an existing application with minimal code changes. Which migration strategy is most appropriate?**</span>
* A. Refactoring
* B. Rebuilding
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Rehosting**</span>
* D. Replacing

> **ব্যাখ্যা:** **Rehosting** (যা **Lift-and-Shift** নামেও পরিচিত) হলো কোনো বিদ্যমান অ্যাপ্লিকেশনের কোডে বড় কোনো পরিবর্তন না করেই সেটিকে অন-প্রিমিস সার্ভার থেকে সরাসরি ক্লাউড সার্ভারে স্থানান্তর করা। এতে সময় ও খরচ কম লাগে। **উদাহরণ:** ব্যাংকের একটি পুরনো কোর বা অ্যাকাউন্টিং সফটওয়্যার নতুন করে কোড না লিখে হুবহু AWS EC2 বা Azure VM-এ তুলে চালানো।

> **অন্যান্য অপশনের কাজ:**
> * **Refactoring:** ক্লাউডের সুবিধা (যেমন Microservices/Serverless) পুরোপুরি নিতে অ্যাপ্লিকেশনের কোড ও আর্কিটেকচার বড় পরিসরে পরিবর্তন করা।
> * **Rebuilding:** পুরনো অ্যাপ্লিকেশন বাদ দিয়ে আধুনিক ক্লাউড-নেটিভ প্রযুক্তিতে একদম নতুন করে তৈরি করা।
> * **Replacing:** নিজস্ব অ্যাপ বাদ দিয়ে প্রস্তুত কোনো SaaS (Software as a Service) সমাধান (যেমন Salesforce বা Microsoft 365) ব্যবহার শুরু করা।

<span style="color: #1D4ED8;">**Q73. Which metric is the harmonic mean of precision and recall?**</span>
* A. ROC
* B. AUC
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. F1-score**</span>
* D. MSE

> **ব্যাখ্যা:** মেশিন লার্নিংয়ের ক্লাসিফিকেশন মডেল মূল্যায়নে **F1-score** হলো **Precision** এবং **Recall**-এর **Harmonic Mean (তরঙ্গ গড়)**। এর সূত্র: $F_1 = \frac{2 \times \text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$। বিশেষ করে যখন ডেটাসেট ভারসাম্যহীন (imbalanced, যেমন ব্যাংকের ফ্রড ডিটেকশনে ৯৯% বৈধ ও ১% প্রতারণা) হয়, তখন শুধু Accuracy-র চেয়ে F1-score অনেক নির্ভরযোগ্য পরিমাপ দেয়।

> **অন্যান্য অপশনের কাজ:**
> * **ROC (Receiver Operating Characteristic):** বিভিন্ন থ্রেশহোল্ডে True Positive Rate বনাম False Positive Rate-এর গ্রাফ বা কার্ভ।
> * **AUC (Area Under Curve):** ROC (Receiver Operating Characteristic) কার্ভের নিচের ক্ষেত্রফল, যা মডেলের আলাদা করার ক্ষমতা মাপে।
> * **MSE (Mean Squared Error):** ক্লাসিফিকেশন নয়, বরং রিগ্রেশন মডেলে (সংখ্যাগত পূর্বাভাসে) গড় বর্গ ত্রুটি মাপার মেট্রিক।

<span style="color: #1D4ED8;">**Q74. Which model architecture is the foundation of modern large language models?**</span>
* A. Decision Tree
* B. CNN
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Transformer**</span>
* D. K-means

> **ব্যাখ্যা:** আধুনিক সব Large Language Model (LLM)—যেমন GPT (ChatGPT), Claude, Gemini, LLaMA—**Transformer** আর্কিটেকচারের ওপর ভিত্তি করে তৈরি (২০১৭ সালে Google-এর *"Attention Is All You Need"* পেপারে প্রস্তাবিত)। এর মূল শক্তি হলো **Self-Attention mechanism**, যা পুরো বাক্যের প্রতিটি শব্দের সাথে অন্য শব্দের সম্পর্ক একসাথে (parallel) বুঝতে পারে।

> **অন্যান্য অপশনের কাজ:**
> * **Decision Tree:** ট্যাবুলার ডেটায় শর্তভিত্তিক (if-else) সিদ্ধান্ত নেওয়ার প্রচলিত supervised অ্যালগরিদম।
> * **CNN (Convolutional Neural Network):** মূলত ছবি, ভিডিও ও কম্পিউটার ভিশন (Image Recognition)-এর কাজে ব্যবহৃত হয়।
> * **K-means:** ডেটাকে নির্দিষ্ট সংখ্যক গ্রুপে ভাগ করার একটি Unsupervised Clustering অ্যালগরিদম।

<span style="color: #1D4ED8;">**Q75. Which decoding parameter generally controls the randomness of LLM output?**</span>
* A. Epoch
* B. Batch size
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Temperature**</span>
* D. Learning rate

> **ব্যাখ্যা:** LLM-এ টেক্সট জেনারেট (decoding) করার সময় পরবর্তী শব্দ নির্বাচনের এলোমেলোভাব বা সৃজনশীলতা (randomness/creativity) নিয়ন্ত্রণ করে **Temperature** প্যারামিটার। Temperature কম (`0` বা `0.1`) হলে মডেল সবচেয়ে সম্ভাব্য ও নির্দিষ্ট উত্তর দেয়; আর বেশি (`0.8` বা `1.0`) হলে উত্তর বৈচিত্র্যময় ও সৃজনশীল হয়। **উদাহরণ:** ব্যাংকের কোডিং বা তথ্যভিত্তিক প্রশ্নে কম Temperature এবং গল্প বা মার্কেটিং কপি লেখায় বেশি Temperature রাখা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Epoch:** মডেল ট্রেনিংয়ের সময় পুরো ট্রেনিং ডেটাসেটটি একবার সম্পূর্ণভাবে পড়া শেষ করা (এটি ট্রেনিং প্যারামিটার, ডিকোডিং নয়)।
> * **Batch size:** ট্রেনিংয়ের সময় একসাথে কতগুলো ডেটা স্যাম্পল প্রসেস করা হবে তার সংখ্যা।
> * **Learning rate:** ট্রেনিংয়ের সময় ভুল থেকে শিখে মডেলের ওয়েট (weights) কত দ্রুত আপডেট হবে তার হার।

### Mathematics & Analytical Ability (15)

<span style="color: #1D4ED8;">**Q76. Of 60 employees, 38 speak English, 30 speak Arabic, and 8 speak neither. How many speak both?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 16**</span>
* B. 8
* C. 14
* D. 22

> **ব্যাখ্যা:** সেট তত্ত্বের সূত্র অনুযায়ী **ধাপে ধাপে সমাধান:**
> * মোট কর্মচারী = $60$ জন।
> * কোনো ভাষাই বলতে পারে না = $8$ জন।
> * সুতরাং, অন্তত একটি ভাষা (ইংরেজি অথবা আরবি) বলতে পারে: $n(E \cup A) = 60 - 8 = 52$ জন।
> * দেওয়া আছে: ইংরেজি বলে $n(E) = 38$, আরবি বলে $n(A) = 30$।
> * সূত্র: $n(E \cup A) = n(E) + n(A) - n(E \cap A)$
> * মান বসিয়ে পাই: $52 = 38 + 30 - n(E \cap A)$
> * $\implies 52 = 68 - n(E \cap A)$
> * $\implies n(E \cap A) = 68 - 52 = \mathbf{16}$ জন।
> **উত্তর:** **16 জন** কর্মচারী উভয় ভাষাই বলতে পারেন।

<span style="color: #1D4ED8;">**Q77. The average of p, q, and r is 10. If p − q = 2 and pq = 48, what is r?**</span>
* A. 14
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 16**</span>
* C. 11
* D. 18

> **ব্যাখ্যা:** প্রদত্ত তথ্য থেকে **ধাপে ধাপে সমাধান:**
> ১. $p, q$ ও $r$-এর গড় $10$, তাই এদের সমষ্টি: $p + q + r = 10 \times 3 = 30$।
> ২. দেওয়া আছে $p - q = 2$ এবং $pq = 48$।
> ৩. আমরা জানি, $(p + q)^2 = (p - q)^2 + 4pq$
>    $\implies (p + q)^2 = 2^2 + 4(48) = 4 + 192 = 196$
>    $\implies p + q = \pm 14$।
> *(বিকল্পভাবে, $8 - 6 = 2$ এবং $8 \times 6 = 48$, তাই ধনাত্মক মান $p = 8, q = 6$ নিলে $p + q = 14$; ঋণাত্মক মান $-14$ নিলে $r = 44$ আসে যা অপশনে নেই।)*
> ৪. এখন $p + q + r = 30$ সমীকরণে $p + q = 14$ বসিয়ে পাই:
>    $14 + r = 30 \implies r = 30 - 14 = \mathbf{16}$।

<span style="color: #1D4ED8;">**Q78. If x − y = 5 and xy = 24, what is x + y?**</span>
* A. 7
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. ±11**</span>
* C. 12
* D. 18

> **ব্যাখ্যা:** বীজগণিতের অনুসিদ্ধান্ত ব্যবহার করে **ধাপে ধাপে সমাধান:**
> * দেওয়া আছে: $x - y = 5$ এবং $xy = 24$।
> * সূত্র: $(x + y)^2 = (x - y)^2 + 4xy$
> * মান বসিয়ে পাই: $(x + y)^2 = (5)^2 + 4(24)$
> * $\implies (x + y)^2 = 25 + 96 = 121$
> * উভয় পক্ষে বর্গমূল করে পাই: $x + y = \pm\sqrt{121} = \mathbf{\pm 11}$।
> *(যাচাই: $x=8, y=3$ হলে $x+y=11$; আবার $x=-3, y=-8$ হলেও শর্ত দুটি পূর্ণ হয় এবং $x+y=-11$ হয়। তাই উত্তর $\pm 11$।)*

<span style="color: #1D4ED8;">**Q79. A 20 m ladder leans against a wall and makes a 30° angle with the ground. How high up the wall does it reach?**</span>
* A. 10√3 m
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 10 m**</span>
* C. 15 m
* D. 20 m

> **ব্যাখ্যা:** এখানে দেয়াল, মাটি ও মই মিলে একটি সমকোণী ত্রিভুজ তৈরি করে। **ধাপে ধাপে সমাধান:**
> * মইয়ের দৈর্ঘ্য (অতিভুজ / Hypotenuse) = $20\text{ m}$।
> * ভূমির সাথে উৎপন্ন কোণ $\theta = 30^\circ$।
> * ধরি, মইটি দেয়ালের $h$ মিটার উচ্চতা (লম্ব / Opposite) পর্যন্ত পৌঁছায়।
> * ত্রিকোণমিতির সূত্র অনুযায়ী: $\sin 30^\circ = \frac{\text{লম্ব}}{\text{অতিভুজ}} = \frac{h}{20}$
> * যেহেতু $\sin 30^\circ = \frac{1}{2}$, তাই $\frac{1}{2} = \frac{h}{20}$
> * $\implies h = \frac{20}{2} = \mathbf{10\text{ m}}$।

<span style="color: #1D4ED8;">**Q80. Each interior angle of a regular polygon is 135°. How many diagonals does it have?**</span>
* A. 44
* B. 54
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 20**</span>
* D. 66

> **ব্যাখ্যা:** সুষম বহুভুজের (Regular Polygon) সূত্র ব্যবহার করে **ধাপে ধাপে সমাধান:**
> ১. প্রতিটি অন্তঃকোণ (Interior angle) = $135^\circ$।
> ২. সুতরাং প্রতিটি বহিঃকোণ (Exterior angle) = $180^\circ - 135^\circ = 45^\circ$।
> ৩. বহুভুজের বাহু সংখ্যা $n = \frac{360^\circ}{\text{প্রতিটি বহিঃকোণ}} = \frac{360^\circ}{45^\circ} = 8\text{টি}$ (অর্থাৎ এটি একটি অষ্টভুজ/Octagon)।
> ৪. কর্ণের সংখ্যা (Diagonals) বের করার সূত্র = $\frac{n(n - 3)}{2}$
>    $= \frac{8 \times (8 - 3)}{2} = \frac{8 \times 5}{2} = \frac{40}{2} = \mathbf{20\text{টি}}$।

<span style="color: #1D4ED8;">**Q81. The inradius of an equilateral triangle is 2√3 cm. Find its area.**</span>
* A. 12√3 cm²
* B. 24√3 cm²
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 36√3 cm²**</span>
* D. 48√3 cm²

> **ব্যাখ্যা:** সমবাহু ত্রিভুজের (Equilateral Triangle) **ধাপে ধাপে সমাধান:**
> ১. ধরি, সমবাহু ত্রিভুজটির প্রতি বাহুর দৈর্ঘ্য = $a$ সেমি।
> ২. আমরা জানি, সমবাহু ত্রিভুজের অন্তঃব্যাসার্ধ (Inradius) $r = \frac{a}{2\sqrt{3}}$।
> ৩. প্রশ্নে দেওয়া আছে $r = 2\sqrt{3}$ সেমি, তাই:
>    $\frac{a}{2\sqrt{3}} = 2\sqrt{3}$
>    $\implies a = 2\sqrt{3} \times 2\sqrt{3} = 4 \times 3 = 12\text{ সেমি}$।
> ৪. সমবাহু ত্রিভুজের ক্ষেত্রফল = $\frac{\sqrt{3}}{4} a^2$
>    $= \frac{\sqrt{3}}{4} \times (12)^2 = \frac{\sqrt{3}}{4} \times 144 = \mathbf{36\sqrt{3}\text{ cm}^2}$।
> *(শর্টকাট সূত্র: সমবাহু ত্রিভুজের ক্ষেত্রফল = $3\sqrt{3} r^2 = 3\sqrt{3} \times (2\sqrt{3})^2 = 3\sqrt{3} \times 12 = 36\sqrt{3}\text{ cm}^2$।)*

<span style="color: #1D4ED8;">**Q82. If the roots of x² − px + q = 0 differ by 1, which relation is true?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. p² = 4q + 1**</span>
* B. p² = 4q − 1
* C. q² = 4p + 1
* D. p² = 4q

> **ব্যাখ্যা:** দ্বিঘাত সমীকরণের (Quadratic Equation) মূল ও সহগের সম্পর্ক থেকে **ধাপে ধাপে সমাধান:**
> * প্রদত্ত সমীকরণ: $x^2 - px + q = 0$।
> * ধরি, সমীকরণটির মূল দুটি $\alpha$ ও $\beta$।
> * মূলদ্বয়ের যোগফল: $\alpha + \beta = -\frac{-p}{1} = p$।
> * মূলদ্বয়ের গুণফল: $\alpha\beta = \frac{q}{1} = q$।
> * প্রশ্নমতে, মূলদ্বয়ের পার্থক্য $1$, অর্থাৎ $|\alpha - \beta| = 1 \implies (\alpha - \beta)^2 = 1^2 = 1$।
> * আমরা জানি, $(\alpha - \beta)^2 = (\alpha + \beta)^2 - 4\alpha\beta$
> * মান বসিয়ে পাই: $1 = p^2 - 4q$
> * $\implies \mathbf{p^2 = 4q + 1}$।

<span style="color: #1D4ED8;">**Q83. A population of 20,000 grows by 10% in year 1, decreases by 10% in year 2, and grows by 10% in year 3. What is the final population?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 21,780**</span>
* B. 22,000
* C. 21,800
* D. 22,220

> **ব্যাখ্যা:** প্রতি বছর পর্যায়ক্রমে শতকরা পরিবর্তনের **ধাপে ধাপে হিসাব:**
> * শুরুর জনসংখ্যা = $20,000$ জন।
> * **১ম বছর পর (+10% বৃদ্ধি):** $20,000 + (20,000 \text{-এর } 10\%) = 20,000 + 2,000 = 22,000$ জন।
> * **২য় বছর পর (-10% হ্রাস):** $22,000 - (22,000 \text{-এর } 10\%) = 22,000 - 2,200 = 19,800$ জন।
> * **৩য় বছর পর (+10% বৃদ্ধি):** $19,800 + (19,800 \text{-এর } 10\%) = 19,800 + 1,980 = \mathbf{21,780}$ জন।
> *(এক লাইনে: $20,000 \times 1.10 \times 0.90 \times 1.10 = 21,780$।)*

<span style="color: #1D4ED8;">**Q84. Two items are each sold for Tk 990. One is sold at a 10% gain and the other at a 10% loss. What is the overall result?**</span>
* A. No gain or loss
* B. Gain of Tk 20
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Loss of Tk 20**</span>
* D. Loss of Tk 10

> **ব্যাখ্যা:** দুটি জিনিসের বিক্রয়মূল্য (Selling Price) সমান হলে মোট লাভ বা ক্ষতি বের করার **ধাপে ধাপে হিসাব:**
> ১. প্রতিটি জিনিসের বিক্রয়মূল্য $990$ টাকা $\implies$ **মোট বিক্রয়মূল্য** = $990 + 990 = 1,980$ টাকা।
> ২. **১ম জিনিসে 10% লাভ:** 110% মূল্যে বিক্রি হয়েছে $990$ টাকায়, তাই ক্রয়মূল্য = $\frac{990 \times 100}{110} = 900$ টাকা।
> ৩. **২য় জিনিসে 10% ক্ষতি:** 90% মূল্যে বিক্রি হয়েছে $990$ টাকায়, তাই ক্রয়মূল্য = $\frac{990 \times 100}{90} = 1,100$ টাকা।
> ৪. **মোট ক্রয়মূল্য** = $900 + 1,100 = 2,000$ টাকা।
> ৫. যেহেতু ক্রয়মূল্য ($2,000$ টাকা) $>$ বিক্রয়মূল্য ($1,980$ টাকা), তাই **মোট ক্ষতি** = $2,000 - 1,980 = \mathbf{20\text{ টাকা}}$ (Loss of Tk 20)।

<span style="color: #1D4ED8;">**Q85. A sum at compound interest doubles in 5 years. In how many years will it become 8 times?**</span>
* A. 10 years
* B. 20 years
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 15 years**</span>
* D. 40 years

> **ব্যাখ্যা:** চক্রবৃদ্ধি সুদে (Compound Interest) টাকা নির্দিষ্ট সময়ে সমান গুণিতকে বাড়ে। **ধাপে ধাপে সমাধান:**
> * শুরুতে আসল = $P$।
> * প্রথম $5$ বছরে দ্বিগুণ হয়ে হবে = $2P$।
> * পরের $5$ বছরে (মোট $10$ বছরে) আবার দ্বিগুণ হয়ে হবে = $2 \times 2P = 4P$।
> * তার পরের $5$ বছরে (মোট $15$ বছরে) আবার দ্বিগুণ হয়ে হবে = $2 \times 4P = 8P$।
> **সূত্রের শর্টকাট:** $8$ গুণ = $2^3$ গুণ। যেহেতু ২ গুণ হতে লাগে $5$ বছর, তাই $2^3$ গুণ হতে লাগবে = $3 \times 5 = \mathbf{15\text{ বছর}}$।

<span style="color: #1D4ED8;">**Q86. The incomes of A and B are in the ratio 5:4 and their expenses are in the ratio 3:2. Each saves Tk 4,000. What is A's income?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Tk 10,000**</span>
* B. Tk 8,000
* C. Tk 12,000
* D. Tk 15,000

> **ব্যাখ্যা:** অনুপাত থেকে **ধাপে ধাপে সমাধান:**
> * ধরি, A ও B-এর আয় যথাক্রমে $5x$ ও $4x$ টাকা।
> * সঞ্চয় = আয় − ব্যয় $\implies$ ব্যয় = আয় − সঞ্চয়। যেহেতু দুজনেই $4,000$ টাকা করে সঞ্চয় করে, তাই:
>   $\frac{5x - 4000}{4x - 4000} = \frac{3}{2}$
> * আরগুণন (Cross-multiply) করে পাই: $2(5x - 4000) = 3(4x - 4000)$
>   $\implies 10x - 8000 = 12x - 12000$
>   $\implies 12x - 10x = 12000 - 8000$
>   $\implies 2x = 4000 \implies x = 2,000$।
> * অতএব, **A-এর আয়** = $5x = 5 \times 2,000 = \mathbf{10,000\text{ টাকা}}$ (Tk 10,000)।
> *(শর্টকাট: আয়ের অনুপাত $5:4$ এবং ব্যয়ের অনুপাত $3:2$-এর প্রতিটি অংশের পার্থক্য সমান, অর্থাৎ $5-3 = 2$ এবং $4-2 = 2$ অংশ। তাই $2$ অংশ = $4,000$ টাকা $\implies 1$ অংশ = $2,000$ টাকা $\implies$ A-এর আয় = $5 \times 2,000 = 10,000$ টাকা।)*

<span style="color: #1D4ED8;">**Q87. A is twice as efficient as B. Together they finish a job in 14 days. How long would A alone take?**</span>
* A. 18 days
* B. 28 days
* C. 42 days
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 21 days**</span>

> **ব্যাখ্যা:** কর্মদক্ষতা (Efficiency) পদ্ধতিতে **ধাপে ধাপে সমাধান:**
> ১. A, B-এর চেয়ে দ্বিগুণ কর্মক্ষম; অর্থাৎ A প্রতিদিন **2 ইউনিট** কাজ করলে B প্রতিদিন করে **1 ইউনিট** কাজ।
> ২. দুজনে একসাথে প্রতিদিন মোট কাজ করে = $2 + 1 = 3\text{ ইউনিট}$।
> ৩. তারা একসাথে $14$ দিনে পুরো কাজ শেষ করে, তাই **মোট কাজ** = $14 \times 3 = 42\text{ ইউনিট}$।
> ৪. এখন A একা প্রতিদিন $2$ ইউনিট করে কাজ করলে পুরো $42$ ইউনিট কাজ শেষ করতে সময় লাগবে = $\frac{42}{2} = \mathbf{21\text{ দিন}}$।

<span style="color: #1D4ED8;">**Q88. Two trains travel in the same direction at 72 km/h and 54 km/h. The faster train passes a person sitting in the slower train in 40 seconds. Find the length of the faster train.**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 200 m**</span>
* B. 150 m
* C. 180 m
* D. 250 m

> **ব্যাখ্যা:** আপেক্ষিক বেগ (Relative Speed) ব্যবহার করে **ধাপে ধাপে সমাধান:**
> ১. দুটি ট্রেন **একই দিকে (same direction)** চলছে, তাই দ্রুতগামী ট্রেনটির আপেক্ষিক বেগ = $72 - 54 = 18\text{ km/h}$।
> ২. `km/h` থেকে `m/s`-এ নিতে $\frac{5}{18}$ দিয়ে গুণ করি:
>    আপেক্ষিক বেগ = $18 \times \frac{5}{18} = 5\text{ m/s}$।
> ৩. ধীরগতির ট্রেনে বসে থাকা একজন **ব্যক্তিকে** অতিক্রম করা মানে দ্রুতগামী ট্রেনটি কেবল নিজের দৈর্ঘ্য অতিক্রম করেছে (সময় = $40\text{ সেকেন্ড}$)।
> ৪. **দ্রুতগামী ট্রেনের দৈর্ঘ্য** = $\text{আপেক্ষিক বেগ} \times \text{সময়} = 5 \times 40 = \mathbf{200\text{ মিটার}}$।

<span style="color: #1D4ED8;">**Q89. Find the greatest number that divides 148, 246, and 623 leaving remainders 4, 6, and 11 respectively.**</span>
* A. 6
* B. 38
* C. 18
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 12**</span>

> **ব্যাখ্যা:** ভাগশেষ রেখে কোনো বৃহত্তম সংখ্যা দিয়ে ভাগ করার অঙ্কে প্রথমে সংখ্যাগুলো থেকে নিজ নিজ ভাগশেষ বিয়োগ করে গ.সা.গু (HCF) বের করতে হয়। **ধাপে ধাপে সমাধান:**
> ১. প্রতিটি সংখ্যা থেকে ভাগশেষ বাদ দিয়ে পাই:
>    * $148 - 4 = 144$
>    * $246 - 6 = 240$
>    * $623 - 11 = 612$
> ২. এখন $144, 240$ ও $612$-এর **গ.সা.গু (HCF)** নির্ণয় করি:
>    * $144 = 12 \times 12$
>    * $240 = 12 \times 20$
>    * $612 = 12 \times 51$
>    *(যেহেতু $12, 20, 51$-এর মধ্যে $1$ ছাড়া আর কোনো সাধারণ উৎপাদক নেই, কারণ $51 = 3 \times 17$ কিন্তু $20$-কে $3$ দিয়ে ভাগ যায় না।)*
> ৩. সুতরাং নির্ণেয় বৃহত্তম সংখ্যা = **12**।
> *(যাচাই: $12$ দিয়ে $148, 246, 623$-কে ভাগ করলে যথাক্রমে ভাগশেষ থাকে $4, 6$ ও $11$।)*

<span style="color: #1D4ED8;">**Q90. Assuming the intended question is: If a+b+c=10 and ab+bc+ca=31, find a²+b²+c².**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. a²+b²+c² = 38**</span>
* B. a²+b²+c² = 31
* C. a+b+c = 31
* D. abc = 10

> **ব্যাখ্যা:** তিন চলকের বর্গের সূত্র ব্যবহার করে **ধাপে ধাপে সমাধান:**
> * দেওয়া আছে: $a + b + c = 10$ এবং $ab + bc + ca = 31$।
> * সূত্র: $(a + b + c)^2 = a^2 + b^2 + c^2 + 2(ab + bc + ca)$
> * মান বসিয়ে পাই:
>   $(10)^2 = a^2 + b^2 + c^2 + 2(31)$
>   $\implies 100 = a^2 + b^2 + c^2 + 62$
>   $\implies a^2 + b^2 + c^2 = 100 - 62 = \mathbf{38}$।

### General Knowledge — Bangladesh Affairs (6)

<span style="color: #1D4ED8;">**Q91. Where is the Ethnic Cultural Academy at Birisiri situated?**</span>
* A. Rangamati
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Netrokona (Durgapur/Birisiri)**</span>
* C. Mymensingh
* D. Khulna

<span style="color: #1D4ED8;">**Q92. Which scientist led the work on sequencing the jute genome?**</span>
* A. Dr Abul Husain
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Professor Maqsudul Alam**</span>
* C. Dr Jamal Nazrul Islam
* D. Siddiqullah

<span style="color: #1D4ED8;">**Q93. Which of the following is a plainland Indigenous community in Bangladesh?**</span>
* A. Chakma
* B. Tripura
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Santal**</span>
* D. Marma

<span style="color: #1D4ED8;">**Q94. Which organization formulated the European Green Deal?**</span>
* A. United Nations
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. European Union / European Commission**</span>
* C. NATO
* D. World Bank

<span style="color: #1D4ED8;">**Q95. The Teesta River water-sharing dispute between India and Bangladesh primarily concerns what?**</span>
* A. Navigation rights for cargo ships
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Equitable allocation of dry-season water**</span>
* C. Flood-control embankment maintenance
* D. Hydropower generation projects

<span style="color: #1D4ED8;">**Q96. What principle did the Fifteenth Amendment (2011) to the Constitution of Bangladesh restore?**</span>
* A. Caretaker government system
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Secularism as a state principle**</span>
* C. Military rule in politics
* D. Parliamentary system

### General Knowledge — International Affairs & Current Affairs (4)

<span style="color: #1D4ED8;">**Q97. From which two countries does Bangladesh import most of its soybean oil?**</span>
* A. Malaysia and Indonesia
* B. India and China
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Argentina and Brazil**</span>
* D. Germany and Vietnam

<span style="color: #1D4ED8;">**Q98. Which is the deepest lake in the world?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Lake Baikal**</span>
* B. Lake Tanganyika
* C. Lake Malawi
* D. Lake Huron

<span style="color: #1D4ED8;">**Q99. Which global currency is gaining traction in cross-border trade settlements as part of de-dollarization efforts?**</span>
* A. Russian Ruble
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Chinese Yuan (Renminbi)**</span>
* C. Japanese Yen
* D. Swiss Franc

<span style="color: #1D4ED8;">**Q100. The Treaty of Westphalia (1648) is often considered foundational to modern international relations. Which principle is most associated with it?**</span>
* A. Collective security
* B. Balance of power
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Sovereignty of states**</span>
* D. Colonial expansion

---

## 1. Combined Bank (AP) - 31.10.2026 — 100 Questions

### Programming Languages & OOP (4)

<span style="color: #1D4ED8;">**Q1. What is the final value of x?**</span>

```c
x = 0;
for (i=1; i<=5; i++) {
  if (i % 2 == 0) continue;
  x = x + 1;
}
```
* A. 15
* B. 9
* C. 6
* D. 12

> <span style="color: #DC2626;">**নোট:**</span> Printed Key Error: সঠিক উত্তর **3** (অপশনে নেই)

> **ব্যাখ্যা:** এখানে একটি `for` লুপ `i = 1` থেকে `5` পর্যন্ত চলছে এবং প্রতিবার জোড় সংখ্যা (`i % 2 == 0`) হলে `continue` করে নিচের লাইনটি (`x = x + 1`) এড়িয়ে যাচ্ছে। কেবল বিজোড় সংখ্যাগুলোর জন্য `x`-এর মান `1` করে বাড়ছে।
> * **ধাপ ১:** শুরুতে `x = 0`।
> * **ধাপ ২ (`i = 1`):** `1 % 2 != 0` (শর্ত মিথ্যা) → `x = 0 + 1 = 1`।
> * **ধাপ ৩ (`i = 2`):** `2 % 2 == 0` (সত্য) → `continue` হবে, তাই `x` অপরিবর্তিত (`1`)।
> * **ধাপ ৪ (`i = 3`):** `3 % 2 != 0` (মিথ্যা) → `x = 1 + 1 = 2`।
> * **ধাপ ৫ (`i = 4`):** `4 % 2 == 0` (সত্য) → `continue` হবে, তাই `x` অপরিবর্তিত (`2`)।
> * **ধাপ ৬ (`i = 5`):** `5 % 2 != 0` (মিথ্যা) → `x = 2 + 1 = 3`।
> * **ফলাফল:** লুপ শেষে `x`-এর চূড়ান্ত মান **3**। *(দ্রষ্টব্য: মূল প্রশ্নে সম্ভবত `x = x + i` বোঝানো হয়েছিল, সেক্ষেত্রে উত্তর `1 + 3 + 5 = 9` হতো; কিন্তু প্রদত্ত কোড `x = x + 1` অনুযায়ী সঠিক উত্তর **3**, যা অপশনে নেই।)*

<span style="color: #1D4ED8;">**Q2. Given,**</span>

```c
int a[] = { 10, 20, 30, 40 }
int *p = a;
p++;
*p = *p + 5;
```

**What is a\[0\] + a\[1\] ?**
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 35**</span>
* B. 30
* C. 25
* D. 15

> **ব্যাখ্যা:** C প্রোগ্রামিংয়ে অ্যারের নাম (`a`) তার প্রথম উপাদান `a[0]`-এর মেমোরি ঠিকানা (address) নির্দেশ করে এবং pointer increment (`p++`) করলে পয়েন্টারটি পরবর্তী উপাদানে সরে যায়।
> * **ধাপ ১:** অ্যারে `a` তে আছে: `a[0] = 10`, `a[1] = 20`, `a[2] = 30`, `a[3] = 40`।
> * **ধাপ ২:** `int *p = a;` → পয়েন্টার `p` এখন `a[0]`-এর ঠিকানায় রয়েছে (`*p == 10`)।
> * **ধাপ ৩:** `p++;` → পয়েন্টার ১ ঘর এগিয়ে `a[1]`-এর ঠিকানায় চলে যায় (`*p == 20`)।
> * **ধাপ ৪:** `*p = *p + 5;` → `p` যে ঠিকানায় আছে (অর্থাৎ `a[1]`), তার মান `5` বাড়বে: `a[1] = 20 + 5 = 25`। (`a[0]` আগের মতোই `10` থাকবে।)
> * **ধাপ ৫:** `a[0] + a[1] = 10 + 25 = 35`।

<span style="color: #1D4ED8;">**Q3. Which of the following is a valid C variable name?**</span>
* A. 2 value
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. total_marks**</span>
* C. float
* D. total-marks

> **ব্যাখ্যা:** C ভাষায় ভেরিয়েবল বা identifier নামকরণের নিয়ম অনুযায়ী: নামে কেবল বর্ণ (`A-Z`, `a-z`), অঙ্ক (`0-9`) এবং আন্ডারস্কোর (`_`) থাকতে পারবে; প্রথম অক্ষর কখনোই অঙ্ক হতে পারবে না; কোনো স্পেস বা হাইফেন (`-`) থাকবে না এবং সংরক্ষিত **keyword** ব্যবহার করা যাবে না। তাই **total_marks** একটি বৈধ ভেরিয়েবল নাম।
> **অন্যান্য অপশনগুলো কেন ভুল:**
> * **2 value:** সংখ্যা (`2`) দিয়ে শুরু হয়েছে এবং মাঝে স্পেস আছে, তাই অবৈধ।
> * **float:** এটি C-র একটি সংরক্ষিত keyword (data type), তাই ভেরিয়েবল নাম হিসেবে ব্যবহার করা যায় না।
> * **total-marks:** হাইফেন (`-`) C-তে বিয়োগ চিহ্ন হিসেবে ধরা হয়, ভেরিয়েবল নামে অনুমোদিত নয়।

<span style="color: #1D4ED8;">**Q4. Which C function releases dynamically allocated memory?**</span>
* A. malloc()
* B. calloc()
* C. realloc()
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. free()**</span>

> **ব্যাখ্যা:** C প্রোগ্রামিংয়ে `malloc()`, `calloc()` বা `realloc()` দিয়ে heap-এ ডাইনামিকভাবে যে মেমোরি নেওয়া হয়, কাজ শেষে সেই মেমোরি অপারেটিং সিস্টেমকে ফিরিয়ে দিতে **`free()`** ফাংশন ব্যবহার করা হয়। এটি ব্যবহার না করলে **memory leak** হয়।
> **অন্যান্য ফাংশনের কাজ:**
> * **`malloc()`:** নির্দিষ্ট বাইট আকারের একটি একক ডাইনামিক মেমোরি ব্লক বরাদ্দ দেয় (ভেতরে garbage মান থাকে)।
> * **`calloc()`:** নির্দিষ্ট সংখ্যক উপাদানের জন্য মেমোরি বরাদ্দ দেয় এবং প্রতিটি বাইটকে `0` দিয়ে পূর্ণ করে।
> * **`realloc()`:** আগে বরাদ্দ করা ডাইনামিক মেমোরির আকার বাড়ানো বা কমানোর জন্য ব্যবহৃত হয়।

### Data Structures, Algorithms & Theory of Computation (18)

<span style="color: #1D4ED8;">**Q5. Consider a sorted array containing 1024 elements. Approximately how many comparisons are required in the worst case for binary search?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 10**</span>
* B. 32
* C. 512
* D. 1024

> **ব্যাখ্যা:** সাজানো (sorted) অ্যারেতে **Binary search** প্রতিবার তুলনা করে সার্চ স্পেস অর্ধেক করে ফেলে। তাই $n$টি উপাদানের অ্যারেতে worst-case-এ আনুমানিক $\log_2(n)$ বার তুলনার প্রয়োজন হয়।
> * **ধাপ ১:** এখানে মোট উপাদান $n = 1024$।
> * **ধাপ ২:** `1024`-কে ২-এর ঘাত হিসেবে লিখলে পাই $1024 = 2^{10}$।
> * **ধাপ ৩:** $\log_2(1024) = 10$। অর্থাৎ প্রতি ধাপে $1024 \to 512 \to 256 \to 128 \to 64 \to 32 \to 16 \to 8 \to 4 \to 2 \to 1$ এভাবে প্রায় **10**টি তুলনাতেই উত্তর পাওয়া যায়।

<span style="color: #1D4ED8;">**Q6. Which algorithm finds the shortest paths from a single source in a graph with non-negative edge weights?**</span>
* A. Prim's algorithm
* B. Kruskal's algorithm
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Dijkstra's algorithm**</span>
* D. Binary search

> **ব্যাখ্যা:** কোনো গ্রাফের সব edge-এর ওজন অ-ঋণাত্মক (non-negative, $\ge 0$) হলে একটি নির্দিষ্ট উৎস (single source) থেকে বাকি সব নোডে যাওয়ার সবচেয়ে সংক্ষিপ্ত পথ (**shortest paths**) বের করার আদর্শ অ্যালগরিদম হলো **Dijkstra's algorithm**।
> * **উদাহরণ:** Google Maps-এ আপনার বর্তমান অবস্থান (source) থেকে শহরের অন্যান্য জায়গায় যাওয়ার সর্বনিম্ন দূরত্ব বা সময় বের করতে Dijkstra-র মতো অ্যালগরিদম কাজ করে।
> **অন্যান্য অপশনের কাজ:**
> * **Prim's algorithm:** পুরো গ্রাফকে সর্বনিম্ন খরচে যুক্ত করার জন্য Minimum Spanning Tree (MST (Minimum Spanning Tree)) তৈরি করে।
> * **Kruskal's algorithm:** এটিও এজগুলোকে ছোট থেকে বড় সাজিয়ে MST (Minimum Spanning Tree) তৈরি করে।
> * **Binary search:** সাজানো অ্যারেতে কোনো মান খোঁজার অ্যালগরিদম, গ্রাফের পথ খোঁজার নয়।

<span style="color: #1D4ED8;">**Q7. Which algorithmic technique is commonly used to solve the 0/1 Knapsack problem optimally when the capacity is a manageable integer?**</span>
* A. Greedy selection by value-to-weight ratio
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Dynamic programming**</span>
* C. Depth-first search without pruning
* D. Binary search

> **ব্যাখ্যা:** **0/1 Knapsack** সমস্যায় প্রতিটি বস্তু হয় সম্পূর্ণ নিতে হবে (`1`) অথবা নেওয়া যাবে না (`0`)—ভেঙে নেওয়া যায় না। যখন বস্তুর ধারণক্ষমতা (capacity $W$) একটি নিয়ন্ত্রণযোগ্য পূর্ণসংখ্যা হয়, তখন সাব-প্রবলেমের ফলাফল টেবিলে সংরক্ষণ করে **Dynamic Programming** দিয়ে **$O(nW)$** সময়ে নিশ্চিতভাবে সর্বশ্রেষ্ঠ (optimal) সমাধান পাওয়া যায়।
> **অন্যান্য অপশনের কাজ:**
> * **Greedy selection by value-to-weight ratio:** এটি কেবল **Fractional Knapsack** (যেখানে বস্তু ভেঙে নেওয়া যায়)-এ সঠিক উত্তর দেয়, 0/1 Knapsack-এ ভুল উত্তর দিতে পারে।
> * **Depth-first search without pruning:** সব সম্ভাবনা যাচাই করতে $O(2^n)$ সময় নেয়, যা বড় ইনপুটে অত্যন্ত ধীর।
> * **Binary search:** সাজানো ডেটায় মান খুঁজতে ব্যবহৃত হয়, Knapsack-এর সমাধান দেয় না।

<span style="color: #1D4ED8;">**Q8. Which of the following is private to each thread within a process?**</span>
* A. Heap
* B. Global variables
* C. Code segment
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Stack**</span>

> **ব্যাখ্যা:** একই প্রসেসের ভেতরের সব **Thread** প্রসেসের Code segment, Global variables ও Heap memory শেয়ার করে; কিন্তু প্রতিটি থ্রেডের ফাংশন কল, লোকাল ভেরিয়েবল ও রিটার্ন অ্যাড্রেস রাখার জন্য নিজস্ব আলাদা **Stack** (এবং নিজস্ব Register ও Program Counter) থাকে।
> * **উদাহরণ:** একটি ব্যাংকিং ওয়েব সার্ভারে একাধিক থ্রেড একই কনফিগারেশন বা Heap ব্যবহার করলেও, প্রতিজন গ্রাহকের অনুরোধ প্রসেস করার লোকাল হিসাব-নিকাশ প্রতিটি থ্রেডের নিজস্ব Stack-এ আলাদা থাকে।
> **অন্যান্য অপশনের কাজ:**
> * **Heap:** ডাইনামিকভাবে বরাদ্দকৃত মেমোরি (`malloc`/`new`), যা প্রসেসের সব থ্রেড শেয়ার করে।
> * **Global variables:** পুরো প্রোগ্রাম জুড়ে থাকা ভেরিয়েবল, যা সব থ্রেডের জন্য অভিন্ন।
> * **Code segment:** প্রোগ্রামের এক্সিকিউটেবল নির্দেশনা, যা সব থ্রেড মিলে পড়ে ও চালায়।

<span style="color: #1D4ED8;">**Q9. Which data structure is most suitable for implementing a priority queue efficiently?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Heap**</span>
* B. Stack
* C. Ordinary array only
* D. Linked list only

> **ব্যাখ্যা:** **Priority Queue**-তে সবসময় সর্বোচ্চ বা সর্বনিম্ন অগ্রাধিকারের উপাদানটি দ্রুত বের করতে এবং নতুন উপাদান ঢোকাতে হয়। **Heap** (বিশেষত Binary Heap) ব্যবহার করলে insertion ও deletion উভয়ই **$O(\log n)$** সময়ে এবং সর্বোচ্চ/সর্বনিম্ন মান দেখা **$O(1)$** সময়ে করা যায়, যা সবচেয়ে দক্ষ।
> * **উদাহরণ:** হাসপাতালের ইমার্জেন্সি ওয়ার্ড বা CPU টাস্ক শিডিউলার-এ সবচেয়ে জরুরি কাজটি সবার আগে নেওয়ার জন্য Heap-ভিত্তিক Priority Queue ব্যবহৃত হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Stack:** কেবল LIFO (Last-In, First-Out) নিয়মে চলে, অগ্রাধিকার অনুযায়ী উপাদান বের করতে পারে না।
> * **Ordinary array only / Linked list only:** আনসর্টেড হলে বের করতে $O(n)$ লাগে, আর সর্টেড রাখলে ঢোকাতে $O(n)$ সময় লাগে।

<span style="color: #1D4ED8;">**Q10. In database transaction scheduling, a schedule is conflict-serializable if and only if its precedence graph is:**</span>
* A. Complete
* B. Connected
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Acyclic**</span>
* D. Strongly connected

> **ব্যাখ্যা:** ডেটাবেস কনকারেন্সি কন্ট্রোলে কোনো ট্রানজ্যাকশন শিডিউল **Conflict-serializable** হবে যদি এবং কেবল যদি তার Precedence Graph (বা Serialization Graph)-এ কোনো চক্র বা লুপ না থাকে—অর্থাৎ গ্রাফটি **Acyclic** (Directed Acyclic Graph) হয়। চক্র না থাকলে টপোলজিক্যাল সর্টিংয়ের মাধ্যমে একটি সমতুল্য ক্রমিক (serial) অর্ডার পাওয়া যায়।
> **অন্যান্য অপশনের কাজ:**
> * **Complete / Connected / Strongly connected:** গ্রাফের সব নোড যুক্ত বা চক্রাকার হলে (বিশেষত strongly connected directed graph-এ অবশ্যই চক্র থাকে) তা conflict-serializable হতে পারে না।

<span style="color: #1D4ED8;">**Q11. Which data structure is most suitable for representing a hierarchical file system?**</span>
* A. Stack
* B. Queue
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Tree**</span>
* D. Hash table

> **ব্যাখ্যা:** কম্পিউটারের ফাইল সিস্টেমে একটি মূল ফোল্ডার (Root) থেকে তার ভেতরে সাব-ফোল্ডার ও ফাইল—এভাবে প্যারেন্ট-চাইল্ড সম্পর্কযুক্ত অনুক্রমিক (hierarchical) কাঠামো থাকে। এই সম্পর্ক সবচেয়ে ভালোভাবে প্রকাশ করা যায় **Tree** ডেটা স্ট্রাকচার দিয়ে।
> * **উদাহরণ:** Windows-এর `C:\` ড্রাইভ হলো Root, এর ভেতর `Users`, `Documents` ইত্যাদি ব্রাঞ্চ বা নোড, এবং ভেতরের ফাইলগুলো হলো পাতা (Leaf nodes)।
> **অন্যান্য অপশনের কাজ:**
> * **Stack:** LIFO (Last-In, First-Out) নিয়মে রৈখিক (linear) ডেটা রাখে (যেমন Undo বা function call)।
> * **Queue:** FIFO (First-In, First-Out) নিয়মে রৈখিক ডেটা রাখে (যেমন প্রিন্টার কিউ)।
> * **Hash table:** Key-Value জোড়ায় দ্রুত $O(1)$ সময়ে ডেটা খুঁজতে ব্যবহৃত হয়, অনুক্রমিক সম্পর্ক দেখায় না।

<span style="color: #1D4ED8;">**Q12. How many values does f(3) print?**</span>

```c
void f(int n) {
  if (n>0)
  {
    f(n-1);
    print n;
    f(n-1);
  }
}
```
* A. 3
* B. 6
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 7**</span>
* D. 8

> **ব্যাখ্যা:** ফাংশন `f(n)`-এ `n > 0` হলে এটি দুইবার `f(n-1)`-কে কল করে এবং মাঝখানে নিজের মান `n` প্রিন্ট করে। এটি অনেকটা বাইনারি ট্রি-র In-order traversal-এর মতো কাজ করে।
> * **ধাপ ১:** `f(0)` কল হলে `0 > 0` মিথ্যা, তাই কোনো মান প্রিন্ট হয় না (`0`টি)।
> * **ধাপ ২:** `f(1)` → `f(0)`, প্রিন্ট `1`, `f(0)` → মোট প্রিন্ট করে `0 + 1 + 0 = 1`টি মান (`1`)।
> * **ধাপ ৩:** `f(2)` → `f(1)`, প্রিন্ট `2`, `f(1)` → মোট প্রিন্ট করে `1 + 1 + 1 = 3`টি মান (`1, 2, 1`)।
> * **ধাপ ৪:** `f(3)` → `f(2)`, প্রিন্ট `3`, `f(2)` → মোট প্রিন্ট করে `3 + 1 + 3 = 7`টি মান (`1, 2, 1, 3, 1, 2, 1`)।
> * **শর্টকাট সূত্র:** মোট প্রিন্ট সংখ্যা = `2ⁿ - 1 = 2³ - 1 = 8 - 1 = 7`টি।

<span style="color: #1D4ED8;">**Q13. Keys 8, 3, 10, 1, 6, 14 are inserted in this order into an initially empty BST. The preorder traversal is:**</span>
* A. 1, 3, 6, 8, 10, 14
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 8, 3, 1, 6, 10, 14**</span>
* C. 1, 6, 3, 14, 10, 8
* D. 8, 3, 10, 1, 6, 14

> **ব্যাখ্যা:** **Binary Search Tree (BST)**-তে ছোট মান বামে এবং বড় মান ডানে বসিয়ে গাছ তৈরি করতে হয়, আর **Preorder traversal**-এর নিয়ম হলো: **Root → Left → Right**।
> * **ধাপ ১ (BST গঠন):**
>   * `8` হলো Root।
>   * `3 < 8` → `8`-এর বামে `3`।
>   * `10 > 8` → `8`-এর ডানে `10`।
>   * `1 < 8` এবং `1 < 3` → `3`-এর বামে `1`।
>   * `6 < 8` কিন্তু `6 > 3` → `3`-এর ডানে `6`।
>   * `14 > 8` এবং `14 > 10` → `10`-এর ডানে `14`।
> * **ধাপ ২ (Preorder Traversal = Root → Left → Right):** প্রথমে Root (`8`), তারপর বাম সাবট্রি (`3 → 1 → 6`), তারপর ডান সাবট্রি (`10 → 14`)।
> * **ফলাফল:** `8, 3, 1, 6, 10, 14`।

<span style="color: #1D4ED8;">**Q14. For coin denominations (1, 3, 4) and a target of 6, which statement is correct?**</span>
* A. The greedy method and the optimal solution both use 2 coins
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. The greedy method uses 3 coins, but the optimal solution uses 2 coins**</span>
* C. The greedy method uses 2 coins, but the optimal solution uses 3 coins
* D. The greedy method and the optimal solution both use 3 coins 24

> **ব্যাখ্যা:** কয়েন বা নোটের সংখ্যা সর্বনিম্ন করতে **Greedy method** সবসময় সঠিক উত্তর দেয় না, কিছু কয়েন সেটে **Dynamic Programming (Optimal)** ভালো ফল দেয়।
> * **ধাপ ১ (Greedy Method):** প্রতিটি ধাপে লক্ষ্যমাত্রার (target = 6) চেয়ে ছোট বা সমান সবচেয়ে বড় কয়েন নেয়:
>   * প্রথমে নেবে `4` (বাকি `6 - 4 = 2`)।
>   * `3` নেওয়া যাবে না (`3 > 2`), তাই নেবে `1`, তারপর আবার `1`।
>   * মোট কয়েন = `4 + 1 + 1` → **3টি কয়েন**।
> * **ধাপ ২ (Optimal Solution):** সব সম্ভাব্য সমন্বয় বিচার করে দেখা যায় `3 + 3 = 6` বানাতে মাত্র **2টি কয়েন** লাগে।
> * **সিদ্ধান্ত:** Greedy পদ্ধতি ৩টি কয়েন ব্যবহার করে, কিন্তু Optimal সমাধান ২টি কয়েন ব্যবহার করে।

<span style="color: #1D4ED8;">**Q15. A tree has exactly three vertices of degree 3, and every other vertex is a leaf (degree 1). The total number of vertices is:**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 8**</span>
* B. 6
* C. 7
* D. 9

> **ব্যাখ্যা:** যেকোনো **Tree**-তে `n`টি vertex (শীর্ষবিন্দু) থাকলে `n - 1`টি edge থাকে। আর গ্রাফ থিওরির **Handshaking Lemma** অনুযায়ী, সব vertex-এর degree-র যোগফল মোট edge-এর দ্বিগুণ (`∑ degree = 2 × edges`)।
> * **ধাপ ১:** ধরি, মোট vertex সংখ্যা = `n`।
> * **ধাপ ২:** প্রশ্নে দেওয়া আছে `3`টি vertex-এর degree হলো `3`, এবং বাকি `(n - 3)`টি leaf-এর degree হলো `1`।
> * **ধাপ ৩:** সমীকরণ অনুযায়ী: `3×3 + (n - 3)×1 = 2(n - 1)`
> * **ধাপ ৪:** `9 + n - 3 = 2n - 2` ⇒ `n + 6 = 2n - 2` ⇒ `n = 8`।
> * **ফলাফল:** মোট vertex সংখ্যা **8**টি (৩টি degree-3 ও ৫টি leaf)।

<span style="color: #1D4ED8;">**Q16. What data structure would you mostly likely see in non recursive implementation of a recursive algorithm?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Stack**</span>
* B. Linked List
* C. Tree
* D. Queue

> **ব্যাখ্যা:** যেকোনো Recursive ফাংশন যখন নিজেকে কল করে, কম্পিউটার অভ্যন্তরীণভাবে কলগুলোর অবস্থা ও রিটার্ন ঠিকানা জমা রাখতে **Call Stack** ব্যবহার করে। তাই কোনো রিকার্সিভ অ্যালগরিদমকে রিকার্সন ছাড়া (iterative / non-recursive ভাবে) লিখতে গেলে সেই Call Stack-এর কাজটি করার জন্য স্পষ্টভাবে **Stack** ডেটা স্ট্রাকচার ব্যবহার করতে হয়।
> * **উদাহরণ:** রিকার্সিভ DFS বা Quicksort-কে লুপ দিয়ে লিখতে হলে নিজস্ব একটি Stack-এ সাব-প্রবলেমগুলো push ও pop করতে হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Linked List:** ক্রমানুসারে ডেটা সংরক্ষণ করে, কিন্তু রিকার্সনের কল-ফ্রেম ট্র্যাক করার স্বাভাবিক LIFO (Last-In, First-Out) কাঠামো দেয় না।
> * **Tree:** অনুক্রমিক ডেটা কাঠামো; এটি প্রক্রিয়াজাত করতেই বরং Stack বা Queue লাগে।
> * **Queue:** FIFO (First-In, First-Out) নীতি মেনে চলে, যা রিকার্সনের LIFO (Last-In, First-Out) কল-অর্ডারের সাথে মেলে না।

<span style="color: #1D4ED8;">**Q17. Which data structure follows the LIFO principle?**</span>
* A. Queue
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Stack**</span>
* C. Linked list
* D. Tree

> <span style="color: #DC2626;">**নোট:**</span> Printed Key Error: মূল উত্তরপত্রে (a) ছাপা হলেও সঠিক উত্তর **B (Stack)**

> **ব্যাখ্যা:** **Stack** ডেটা স্ট্রাকচার **LIFO (Last-In, First-Out)** নীতি অনুসরণ করে—অর্থাৎ সবার শেষে যে উপাদানটি রাখা (`push`) হয়, সবার আগে সেটিই বের (`pop`) হয়। *(দ্রষ্টব্য: মূল উত্তরপত্রে ভুলবশত অপশন A ছাপা হলেও সঠিক উত্তর **B. Stack**।)*
> * **উদাহরণ:** বিয়ের দাওয়াতে একটার ওপর একটা প্লেট সাজানো থাকলে যে প্লেটটি সবার শেষে ওপরে রাখা হয়, খাওয়ার সময় সেটিই সবার আগে নেওয়া হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Queue:** **FIFO (First-In, First-Out)** নীতি মেনে চলে (যেমন ব্যাংকের কাউন্টারের লাইন)।
> * **Linked list:** প্রতিটি নোড পরের নোডের ঠিকানা ধরে রাখে; এটি থেকে যেকোনো প্রান্তে বা মাঝে ডেটা যোগ/বাদ দেওয়া যায়।
> * **Tree:** মূলত অনুক্রমিক (hierarchical) প্যারেন্ট-চাইল্ড ডেটা স্ট্রাকচার।

<span style="color: #1D4ED8;">**Q18. Which sorting algorithm has an average time complexity of O(nlog n)?**</span>
* A. Bubble sort
* B. Selection sort
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Merge sort**</span>
* D. Linear search

> **ব্যাখ্যা:** **Merge sort** Divide-and-Conquer পদ্ধতি ব্যবহার করে অ্যারে-কে প্রতি ধাপে অর্ধেক করে ভাগ করে এবং সাজিয়ে জোড়া লাগায়। এর Best, Average এবং Worst-case—সব ক্ষেত্রেই time complexity হলো **$O(n \log n)$**।
> * **উদাহরণ:** ১০ লক্ষ ব্যাংক ট্রানজ্যাকশন তারিখ অনুযায়ী সাজাতে $O(n^2)$ অ্যালগরিদমের চেয়ে $O(n \log n)$ Merge sort হাজার গুণ দ্রুত কাজ করে।
> **অন্যান্য অপশনের কাজ:**
> * **Bubble sort:** গড় ও worst-case সময় জটিলতা **$O(n^2)$**।
> * **Selection sort:** সব ক্ষেত্রেই সময় জটিলতা **$O(n^2)$**।
> * **Linear search:** এটি কোনো sorting অ্যালগরিদমই নয়, বরং searching অ্যালগরিদম যার গড় সময় জটিলতা **$O(n)$**।

<span style="color: #1D4ED8;">**Q19. Which algorithm is most suitable for finding the shortest path between two vertices in an unweighted graph?**</span>
* A. Prim's algorithm
* B. Depth-First Search (DFS)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Breadth-First Search (BFS)**</span>
* D. Kruskal's algorithm

> **ব্যাখ্যা:** কোনো **unweighted graph** (যেখানে সব এজ বা রাস্তার ওজন সমান বা নেই)-এ দুটি নোডের মধ্যে ন্যূনতম দূরত্ব বা **shortest path** (সবচেয়ে কম ধাপে পৌঁছানো) বের করার জন্য **Breadth-First Search (BFS)** সবচেয়ে উপযুক্ত। কারণ BFS স্তরে স্তরে (level-by-level) এগোয়, তাই প্রথমবার গন্তব্যে পৌঁছানোর পথটিই সবচেয়ে ছোট হয়।
> * **উদাহরণ:** সামাজিক যোগাযোগ মাধ্যমে "Mutual Friend"-এর সংখ্যা হিসেবে কারও সাথে সবচেয়ে কম কয় ধাপে যুক্ত হওয়া যায় তা বের করতে BFS ব্যবহৃত হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Prim's algorithm:** Weighted graph-এ Minimum Spanning Tree (MST (Minimum Spanning Tree)) বের করে, দুটি নির্দিষ্ট নোডের shortest path নয়।
> * **Depth-First Search (DFS (Depth-First Search)):** গভীরতা বরাবর খোঁজে, তাই প্রথমে পাওয়া পথটি shortest হওয়ার নিশ্চয়তা নেই।
> * **Kruskal's algorithm:** এটিও Minimum Spanning Tree (MST (Minimum Spanning Tree)) বের করার অ্যালগরিদম।

<span style="color: #1D4ED8;">**Q20. Which data structure is commonly used in Breadth-First Search (BFS)?**</span>
* A. Stack
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Queue**</span>
* C. Heap
* D. Hash table

> **ব্যাখ্যা:** **Breadth-First Search (BFS)** গ্রাফ বা ট্রি-কে স্তরে স্তরে (level-by-level) ভিজিট করে—অর্থাৎ যে নোড আগে আবিষ্কৃত হয়, তার প্রতিবেশীদের আগে প্রসেস করতে হয় (FIFO)। এই কাজটি করার জন্য **Queue** ডেটা স্ট্রাকচার ব্যবহৃত হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Stack:** **DFS (Depth-First Search)**-এ ব্যবহৃত হয় (LIFO (Last-In, First-Out))।
> * **Heap:** Priority Queue বা Dijkstra's algorithm-এর মতো ওজনভিত্তিক (weighted) গ্রাফ সার্চে ব্যবহৃত হয়।
> * **Hash table:** কোন নোডগুলো আগে ভিজিট হয়েছে (`visited` সেট) তা দ্রুত চেক করতে সহায়ক হতে পারে, তবে BFS (Breadth-First Search) ট্রাভার্সাল অর্ডার নিয়ন্ত্রণ করে না।

<span style="color: #1D4ED8;">**Q21. What is the maximum number of edges in a simple undirected graph with n vertices?**</span>
* A. (n²)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. (n (n - 1) / 2)**</span>
* C. (n (n + 1) / 2)
* D. (2n)

> **ব্যাখ্যা:** একটি **Simple Undirected Graph**-এ কোনো self-loop (নিজের সাথে নিজের সংযোগ) কিংবা দুটি নোডের মধ্যে একাধিক সমান্তরাল edge থাকতে পারে না।
> * **ধাপ ১:** ধরা যাক মোট vertex (নোড) সংখ্যা $n$। প্রতিটি vertex সর্বোচ্চ বাকি $(n - 1)$টি vertex-এর সাথে যুক্ত হতে পারে।
> * **ধাপ ২:** তাহলে মোট সম্ভাব্য প্রান্ত গণনা হয় $n(n - 1)$।
> * **ধাপ ৩:** কিন্তু undirected গ্রাফে $A$ থেকে $B$-এর সংযোগ আর $B$ থেকে $A$-এর সংযোগ একই edge। তাই প্রতিটি edge দুইবার গোনা হয়ে গেছে।
> * **ধাপ ৪:** প্রকৃত সর্বোচ্চ edge সংখ্যা = **$\frac{n(n - 1)}{2}$** (অর্থাৎ $\binom{n}{2}$)। উদাহরণস্বরূপ, $n = 4$ হলে সর্বোচ্চ edge = $\frac{4 \times 3}{2} = 6$টি।

<span style="color: #1D4ED8;">**Q22. Which algorithm is commonly used to find strongly connected components in a directed graph?**</span>
* A. Prim's algorithm
* B. Kruskal's algorithm
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Tarjan's algorithm**</span>
* D. A\* search

> **ব্যাখ্যা:** কোনো Directed Graph-এ **Strongly Connected Components (SCC)**—অর্থাৎ এমন নোডের গ্রুপ যেখানে গ্রুপের যেকোনো নোড থেকে অন্য যেকোনো নোডে যাওয়া ও ফিরে আসা যায়—খুঁজে বের করতে **Tarjan's algorithm** (অথবা Kosaraju's algorithm) ব্যবহৃত হয়। এটি একবার DFS চালিয়েই $O(V + E)$ সময়ে কাজটি করে।
> **অন্যান্য অপশনের কাজ:**
> * **Prim's algorithm:** Undirected weighted graph-এর Minimum Spanning Tree বের করে।
> * **Kruskal's algorithm:** এটিও Minimum Spanning Tree বের করার অ্যালগরিদম।
> * **A* search:** Heuristic ব্যবহার করে দুটি নোডের মধ্যে দ্রুততম/সংক্ষিপ্ততম পথ খোঁজার অ্যালগরিদম।

### Web Technologies & APIs (3)

<span style="color: #1D4ED8;">**Q23. A REST API successfully creates a new resource in response to a POST request. The most appropriate status code is:**</span>
* A. 200
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 201**</span>
* C. 301
* D. 401

> **ব্যাখ্যা:** REST API-তে `POST` রিকোয়েস্টের মাধ্যমে সার্ভারে কোনো **নতুন রিসোর্স সফলভাবে তৈরি (created)** হলে সবচেয়ে উপযুক্ত HTTP status code হলো **201 (Created)**।
> * **উদাহরণ:** অনলাইন ব্যাংকিংয়ে নতুন গ্রাহক অ্যাকাউন্ট খোলার `POST /accounts` রিকোয়েস্ট সফল হলে সার্ভার `201 Created` স্ট্যাটাস কোড পাঠায়।
> **অন্যান্য অপশনের কাজ:**
> * **200 (OK):** সাধারণত `GET` বা সফল সাধারণ অনুরোধের উত্তরে ব্যবহৃত হয়।
> * **301 (Moved Permanently):** কাঙ্ক্ষিত URL (Uniform Resource Locator)-টি স্থায়ীভাবে নতুন ঠিকানায় সরিয়ে নেওয়া হয়েছে তা জানায়।
> * **401 (Unauthorized):** ব্যবহারকারী লগইন বা বৈধ authentication তথ্য ছাড়াই সুরক্ষিত রিসোর্স চাইছে তা জানায়।

<span style="color: #1D4ED8;">**Q24. Which of the following is responsible for managing processes, memory, and hardware resources?**</span>
* A. Web browser
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Operating system**</span>
* C. Text editor
* D. Compiler only

> **ব্যাখ্যা:** কম্পিউটারের **Operating System (OS)** হলো মূল সিস্টেম সফটওয়্যার, যা CPU-র প্রসেস পরিচালনা (process management), RAM-এর মেমোরি বরাদ্দ (memory management) এবং প্রিন্টার, ডিস্ক ও নেটওয়ার্ক কার্ডের মতো হার্ডওয়্যার রিসোর্স নিয়ন্ত্রণ ও সমন্বয় করে।
> * **উদাহরণ:** Windows, Linux বা macOS একই সাথে ব্রাউজার, গান প্লেয়ার ও কোড এডিটর চালানোর সময় কাকে কতটুকু RAM ও CPU দেবে তা সামলায়।
> **অন্যান্য অপশনের কাজ:**
> * **Web browser:** ইন্টারনেট ও ওয়েবসাইট দেখার একটি application software।
> * **Text editor:** সাধারণ টেক্সট বা কোড লেখার application software।
> * **Compiler only:** প্রোগ্রামিং ভাষার সোর্স কোডকে মেশিন কোডে অনুবাদ করার সফটওয়্যার; এটি হার্ডওয়্যার ম্যানেজ করে না।

<span style="color: #1D4ED8;">**Q25. Which HTML tag is used to create a hyperlink?**</span>
* A. <link>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. <a>**</span>
* C. <href>
* D. <url>

> **ব্যাখ্যা:** HTML-এ কোনো ওয়েবপেজ, ফাইল বা অন্য কোনো সেকশনে যাওয়ার জন্য হাইপারলিংক তৈরি করতে **`<a>` (Anchor)** ট্যাগ ব্যবহার করা হয় এবং লিংকের ঠিকানা দেওয়ার জন্য এর ভেতরে `href` attribute লেখা হয়।
> * **উদাহরণ:** `<a href="https://bb.org.bd">Bangladesh Bank</a>` লিখলে ওয়েবপেজে ক্লিকযোগ্য লিংক তৈরি হয়।
> **অন্যান্য অপশনের কাজ:**
> * **`<link>`:** এটি `<head>` অংশে ব্যবহৃত হয় বাইরের CSS (Cascading Style Sheets) ফাইল বা favicon-এর সাথে ডকুমেন্ট যুক্ত করতে (ক্লিকযোগ্য হাইপারলিংক বানাতে নয়)।
> * **`<href>`:** এটি কোনো HTML (HyperText Markup Language) ট্যাগ নয়; বরং `<a>` ট্যাগের ভেতরে ব্যবহৃত একটি attribute।
> * **`<url>`:** HTML (HyperText Markup Language)-এ এই নামে কোনো স্ট্যান্ডার্ড ট্যাগ নেই।

### Computer Networks & Data Communication (7)

<span style="color: #1D4ED8;">**Q26. Which OSI layer is responsible for routing packets between networks?**</span>
* A. Physical layer
* B. Data Link layer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Network layer**</span>
* D. Presentation layer

> **ব্যাখ্যা:** OSI মডেলের **Network layer (Layer 3)** বিভিন্ন নেটওয়ার্কের মধ্যে ডেটা প্যাকেট কোন পথ দিয়ে যাবে তা নির্ধারণ (**Routing**) করে এবং Logical addressing (**IP Address**) পরিচালনা করে।
> * **উদাহরণ:** ঢাকার একটি ব্যাংকের শাখা থেকে চট্টগ্রামের অন্য শাখায় ডেটা পাঠাতে গেলে কোন ইন্টারনেট রাউটার ও কোন রুট দিয়ে প্যাকেট পৌঁছাবে তা Network layer ঠিক করে।
> **অন্যান্য অপশনের কাজ:**
> * **Physical layer (Layer 1):** কেবল বা ওয়্যারলেস মাধ্যমে `0` ও `1` বিটগুলোকে ইলেকট্রিক্যাল/অপটিক্যাল সিগন্যাল হিসেবে পাঠায়।
> * **Data Link layer (Layer 2):** একই লোকাল নেটওয়ার্কে (LAN (Local Area Network)) MAC (Media Access Control) address ব্যবহার করে frame ডেলিভারি ও error detection করে।
> * **Presentation layer (Layer 6):** ডেটার ফরম্যাট রূপান্তর, encryption/decryption এবং compression করে।

<span style="color: #1D4ED8;">**Q27. Which protocol is commonly used to send email between mail servers?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. SMTP**</span>
* B. FTP
* C. SNMP
* D. DHCP

> **ব্যাখ্যা:** একটি মেইল সার্ভার থেকে আরেকটি মেইল সার্ভারে (এবং ক্লায়েন্ট থেকে সার্ভারে) ইমেইল পাঠানোর স্ট্যান্ডার্ড প্রোটোকল হলো **SMTP (Simple Mail Transfer Protocol)**।
> * **উদাহরণ:** ব্যাংক অ্যাকাউন্টে টাকা জমা বা তোলার সাথে সাথে ব্যাংকের মেইল সার্ভার থেকে গ্রাহকের Gmail সার্ভারে অটো-ইমেইল পাঠাতে SMTP কাজ করে।
> **অন্যান্য অপশনের কাজ:**
> * **FTP (File Transfer Protocol):** ক্লায়েন্ট ও সার্ভারের মধ্যে ফাইল আপলোড ও ডাউনলোড করার প্রোটোকল।
> * **SNMP (Simple Network Management Protocol):** রাউটার, সুইচ ও সার্ভারের মতো নেটওয়ার্ক ডিভাইস মনিটর ও ম্যানেজ করার প্রোটোকল।
> * **DHCP (Dynamic Host Configuration Protocol):** নেটওয়ার্কে যুক্ত ডিভাইসগুলোতে স্বয়ংক্রিয়ভাবে IP (Internet Protocol) address বরাদ্দ দেয়।

<span style="color: #1D4ED8;">**Q28. What is the default port number for HTTPS?**</span>
* A. 21
* B. 25
* C. 80
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 443**</span>

> **ব্যাখ্যা:** **HTTPS (Hypertext Transfer Protocol Secure)**-এর ডিফল্ট পোর্ট নম্বর হলো **443**। এটি সাধারণ HTTP-র সাথে TLS/SSL এনক্রিপশন যুক্ত করে ব্রাউজার ও সার্ভারের মধ্যকার তথ্যকে নিরাপদ রাখে।
> * **উদাহরণ:** অনলাইন ব্যাংকিং পোর্টালে পাসওয়ার্ড বা ওটিপি দেওয়ার সময় ব্রাউজার পোর্ট `443` ব্যবহার করে এনক্রিপ্টেড সংযোগ তৈরি করে।
> **অন্যান্য অপশনের কাজ:**
> * **Port 21:** **FTP** (File Transfer Protocol)-এর কন্ট্রোল পোর্ট।
> * **Port 25:** **SMTP** (Simple Mail Transfer Protocol)-এর ডিফল্ট পোর্ট।
> * **Port 80:** **HTTP** (অ-এনক্রিপ্টেড ওয়েব ট্র্যাফিক)-এর ডিফল্ট পোর্ট।

<span style="color: #1D4ED8;">**Q29. Which device primarily forwards packets between different IP networks?**</span>
* A. Hub
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Router**</span>
* C. SNMP
* D. DHCP

> **ব্যাখ্যা:** **Router** হলো একটি Layer 3 (Network layer) নেটওয়ার্কিং ডিভাইস, যা Routing table ও IP address ব্যবহার করে এক নেটওয়ার্ক (যেমন অফিসের LAN) থেকে ভিন্ন আরেকটি IP নেটওয়ার্কে (যেমন ইন্টারনেট বা অন্য শাখা) ডেটা প্যাকেট ফরওয়ার্ড করে।
> * **উদাহরণ:** ব্যাংকের প্রতিটি শাখার নিজস্ব নেটওয়ার্ককে হেড অফিসের নেটওয়ার্কের সাথে যুক্ত করে নিরাপদে প্যাকেট আদান-প্রদান করে Router।
> **অন্যান্য অপশনের কাজ:**
> * **Hub:** এটি Layer 1 ডিভাইস, যা IP (Internet Protocol) বা MAC (Media Access Control) বোঝে না এবং প্রাপ্ত সিগন্যাল কেবল একই নেটওয়ার্কের সব পোর্টে broadcast করে।
> * **SNMP (Simple Network Management Protocol):** এটি কোনো হার্ডওয়্যার ডিভাইস নয়, বরং নেটওয়ার্ক ডিভাইস পর্যবেক্ষণের একটি প্রোটোকল।
> * **DHCP (Dynamic Host Configuration Protocol):** এটিও একটি প্রোটোকল, যা ডিভাইসগুলোকে স্বয়ংক্রিয়ভাবে IP (Internet Protocol) ঠিকানা দেয়।

<span style="color: #1D4ED8;">**Q30. Which protocol resolves domain names to IP addresses?**</span>
* A. DHCP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. DNS**</span>
* C. ARP
* D. NAT

> **ব্যাখ্যা:** **DNS (Domain Name System)** মানুষের মনে রাখার উপযোগী ডোমেইন নামকে (যেমন `sonalibank.com.bd`) কম্পিউটার ও রাউটারের বোঝার উপযোগী **IP address**-এ রূপান্তর করে। এটিকে ইন্টারনেটের ফোনবুক বলা হয়।
> * **উদাহরণ:** আপনি ব্রাউজারে `google.com` লিখলে আপনার ডিভাইস প্রথমে DNS সার্ভারের কাছ থেকে তার IP ঠিকানা জেনে নিয়ে ওয়েবসাইটটি লোড করে।
> **অন্যান্য অপশনের কাজ:**
> * **DHCP (Dynamic Host Configuration Protocol):** নেটওয়ার্কের ডিভাইসগুলোকে স্বয়ংক্রিয়ভাবে IP (Internet Protocol) address, subnet mask ও gateway প্রদান করে।
> * **ARP (Address Resolution Protocol):** পরিচিত IP (Internet Protocol) address-এর বিপরীতে লোকাল নেটওয়ার্কে ডিভাইসের MAC (Physical) address খুঁজে বের করে।
> * **NAT (Network Address Translation):** প্রাইভেট IP (Internet Protocol) address-কে পাবলিক IP address-এ (এবং বিপরীতভাবে) রূপান্তর করে ইন্টারনেটে যোগাযোগ করায়।

<span style="color: #1D4ED8;">**Q31. How many usable host addresses are there in a /26 IPv4 subnet?**</span>
* A. 30
* B. 64
* C. 126
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 62**</span>

> **ব্যাখ্যা:** `/26` CIDR নোটেশন মানে 32-bit IPv4 ঠিকানার প্রথম `26` বিট নেটওয়ার্কের জন্য নির্ধারিত এবং বাকি বিটগুলো হোস্টের (ডিভাইসের) জন্য।
> * **ধাপ ১ (হোস্ট বিট নির্ণয়):** `h = 32 - 26 = 6` bits।
> * **ধাপ ২ (মোট IP সংখ্যা):** `2⁶ = 64`টি IP ঠিকানা।
> * **ধাপ ৩ (ব্যবহারযোগ্য হোস্ট সংখ্যা):** প্রথম ঠিকানাটি Network ID এবং শেষ ঠিকানাটি Broadcast address হিসেবে সংরক্ষিত থাকে। তাই ব্যবহারযোগ্য হোস্ট = `64 - 2 = 62`টি।

<span style="color: #1D4ED8;">**Q32. The network address of host 172.16.45.200/20 is —**</span>
* A. 172.16.40.0
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 172.16.32.0**</span>
* C. 172.16.45.0
* D. 172.16.0.0

> **ব্যাখ্যা:** কোনো IP ঠিকানার Network Address বের করতে হলে সেটিকে তার Subnet Mask-এর সাথে Bitwise AND করতে হয় বা ব্লক সাইজ ব্যবহার করতে হয়।
> * **ধাপ ১ (Subnet Mask বের করা):** `/20` মানে প্রথম ২০ বিট `1`। অর্থাৎ প্রথম অক্টেট `8` বিট (`255`), দ্বিতীয় অক্টেট `8` বিট (`255`), এবং তৃতীয় অক্টেটে বাকি `20 - 16 = 4`টি বিট `1` (`11110000₂ = 240`)। সুতরাং Subnet Mask = `255.255.240.0`।
> * **ধাপ ২ (Block Size নির্ণয়):** ৩য় অক্টেটে পরিবর্তিত বিটের মান বা Block Size = `256 - 240 = 16`।
> * **ধাপ ৩ (সঠিক ব্লক খোঁজা):** ৩য় অক্টেটে `16`-এর গুণিতকগুলো হলো `0, 16, 32, 48...`। প্রদত্ত IP `172.16.45.200`-এর ৩য় অক্টেটের `45` সংখ্যাটি `32` থেকে `47`-এর ব্লকের মধ্যে পড়ে।
> * **ধাপ ৪ (Network Address):** ৩য় অক্টেটে ব্লকের শুরু `32` এবং ৪র্থ অক্টেটে `0` বসালে Network Address হয় **172.16.32.0**।

### Database Management Systems (DBMS & SQL) (12)

<span style="color: #1D4ED8;">**Q33. Which HTTP method is commonly used to retrieve a resource from a server?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. GET**</span>
* B. POST
* C. DELETE
* D. PATCH

> **ব্যাখ্যা:** REST API বা HTTP-তে সার্ভার থেকে কোনো তথ্য বা রিসোর্স পড়ার/আনার (retrieve) জন্য সবচেয়ে প্রচলিত মেথড হলো **GET**। এটি সার্ভারের ডেটায় কোনো পরিবর্তন ঘটায় না।
> * **উদাহরণ:** মোবাইল ব্যাংকিং অ্যাপ খুলে আপনার বর্তমান অ্যাকাউন্ট ব্যালেন্স বা লেনদেনের ইতিহাস দেখতে অ্যাপটি সার্ভারে **GET** রিকোয়েস্ট পাঠায়।
> **অন্যান্য অপশনের কাজ:**
> * **POST:** সার্ভারে নতুন কোনো রিসোর্স বা ডেটা তৈরি (create/submit) করতে ব্যবহৃত হয়।
> * **DELETE:** সার্ভার থেকে নির্দিষ্ট কোনো রিসোর্স মুছে ফেলতে ব্যবহৃত হয়।
> * **PATCH:** সার্ভারের বিদ্যমান কোনো রিসোর্সের আংশিক তথ্য আপডেট করতে ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q34. A column that refers to the primary key of another table is called a-**</span>
* A. Candidate key
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Foreign key**</span>
* C. Super key
* D. Composite key

> **ব্যাখ্যা:** রিলেশনাল ডেটাবেসে এক টেবিলের কোনো কলাম যখন অন্য একটি টেবিলের **Primary Key**-কে নির্দেশ (refer) করে দুটি টেবিলের মধ্যে সম্পর্ক স্থাপন করে, তখন সেই কলামকে **Foreign Key** বলে। এটি ডেটার **Referential Integrity** বজায় রাখে।
> * **উদাহরণ:** ব্যাংকের `Transactions` টেবিলে থাকা `Account_No` কলামটি `Customers` টেবিলের Primary Key (`Account_No`)-কে নির্দেশ করে—তাই `Transactions` টেবিলে এটি একটি Foreign Key।
> **অন্যান্য অপশনের কাজ:**
> * **Candidate key:** যে কলাম বা কলামসমষ্টি টেবিলের প্রতিটি রো-কে অনন্যভাবে (uniquely) শনাক্ত করতে পারে এবং Primary Key হওয়ার যোগ্য।
> * **Super key:** এমন এক বা একাধিক কলামের সেট যা দিয়ে টেবিলের প্রতিটি রো-কে আলাদা করা যায় (এতে অতিরিক্ত কলামও থাকতে পারে)।
> * **Composite key:** একাধিক কলাম মিলে যখন একটি Primary বা Candidate key তৈরি হয়।

<span style="color: #1D4ED8;">**Q35. A bank transfer crashes after debiting one account but before crediting the other the system rolls back the debit. Which ACID property ensures this?**</span>
* A. Isolation
* B. Consistency
* C. Durability
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Atomicity**</span>

> **ব্যাখ্যা:** ডেটাবেস ট্রানজ্যাকশনের **ACID** বৈশিষ্ট্যের মধ্যে **Atomicity** ("সব অথবা কিছুই না / All or Nothing") নিশ্চিত করে যে কোনো ট্রানজ্যাকশনের সব ধাপ সফলভাবে সম্পন্ন হবে, নতুবা মাঝপথে কোনো ত্রুটি হলে আগের পরিবর্তনগুলো **rollback** হয়ে পূর্বের অবস্থায় ফিরে যাবে।
> * **উদাহরণ:** এক অ্যাকাউন্ট থেকে টাকা কাটার (debit) পর অন্য অ্যাকাউন্টে জমা হওয়ার (credit) আগেই সার্ভার ক্র্যাশ করলে Atomicity-র কারণে টাকা কাটার ধাপটিও বাতিল (rollback) হয়ে যায়, ফলে গ্রাহকের টাকা হারায় না।
> **অন্যান্য অপশনের কাজ:**
> * **Isolation:** একসাথে একাধিক ট্রানজ্যাকশন চললেও একটি অপরটির অসম্পূর্ণ ডেটা দেখে বিভ্রান্ত না হওয়া।
> * **Consistency:** ট্রানজ্যাকশনের আগে ও পরে ডেটাবেস যেন সব নিয়ম ও constraint মেনে বৈধ অবস্থায় থাকে।
> * **Durability:** ট্রানজ্যাকশন commit হওয়ার পর বিদ্যুৎ চলে গেলেও বা ক্র্যাশ করলেও পরিবর্তন স্থায়ীভাবে সেভ থাকা।

<span style="color: #1D4ED8;">**Q36. A distributed store keeps serving requests on both sides of a network partition. According to the CAP theorem, which property is sacrificed?**</span>
* A. Partition tolerance
* B. Availability
* C. Latency
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Consistency**</span>

> **ব্যাখ্যা:** **CAP Theorem** অনুযায়ী, একটি ডিস্ট্রিবিউটেড ডেটা স্টোর একই সাথে তিনটি গুণ—Consistency (C), Availability (A) এবং Partition Tolerance (P)—নিশ্চিত করতে পারে না। নেটওয়ার্ক বিভাজন (**Partition**) ঘটার পরও যদি দুটি অংশই রিকোয়েস্ট সার্ভ করা চালিয়ে যায় (অর্থাৎ **Availability** ধরে রাখে), তবে এক অংশের নতুন আপডেট অন্য অংশে পৌঁছাতে না পারায় **Consistency** বিসর্জন দিতে হয়।
> * **উদাহরণ:** ঢাকার ও চট্টগ্রামের ব্যাংকিং ডেটাবেস সার্ভারের মধ্যে নেটওয়ার্ক বিচ্ছিন্ন (Partition) হওয়ার পরও দুই জায়গাতেই লেনদেন চালু রাখলে (Availability), সাময়িকভাবে দুই সার্ভারে অ্যাকাউন্টের ব্যালেন্স এক নাও থাকতে পারে (Consistency ত্যাগ)।
> **অন্যান্য অপশনের কাজ:**
> * **Partition tolerance:** নেটওয়ার্ক লিংক বিচ্ছিন্ন বা প্যাকেট লস হলেও সিস্টেম সচল থাকার সক্ষমতা (এটি ছাড়া ডিস্ট্রিবিউটেড সিস্টেম চলে না)।
> * **Availability:** প্রতিটি রিকোয়েস্টের জন্য সিস্টেম থেকে কোনো না কোনো রেসপন্স (সফল উত্তর) পাওয়ার নিশ্চয়তা।
> * **Latency:** ডেটা পাঠাতে কত সময় লাগে তার পরিমাপ; এটি CAP theorem-এর তিনটি মূল উপাদানের অংশ নয়।

<span style="color: #1D4ED8;">**Q37. Two transactions execute concurrently. One transaction updates an account balance, while another reads the balance before the first transaction commits. Which anomaly may occur if the second transaction reads the uncommitted value?**</span>
* A. Lost update
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Dirty read**</span>
* C. Phantom read
* D. Deadlock

> **ব্যাখ্যা:** দুটি ট্রানজ্যাকশন একসাথে চলার সময় যখন প্রথম ট্রানজ্যাকশনটি কোনো ডেটা আপডেট করে কিন্তু তখনও `COMMIT` করেনি, আর ঠিক তখনই দ্বিতীয় ট্রানজ্যাকশন সেই অস্থায়ী (uncommitted) মানটি পড়ে ফেলে, তখন তাকে **Dirty read** বলে। যদি প্রথম ট্রানজ্যাকশনটি পরে `ROLLBACK` করে, তবে দ্বিতীয় ট্রানজ্যাকশন ভুল ডেটার ওপর ভিত্তি করে কাজ করে ফেলবে।
> * **উদাহরণ:** একজন কর্মকর্তা অ্যাকাউন্টে ভুল করে ১০ লাখ টাকা যোগ করে save/commit করার আগেই অন্য কাউন্টার থেকে গ্রাহক ওই ১০ লাখ টাকা দেখে উত্তোলনের চেষ্টা করলেন—এটি Dirty read।
> **অন্যান্য অপশনের কাজ:**
> * **Lost update:** দুটি ট্রানজ্যাকশন একই ডেটা পড়ে আলাদা আলাদা আপডেট করলে পরের আপডেটটি আগের আপডেটকে মুছে (overwrite) দেয়।
> * **Phantom read:** একই কুয়েরি দুবার চালালে মাঝখানে অন্য ট্রানজ্যাকশন নতুন রো insert/delete করায় ফলাফলে নতুন "ভৌতিক" রো দেখা যাওয়া।
> * **Deadlock:** দুটি ট্রানজ্যাকশন একে অপরের লক ছাড়ার অপেক্ষায় চিরতরে আটকে যাওয়া।

<span style="color: #1D4ED8;">**Q38. Which SQL command retrieves data from a database?**</span>
* A. UPDATE
* B. DELETE
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SELECT**</span>
* D. INSERT

> **ব্যাখ্যা:** SQL (Structured Query Language)-এ ডেটাবেস টেবিল থেকে তথ্য খুঁজে বের করা বা পড়ার (retrieve) জন্য **SELECT** কমান্ড ব্যবহৃত হয়। এটি DQL (Data Query Language)-এর অন্তর্ভুক্ত।
> * **উদাহরণ:** `SELECT name, balance FROM accounts WHERE balance > 5000;` — ৫ হাজার টাকার বেশি ব্যালেন্স থাকা গ্রাহকদের তালিকা দেখাবে।
> **অন্যান্য অপশনের কাজ:**
> * **UPDATE:** টেবিলে আগে থেকেই থাকা কোনো রো-এর ডেটা পরিবর্তন/হালনাগাদ করে।
> * **DELETE:** টেবিল থেকে নির্দিষ্ট শর্তসাপেক্ষ বা সব রো মুছে ফেলে।
> * **INSERT:** টেবিলে নতুন রো (রেকর্ড) যোগ করে।

<span style="color: #1D4ED8;">**Q39. Which SQL clause filters grouped results based on an aggregate condition?**</span>
* A. WHERE
* B. ORDER BY
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. HAVING**</span>
* D. DISTINCT

> **ব্যাখ্যা:** SQL-এ `GROUP BY` দিয়ে ডেটাকে দলবদ্ধ করার পর **aggregate function** (`COUNT`, `SUM`, `AVG`, `MAX`)-এর ওপর শর্ত বসিয়ে গ্রুপগুলোকে ফিল্টার করতে **HAVING** ক্লজ ব্যবহৃত হয়।
> * **উদাহরণ:** `SELECT branch_id, SUM(amount) FROM loans GROUP BY branch_id HAVING SUM(amount) > 1000000;` — কেবল ১০ লাখ টাকার বেশি লোন দেওয়া শাখাগুলো দেখাবে।
> **অন্যান্য অপশনের কাজ:**
> * **WHERE:** গ্রুপ করার আগে একক (individual) রো-গুলোকে ফিল্টার করে; এতে aggregate function সরাসরি ব্যবহার করা যায় না।
> * **ORDER BY:** কুয়েরির ফলাফলকে ছোট থেকে বড় (`ASC`) বা বড় থেকে ছোট (`DESC`) ক্রমে সাজায়।
> * **DISTINCT:** ফলাফল থেকে পুনরাবৃত্তি (duplicate) মান বাদ দিয়ে শুধু অনন্য মান দেখায়।

<span style="color: #1D4ED8;">**Q40. Which SQL statement removes all rows from a table while retaining the table structure?**</span>
* A. DROP TABLE
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. TRUNCATE TABLE**</span>
* C. ALTER TABLE
* D. CREATE TABLE

> **ব্যাখ্যা:** **TRUNCATE TABLE** কমান্ড একটি টেবিলের ভেতরের **সব রো (ডেটা) স্থায়ীভাবে মুছে ফেলে**, কিন্তু টেবিলের মূল কাঠামো (কলাম, ডেটা টাইপ, কনস্ট্রেইন্ট) অক্ষুণ্ণ রাখে যাতে পরে আবার ডেটা রাখা যায়।
> * **উদাহরণ:** মাসিক অস্থায়ী লেনদেন রিপোর্টের টেবিল খালি করে নতুন মাসের জন্য প্রস্তুত রাখতে `TRUNCATE TABLE temp_report;` ব্যবহার করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **DROP TABLE:** ডেটাসহ পুরো টেবিলের কাঠামোই ডেটাবেস থেকে চিরতরে মুছে ফেলে।
> * **ALTER TABLE:** বিদ্যমান টেবিলের কাঠামো পরিবর্তন করে (যেমন নতুন কলাম যোগ বা বাদ দেওয়া)।
> * **CREATE TABLE:** ডেটাবেসে সম্পূর্ণ নতুন একটি টেবিল তৈরি করে।

<span style="color: #1D4ED8;">**Q41. Which normal form primarily eliminates partial functional dependencies on a candidate key?**</span>
* A. First Normal Form (1NF)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Second Normal Form (2NF)**</span>
* C. Third Normal Form (3NF)
* D. Boyce-Codd Normal Form (BCNF)

> **ব্যাখ্যা:** ডেটাবেস নরমালাইজেশনে **Second Normal Form (2NF)**-এর মূল কাজ হলো **Partial Functional Dependency** দূর করা। কোনো টেবিল 1NF-এ থাকার পর যদি কোনো non-key কলাম একটি যৌগিক (composite) candidate key-র পুরোটার ওপর নির্ভর না করে কেবল তার অংশবিশেষের ওপর নির্ভর করে, তবে টেবিল ভেঙে সেই আংশিক নির্ভরতা দূর করা হয়।
> * **উদাহরণ:** `(Student_ID, Course_ID)` মিলে Primary Key হলে `Student_Name` শুধু `Student_ID`-র ওপর নির্ভর করে (partial dependency); 2NF-এ `Student_Name`-কে আলাদা `Students` টেবিলে নিয়ে যাওয়া হয়।
> **অন্যান্য অপশনের কাজ:**
> * **1NF:** প্রতিটি সেলে একক (atomic) মান নিশ্চিত করে ও পুনরাবৃত্ত গ্রুপ বাদ দেয়।
> * **3NF:** Non-key কলামগুলোর মধ্যকার **Transitive dependency** দূর করে।
> * **BCNF (Boyce-Codd Normal Form):** 3NF-এর আরও কঠোর রূপ, যেখানে প্রতিটি determinant-কে অবশ্যই super key হতে হয়।

<span style="color: #1D4ED8;">**Q42. Which SQL join returns only rows that satisfy the join condition in**</span>
* A. LEFT JOIN
* B. RIGHT JOIN
* C. FULL OUTER JOIN
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. INNER JOIN**</span>

> **ব্যাখ্যা:** SQL-এ **INNER JOIN** দুটি টেবিলের মধ্যে কেবল সেই রো-গুলোকেই ফলাফলে দেখায় যেগুলোতে উভয় টেবিলের join condition মিলে যায় (matching rows in both tables)। *(প্রশ্নের শেষ শব্দটি মূল পেপারে কাটা থাকলেও বাকি অংশের অর্থ এটিই।)*
> * **উদাহরণ:** `Customers` এবং `Orders` টেবিলকে `INNER JOIN` করলে কেবল যেসব গ্রাহক অন্তত একটি অর্ডার করেছেন এবং যেসব অর্ডারের বৈধ গ্রাহক আছেন, তারাই তালিকাভুক্ত হবেন।
> **অন্যান্য অপশনের কাজ:**
> * **LEFT JOIN:** বাম টেবিলের সব রো রাখে এবং ডান টেবিলে মিল না থাকলে `NULL` দেখায়।
> * **RIGHT JOIN:** ডান টেবিলের সব রো রাখে এবং বাম টেবিলে মিল না থাকলে `NULL` দেখায়।
> * **FULL OUTER JOIN:** উভয় টেবিলের সব রো রাখে; যেখানে মিল নেই সেখানে `NULL` বসায়।

<span style="color: #1D4ED8;">**Q43. Which normal form eliminates transitive dependencies of non-key attributes on candidate keys?**</span>
* A. First Normal Form (1NF)
* B. Second Normal Form (2NF)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Third Normal Form (3NF)**</span>
* D. Fourth Normal Form (4NF)

> **ব্যাখ্যা:** **Third Normal Form (3NF)**-এর প্রধান উদ্দেশ্য হলো **Transitive dependency** দূর করা—অর্থাৎ কোনো non-key অ্যাট্রিবিউট যেন candidate key-র বদলে আরেকটি non-key অ্যাট্রিবিউটের ওপর নির্ভরশীল না থাকে (`Key → Non-key A → Non-key B` বাদ দেওয়া)।
> * **উদাহরণ:** `Employees` টেবিলে `Emp_ID → Branch_ID` এবং `Branch_ID → Branch_City` থাকলে `Branch_City` পরোক্ষভাবে `Emp_ID`-র ওপর নির্ভরশীল। 3NF-এ `Branch_City`-কে আলাদা `Branches` টেবিলে সরানো হয়।
> **অন্যান্য অপশনের কাজ:**
> * **1NF:** প্রতিটি কলামে একক (atomic) মান রাখা নিশ্চিত করে।
> * **2NF:** যৌগিক (composite) key-র ওপর আংশিক নির্ভরতা (partial dependency) দূর করে।
> * **4NF:** টেবিলের ভেতরের Multi-valued dependency দূর করে।

<span style="color: #1D4ED8;">**Q44. The two phase locking protocol consists of ___**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. growing & shrinking phase**</span>
* B. shrinking & creation phase
* C. creation & growing phase
* D. destruction & creation phase

> **ব্যাখ্যা:** ডেটাবেসে সিরিয়ালাইজেবিলিটি নিশ্চিত করার **Two-Phase Locking (2PL)** প্রোটোকল দুটি ধাপে কাজ করে:
> * **১. Growing phase:** এই ধাপে ট্রানজ্যাকশন প্রয়োজনীয় লকগুলো অর্জন (acquire) করতে পারে, কিন্তু কোনো লক ছাড়তে (release) পারে না।
> * **২. Shrinking phase:** প্রথম কোনো লক ছাড়ার পর এই ধাপ শুরু হয়; এখানে ট্রানজ্যাকশন শুধু লক ছাড়তে পারে, নতুন কোনো লক আর নিতে পারে না।

### Operating Systems & System Administration (7)

<span style="color: #1D4ED8;">**Q45. Which page replacement algorithm can exhibit Belady's anomaly?**</span>
* A. LRU
* B. Optimal
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. FIFO**</span>
* D. LFU

> **ব্যাখ্যা:** **FIFO (First-In, First-Out)** হলো একমাত্র সাধারণ page replacement অ্যালগরিদম যা **Belady's anomaly** প্রদর্শন করতে পারে। সাধারণত RAM-এ পেজ ফ্রেম (frame) বাড়ালে page fault কমার কথা, কিন্তু FIFO-তে কিছু নির্দিষ্ট reference string-এর ক্ষেত্রে ফ্রেম বাড়ালেও page fault উল্টো বেড়ে যায়—এটিই Belady's anomaly।
> * **উদাহরণ:** ব্যাংকের কাউন্টারে যদি শুধু "যে আগে এসেছে সে আগে বের হবে" (FIFO) নিয়ম মানা হয় এবং সাম্প্রতিক ব্যবহারকে গুরুত্ব না দেওয়া হয়, তবে কাউন্টার বাড়ালেও কখনো কখনো বেশি গ্রাহককে বারবার ঘুরে আসতে হতে পারে।
> **অন্যান্য অপশনের কাজ:**
> * **LRU (Least Recently Used):** সবচেয়ে দীর্ঘ সময় ধরে অব্যবহৃত পেজ সরায়; এটি stack-ভিত্তিক হওয়ায় Belady's anomaly হয় না।
> * **Optimal:** ভবিষ্যতে সবচেয়ে দেরিতে ব্যবহৃত হবে এমন পেজ সরায়; এটি তাত্ত্বিকভাবে সর্বনিম্ন page fault দেয় এবং Belady's anomaly মুক্ত।
> * **LFU (Least Frequently Used):** সবচেয়ে কমবার ব্যবহৃত পেজ সরায়; সাধারণত stack-ভিত্তিক বা ফ্রিকোয়েন্সি-ভিত্তিক হওয়ায় প্রচলিত অর্থে FIFO (First-In, First-Out)-র মতো Belady's anomaly দেখায় না।

<span style="color: #1D4ED8;">**Q46. Which of the following is NOT one of the four necessary conditions for deadlock?**</span>
* A. Mutual exclusion
* B. Hold and wait
* C. Circular wait
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Preemption is allowed**</span>

> **ব্যাখ্যা:** অপারেটিং সিস্টেমে **Deadlock** ঘটার জন্য ৪টি আবশ্যিক শর্ত (Coffman conditions) একসাথে পূরণ হতে হয়: (১) Mutual exclusion, (২) Hold and wait, (৩) **No preemption** (জোর করে রিসোর্স কেড়ে নেওয়া যাবে না), এবং (৪) Circular wait। অপশন D-তে বলা হয়েছে **Preemption is allowed** (অর্থাৎ রিসোর্স জোর করে ফিরিয়ে নেওয়া যাবে), যা deadlock হওয়ার শর্ত নয় বরং deadlock প্রতিরোধের উপায়।
> * **উদাহরণ:** দুটি লেনদেন যদি একে অপরের অ্যাকাউন্ট লক করে অপেক্ষা করতে থাকে, কিন্তু সিস্টেম একজনের লক জোর করে ছাড়িয়ে নিতে পারে (preemption allowed), তবে অচলাবস্থা (deadlock) আর তৈরি হবে না।
> **অন্যান্য অপশনের কাজ:**
> * **Mutual exclusion:** একটি রিসোর্স এক সময়ে কেবল একটি প্রসেসই ব্যবহার করতে পারবে।
> * **Hold and wait:** প্রসেস আগে পাওয়া রিসোর্স ধরে রেখে নতুন রিসোর্সের জন্য অপেক্ষা করে।
> * **Circular wait:** প্রসেসগুলো একে অপরের রিসোর্সের জন্য চক্রাকার অপেক্ষায় আটকে থাকে।

<span style="color: #1D4ED8;">**Q47. A computer system uses a 32-bit virtual address and a page size 4 KB. How many bits are required for the page offset?**</span>
* A. 10 bits
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 12 bits**</span>
* C. 16 bits
* D. 20 bits

> **ব্যাখ্যা:** একটি virtual address দুটি অংশে বিভক্ত: **Page Number** এবং **Page Offset**। Page size-এর সমান বাইট ঠিকানা দেওয়ার জন্য যত বিট লাগে, সেটিই হলো Page Offset।
> * **ধাপ ১:** প্রশ্নে দেওয়া আছে Page size = `4 KB`।
> * **ধাপ ২:** বাইটে রূপান্তর করলে, `4 KB = 4 × 1024 bytes = 2² × 2¹⁰ bytes = 2¹² bytes`।
> * **ধাপ ৩:** একটি পেজের ভেতরের `2¹²`টি আলাদা বাইটকে চিহ্নিত করতে **12 bits** প্রয়োজন। (বাকি `32 - 12 = 20 bits` ব্যবহৃত হয় Page Number-এর জন্য।)

<span style="color: #1D4ED8;">**Q48. Which CPU scheduling algorithm may Cause starvation of low-priority processes?**</span>
* A. First-Come, First-Served (FCFS)
* B. Round Robin
* C. Shortest Remaining Time First with aging
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Priority Scheduling**</span>

> **ব্যাখ্যা:** **Priority Scheduling**-এ উচ্চ অগ্রাধিকারের (high-priority) প্রসেস ক্রমাগত আসতে থাকলে কম অগ্রাধিকারের (low-priority) প্রসেসগুলো দীর্ঘক্ষণ বা অনির্দিষ্টকাল CPU না পেয়ে অপেক্ষায় থাকতে পারে—এই সমস্যাকে **Starvation (বা Indefinite Blocking)** বলে। একে সমাধান করতে **Aging** (অপেক্ষার সাথে সাথে প্রসেসের অগ্রাধিকার বাড়ানো) ব্যবহার করা হয়।
> * **উদাহরণ:** ব্যাংকের VIP কাউন্টারে যদি একের পর এক VIP গ্রাহক আসতেই থাকেন, তবে সাধারণ লাইনের গ্রাহক সারাদিন অপেক্ষা করেও সেবা পাবেন না—এটিই starvation।
> **অন্যান্য অপশনের কাজ:**
> * **FCFS (First-Come, First-Served):** যে আগে আসে সে আগে পায়; তাই কোনো প্রসেসই চিরতরে আটকে থাকে না (starvation হয় না)।
> * **Round Robin:** প্রতিটি প্রসেস পালাক্রমে নির্দিষ্ট time quantum পায়, ফলে সবারই সুযোগ মেলে।
> * **SRTF (Shortest Remaining Time First) with aging:** এখানে **aging** থাকায় দীর্ঘক্ষণ অপেক্ষাকারী প্রসেসের priority ধীরে ধীরে বেড়ে যায় এবং starvation দূর হয়।

<span style="color: #1D4ED8;">**Q49. Processes P1, P2 and P3 arrive at time 0 with burst times 6, 8, and 3 ms and run in FCFS order. The average waiting time is:**</span>
* A. 14/3 ms
* B. 23/3 ms
* C. 17/3 ms
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 20/3 ms**</span>

> **ব্যাখ্যা:** **FCFS (First-Come, First-Served)** নিয়মে প্রসেসগুলো আসার ক্রম (`P1 → P2 → P3`) অনুযায়ী একের পর এক কাজ শেষ করে।
> * **ধাপ ১ (প্রতিটি প্রসেসের অপেক্ষার সময় / Waiting Time):**
>   * `P1` সময় `0` ms-এ শুরু করে, তাই `P1`-এর Waiting Time = `0` ms (কাজ শেষ হয় `0 + 6 = 6` ms-এ)।
>   * `P2` সময় `6` ms-এ শুরু করে, তাই `P2`-এর Waiting Time = `6` ms (কাজ শেষ হয় `6 + 8 = 14` ms-এ)।
>   * `P3` সময় `14` ms-এ শুরু করে, তাই `P3`-এর Waiting Time = `14` ms (কাজ শেষ হয় `14 + 3 = 17` ms-এ)।
> * **ধাপ ২ (মোট ও গড় Waiting Time):**
>   * মোট Waiting Time = `0 + 6 + 14 = 20` ms।
>   * গড় (Average) Waiting Time = `20 / 3` ms।

<span style="color: #1D4ED8;">**Q50. Requiring a process to request execution begins prevents which once before all its resources deadlock condition" -**</span>
* A. Mutual Exclusion
* B. No preemption
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Hold and wait**</span>
* D. Circular wait

> **ব্যাখ্যা:** কোনো প্রসেস কাজ শুরু করার আগেই তার প্রয়োজনীয় সব রিসোর্স একসাথে চেয়ে নিলে বা বরাদ্দ পেলে, সে কিছু রিসোর্স ধরে রেখে বাকি রিসোর্সের জন্য অপেক্ষা করবে না। এর ফলে Deadlock-এর **Hold and wait** শর্তটি প্রতিরোধ করা যায়। *(প্রশ্নের ইংরেজি বাক্যে সামান্য মুদ্রণ ত্রুটি থাকলেও মূল অর্থ: "Requiring a process to request all its resources before execution begins prevents which deadlock condition?")*
> * **উদাহরণ:** রিপোর্ট প্রিন্ট করার প্রোগ্রামটি চলার শুরুতেই ফাইল এবং প্রিন্টার দুটিই একসাথে নিয়ে নিলে, একটি ধরে রেখে আরেকটির জন্য আটকে থাকার (Hold and wait) পরিস্থিতি তৈরি হয় না।
> **অন্যান্য অপশনের কাজ:**
> * **Mutual Exclusion:** রিসোর্স শেয়ার করা গেলে (যেমন read-only ফাইল) এটি ভাঙে।
> * **No preemption:** রিসোর্স জোর করে কেড়ে নেওয়ার অনুমতি থাকলে এটি ভাঙে।
> * **Circular wait:** সব রিসোর্সকে নির্দিষ্ট ক্রম (ordering) দিয়ে সেই ক্রমে রিকোয়েস্ট বাধ্যতামূলক করলে এটি ভাঙে।

<span style="color: #1D4ED8;">**Q51. Which scheduling algorithm assigns each process a fixed time slice in a cyclic manner?**</span>
* A. First Come First Served
* B. Shortest Job First
* C. Priority Scheduling
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Round Robin**</span>

> **ব্যাখ্যা:** **Round Robin** CPU শিডিউলিং অ্যালগরিদমে প্রতিটি প্রসেসকে পালাক্রমে (cyclic manner) একটি নির্দিষ্ট ক্ষুদ্র সময়সীমা বা **time slice (time quantum)** দেওয়া হয়। সময় শেষ হলে কাজ অসমাপ্ত থাকলেও প্রসেসটি আবার সারির (ready queue) পেছনে চলে যায় এবং পরের প্রসেস সুযোগ পায়।
> * **উদাহরণ:** ব্যাংকের একটি হেল্পডেস্কে প্রতিটি গ্রাহককে ২ মিনিট করে কথা বলার সুযোগ দেওয়া হলে, কারও কাজ ২ মিনিটে শেষ না হলে তাকে আবার লাইনের পেছনে দাঁড়াতে হবে—এতে কেউ দীর্ঘক্ষণ আটকে থাকে না।
> **অন্যান্য অপশনের কাজ:**
> * **First Come First Served (FCFS (First-Come, First-Served)):** যে আগে আসে সে পুরো কাজ শেষ না হওয়া পর্যন্ত CPU (Central Processing Unit) ধরে রাখে।
> * **Shortest Job First (SJF (Shortest Job First)):** যে প্রসেসের কাজ সবচেয়ে কম সময়ে শেষ হবে তাকে আগে সুযোগ দেয়।
> * **Priority Scheduling:** উচ্চ অগ্রাধিকারযুক্ত প্রসেসকে আগে CPU (Central Processing Unit) বরাদ্দ দেয়।

### Computer Architecture, Hardware, Digital Logic Design & EEE (5)

<span style="color: #1D4ED8;">**Q52. Which cache mapping technique allows a main-memory block to be placed in any cache line?**</span>
* A. Direct mapping
* B. Set-associative mapping
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Fully associative map**</span>
* D. Fixed mapping

> **ব্যাখ্যা:** **Fully associative mapping** পদ্ধতিতে main memory-র যেকোনো ব্লককে cache memory-র যেকোনো ফাঁকা লাইনে (any cache line) রাখা যায়। এতে cache-এর জায়গা সবচেয়ে ভালোভাবে ব্যবহার হয় এবং conflict miss কমে, তবে সঠিক ব্লক খুঁজে পেতে সব tag একসাথে তুলনা করতে হয়।
> * **উদাহরণ:** নির্দিষ্ট আসন নম্বর ছাড়া মুক্ত পার্কিং লটে যেমন যেকোনো গাড়ি যেকোনো খালি জায়গায় রাখা যায়, এটিও তেমন।
> **অন্যান্য অপশনের কাজ:**
> * **Direct mapping:** মেমোরির প্রতিটি ব্লক cache-এর কেবল একটি নির্দিষ্ট লাইনেই বসতে পারে (`block_no mod cache_lines`)।
> * **Set-associative mapping:** Cache-কে কয়েকটি set-এ ভাগ করা হয়; একটি ব্লক নির্দিষ্ট একটি set-এর ভেতরের যেকোনো লাইনে বসতে পারে।
> * **Fixed mapping:** এটি প্রচলিত আলাদা কোনো cache mapping পরিভাষা নয় (মূলত Direct mapping-এর মতো স্থির অবস্থান বোঝাতে ব্যবহৃত বিভ্রান্তিকর অপশন)।

<span style="color: #1D4ED8;">**Q53. What is the decimal equivalent of the 8-bit two's complement number 11111101?**</span>
* A. -5
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. -3**</span>
* C. 3
* D. -2

> **ব্যাখ্যা:** 8-bit **Two's Complement** পদ্ধতিতে সংখ্যার সবচেয়ে বামের বিটটি (MSB) চিহ্ন নির্দেশ করে (`0` হলে ধনাত্মক, `1` হলে ঋণাত্মক)। এখানে `11111101`-এর প্রথম বিট `1` হওয়ায় এটি একটি ঋণাত্মক সংখ্যা।
> * **ধাপ ১ (1's Complement / বিট উল্টানো):** `11111101`-এর প্রতিটি বিট উল্টে দিলে (`0` কে `1` এবং `1` কে `0`) পাই `00000010`।
> * **ধাপ ২ (2's Complement / ১ যোগ করা):** `00000010 + 1 = 00000011`।
> * **ধাপ ৩ (দশমিকে রূপান্তর):** বাইনারি `00000011` = `2¹ + 2⁰ = 2 + 1 = 3`।
> * **ধাপ ৪ (চিহ্ন বসানো):** যেহেতু মূল সংখ্যার MSB ছিল `1`, তাই সংখ্যাটির মান হবে **-3**।

<span style="color: #1D4ED8;">**Q54. The decimal value of binary 10110110 is:**</span>
* A. 172
* B. 180
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 182**</span>
* D. 190

> **ব্যাখ্যা:** বাইনারি সংখ্যা `10110110`-কে দশমিকে রূপান্তর করতে হলে ডান দিক থেকে বামে প্রতিটি বিটকে $2^0, 2^1, 2^2...$ দিয়ে গুণ করে যোগ করতে হয়।
> * **ধাপ ১ (স্থানীয় মান বসানো):** বাম থেকে ডানে বিটগুলো (`1, 0, 1, 1, 0, 1, 1, 0`) যথাক্রমে `128, 64, 32, 16, 8, 4, 2, 1` স্থানীয় মানের ঘরে বসে।
> * **ধাপ ২ (গুণ ও যোগ):** `(1×128) + (0×64) + (1×32) + (1×16) + (0×8) + (1×4) + (1×2) + (0×1)`
> * **ধাপ ৩ (ফলাফল):** `128 + 0 + 32 + 16 + 0 + 4 + 2 + 0 = 182`।

<span style="color: #1D4ED8;">**Q55. Which of the following is the fastest storage location?**</span>
* A. L2 cache
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. CPU register**</span>
* C. RAM
* D. Hard disk

> **ব্যাখ্যা:** কম্পিউটারের মেমোরি হায়ারার্কিতে **CPU register** সরাসরি প্রসেসরের ভেতরেই থাকে এবং এর এক্সেস স্পিড সবচেয়ে বেশি (ন্যানোসেকেন্ডের ভগ্নাংশ)। CPU-র কাছ থেকে মেমোরি যত দূরে যায়, গতি তত কমে ও ধারণক্ষমতা বাড়ে।
> * **গতির ক্রম:** `CPU Register > L1/L2/L3 Cache > RAM > SSD / Hard Disk`।
> **অন্যান্য অপশনের কাজ:**
> * **L2 cache:** CPU (Central Processing Unit)-র বাইরে বা কোরের পাশে থাকা দ্রুতগতির মেমোরি, তবে Register-এর চেয়ে ধীর।
> * **RAM (Random Access Memory):** প্রধান মেমোরি (Main Memory), যা Cache ও Register-এর চেয়ে ধীর কিন্তু Hard disk-এর চেয়ে অনেক দ্রুত।
> * **Hard disk:** স্থায়ী (secondary) স্টোরেজ, যা এই অপশনগুলোর মধ্যে সবচেয়ে ধীর।

<span style="color: #1D4ED8;">**Q56. Which RAID level uses block-level striping with distributed parity and can tolerate one disk failure?**</span>
* A. RAID 0
* B. RAID 1
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. RAID 5**</span>
* D. RAID 6

> **ব্যাখ্যা:** **RAID 5**-এ ডেটাকে ব্লক আকারে ভাগ করে সব ডিস্কে ছড়িয়ে দেওয়া হয় (**block-level striping**) এবং সাথে **distributed parity** রাখা হয় (ন্যূনতম ৩টি ডিস্ক লাগে)। এর ফলে যেকোনো **১টি ডিস্ক নষ্ট হলেও** বাকি ডিস্কগুলোর ডেটা ও parity ব্যবহার করে সিস্টেম চালু রাখা এবং ডেটা পুনরুদ্ধার করা সম্ভব।
> * **উদাহরণ:** ব্যাংকের কোর সার্ভারে ৪টি হার্ডডিস্ক দিয়ে RAID 5 কনফিগার করা থাকলে হঠাৎ ১টি ডিস্ক বিকল হলেও গ্রাহকদের লেনদেন বন্ধ হয় না।
> **অন্যান্য অপশনের কাজ:**
> * **RAID (Redundant Array of Independent Disks) 0:** শুধু striping করে (parity বা backup নেই); স্পিড বেশি হলেও ১টি ডিস্ক নষ্ট হলে পুরো ডেটা হারিয়ে যায়।
> * **RAID (Redundant Array of Independent Disks) 1:** Mirroring করে (একই ডেটার হুবহু কপি অন্য ডিস্কে রাখে), এখানে parity নেই।
> * **RAID (Redundant Array of Independent Disks) 6:** Dual distributed parity ব্যবহার করে এবং একসাথে **২টি ডিস্ক** নষ্ট হলেও ডেটা সুরক্ষিত রাখতে পারে।

### Cyber Security, Cryptography & Software Security (4)

<span style="color: #1D4ED8;">**Q57. The most effective primary defense against SQL injection is:**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Parameterized queries**</span>
* B. Longer passwords
* C. Longer session timeouts
* D. Disabling cookies

> **ব্যাখ্যা:** **SQL Injection (SQLi)** আক্রমণ প্রতিরোধের সবচেয়ে কার্যকর ও মৌলিক উপায় হলো **Parameterized queries** (বা Prepared Statements) ব্যবহার করা। এতে ব্যবহারকারীর ইনপুটকে SQL কমান্ডের অংশ হিসেবে না ভেবে কেবল নিরাপদ ডেটা (literal value) হিসেবে প্রক্রিয়া করা হয়।
> * **উদাহরণ:** লগইন ফর্মে কেউ `' OR '1'='1` লিখলেও Parameterized query সেটিকে পাসওয়ার্ড বা ইউজারনেম টেক্সট হিসেবেই তুলনা করে, ফলে হ্যাকার ডেটাবেস কোয়েরির গঠন বদলে লগইন বাইপাস করতে পারে না। *(বড় পাসওয়ার্ড, সেশন টাইমআউট বাড়ানো বা কুকি বন্ধ রাখা—এগুলোর কোনোটাই SQL কোয়েরিতে ইনপুট মেশানো আটকায় না।)*

<span style="color: #1D4ED8;">**Q58. A logged-in user with a "viewer" role receives HTTP 403 on an admin page. Which concept denied access?**</span>
* A. Authentication
* B. Encryption
* C. Hashing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Authorization**</span>

> **ব্যাখ্যা:** এখানে ব্যবহারকারী ইতোমধ্যেই লগ-ইন করা আছেন (অর্থাৎ তার পরিচয় যাচাই বা **Authentication** সম্পন্ন হয়েছে)। কিন্তু "viewer" রোলের অ্যাডমিন পেজে যাওয়ার **অনুমতি (permission)** না থাকায় `HTTP 403 Forbidden` এসেছে—এই অনুমতি নিয়ন্ত্রণ প্রক্রিয়াকেই **Authorization** বলে।
> * **উদাহরণ:** ব্যাংকের অফিসে আইডি কার্ড স্ক্যান করে ভেতরে ঢোকা হলো Authentication, আর আইটি অফিসার হওয়ায় আপনি ভল্ট রুমে ঢুকতে পারবেন না—এটি হলো Authorization।
> **অন্যান্য অপশনের কাজ:**
> * **Authentication:** পাসওয়ার্ড বা বায়োমেট্রিকের মাধ্যমে ব্যবহারকারী আসলেই কে তা যাচাই করা।
> * **Encryption:** তথ্যকে গোপন সংকেতে রূপান্তর করা যাতে অননুমোদিত কেউ পড়তে না পারে।
> * **Hashing:** ডেটাকে একমুখী (one-way) নির্দিষ্ট দৈর্ঘ্যের ফিক্সড স্ট্রিংয়ে রূপান্তর করা (যেমন পাসওয়ার্ড সংরক্ষণে)।

<span style="color: #1D4ED8;">**Q59. Which of the following is NOT an object-oriented programming principle?**</span>
* A. Encapsulation
* B. Inheritance generally
* C. Polymorphism
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Compilation**</span>

> **ব্যাখ্যা:** Object-Oriented Programming (OOP)-এর চারটি মূল স্তম্ভ (principles) হলো: **Encapsulation**, **Abstraction**, **Inheritance** এবং **Polymorphism**। অন্যদিকে **Compilation** হলো সোর্স কোডকে মেশিন কোডে রূপান্তরের একটি প্রক্রিয়া—এটি কোনো OOP নীতি নয় (C বা Pascal-এর মতো নন-OOP ভাষাতেও compilation হয়)।
> **অন্যান্য অপশনের কাজ:**
> * **Encapsulation:** ডেটা ও সেই ডেটার ওপর কাজ করা মেথডগুলোকে একটি ক্লাসের ভেতরে একসাথে বেঁধে রাখা ও সুরক্ষা দেওয়া।
> * **Inheritance:** একটি ক্লাস (Subclass) অন্য ক্লাসের (Superclass) বৈশিষ্ট্য ও মেথড উত্তরাধিকারসূত্রে পাওয়া।
> * **Polymorphism:** একই মেথড বা ইন্টারফেস ভিন্ন ভিন্ন পরিস্থিতিতে ভিন্ন রূপে কাজ করার ক্ষমতা।

<span style="color: #1D4ED8;">**Q60. Which OOP concept allows a subclass to provide its own implementation of a method inherited from a superclass?**</span>
* A. Encapsulation
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Method overriding**</span>
* C. Method overloading
* D. Data abstraction

> **ব্যাখ্যা:** OOP-তে যখন একটি Subclass তার Superclass থেকে পাওয়া (inherited) কোনো মেথডকে একই নাম ও প্যারামিটারসহ নিজের প্রয়োজন অনুযায়ী নতুনভাবে (own implementation) লিখে নেয়, তখন তাকে **Method overriding** বলে। এটি Run-time polymorphism-এর উদাহরণ।
> * **উদাহরণ:** `BankAccount` ক্লাসে `calculateInterest()` মেথড আছে; এর চাইল্ড ক্লাস `SavingsAccount` ও `FixedDepositAccount` নিজেদের আলাদা সুদের হার অনুযায়ী ওই একই মেথডটিকে override করে আলাদা হিসাব রাখে।
> **অন্যান্য অপশনের কাজ:**
> * **Encapsulation:** ডেটা ও মেথডকে ক্লাসের ভেতরে আবদ্ধ করে সরাসরি অ্যাক্সেস নিয়ন্ত্রণ করা।
> * **Method overloading:** একই ক্লাসের ভেতরে একই নামের কিন্তু ভিন্ন প্যারামিটারযুক্ত একাধিক মেথড থাকা (Compile-time polymorphism)।
> * **Data abstraction:** অভ্যন্তরীণ জটিলতা আড়াল করে কেবল প্রয়োজনীয় কার্যকারিতা বাইরে দেখানো।

### Software Engineering & System Design (SDLC) (10)

<span style="color: #1D4ED8;">**Q61. Which architecture decomposes an application into small, independently deployable services?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Microservices**</span>
* B. Monolithic
* C. Layered
* D. Peer-to-peer

> **ব্যাখ্যা:** **Microservices architecture**-এ একটি বড় অ্যাপ্লিকেশনকে অনেকগুলো ছোট, স্বতন্ত্রভাবে কাজ করা ও আলাদাভাবে ডেপ্লয়যোগ্য (independently deployable) সার্ভিসে ভাগ করা হয়।
> * **উদাহরণ:** মোবাইল ব্যাংকিং অ্যাপে Login, Balance Check, Fund Transfer ও Notification আলাদা আলাদা Microservice হলে একটি সার্ভিসে আপডেট দিলেও পুরো অ্যাপ বন্ধ করতে হয় না।
> **অন্যান্য অপশনের কাজ:**
> * **Monolithic:** পুরো অ্যাপ্লিকেশনের সব ফিচার একটাই বড় কোডবেস ও একটাই ডেপ্লয়মেন্ট ইউনিট হিসেবে থাকে।
> * **Layered:** অ্যাপ্লিকেশনকে অনুভূমিক স্তরে (যেমন Presentation, Business Logic, Data Access) ভাগ করা হয়।
> * **Peer-to-peer:** কেন্দ্রীয় সার্ভার ছাড়া প্রতিটি নোড সরাসরি একে অপরের সাথে ক্লায়েন্ট ও সার্ভার হিসেবে কাজ করে।

<span style="color: #1D4ED8;">**Q62. In the Software Development Life Cycle (SDLC), which phase primarily identifies user needs and system requirements?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Requirements analysis**</span>
* B. Coding
* C. Deployment
* D. Maintenance

> **ব্যাখ্যা:** SDLC (Software Development Life Cycle)-এর প্রথম ও গুরুত্বপূর্ণ ধাপ হলো **Requirements analysis**। এই ধাপে ক্লায়েন্ট বা ব্যবহারকারীর চাহিদা সংগ্রহ করে বিশ্লেষণ করা হয় এবং সফটওয়্যারে কী কী কাজ করবে তা SRS (Software Requirement Specification) হিসেবে নথিভুক্ত করা হয়।
> * **উদাহরণ:** ব্যাংকের জন্য নতুন লোন ম্যানেজমেন্ট সফটওয়্যার বানানোর আগে ব্যাংক কর্মকর্তাদের সাথে বসে কী কী রিপোর্ট ও ফিচার লাগবে তা ঠিক করা হলো Requirements analysis।
> **অন্যান্য অপশনের কাজ:**
> * **Coding:** ডিজাইন অনুযায়ী প্রোগ্রামিং ভাষায় সফটওয়্যারের কোড লেখার ধাপ।
> * **Deployment:** তৈরি ও টেস্ট করা সফটওয়্যারকে লাইভ সার্ভারে ব্যবহারকারীদের জন্য উন্মুক্ত করার ধাপ।
> * **Maintenance:** সফটওয়্যার চালুর পর বাগ ফিক্স, আপডেট ও পারফরম্যান্স উন্নয়নের চলমান ধাপ।

<span style="color: #1D4ED8;">**Q63. In Scrum, a fixed-length iteration that produces a potentially shippable increment is called a:**</span>
* A. Backlog
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Sprint**</span>
* C. Epic
* D. Burndown

> **ব্যাখ্যা:** Agile/Scrum ফ্রেমওয়ার্কে একটি নির্দিষ্ট সময়সীমার (সাধারণত ১ থেকে ৪ সপ্তাহ) ছোট iteration বা চক্র, যার শেষে ব্যবহারযোগ্য (potentially shippable) সফটওয়্যার অংশ তৈরি হয়, তাকে **Sprint** বলে।
> * **উদাহরণ:** ব্যাংকিং অ্যাপ ডেভেলপমেন্ট টিম ২ সপ্তাহের একটি Sprint-এ শুধু "বিল পেমেন্ট" ফিচারটি তৈরি ও টেস্ট করে ডেলিভারির জন্য প্রস্তুত করল।
> **অন্যান্য অপশনের কাজ:**
> * **Backlog:** প্রজেক্টের সব প্রয়োজনীয় ফিচার ও কাজের অগ্রাধিকারভিত্তিক তালিকা (Product Backlog / Sprint Backlog)।
> * **Epic:** একটি বিশাল কাজের অংশ বা বড় ইউজার স্টোরি, যাকে পরে ছোট ছোট স্টোরি ও টাস্কে ভাগ করা হয়।
> * **Burndown:** Sprint-এ প্রতিদিন কী পরিমাণ কাজ বাকি আছে তা দেখানোর চার্ট (Burndown chart)।

<span style="color: #1D4ED8;">**Q64. Testing performed to decide whether a system meets the customer's requirements and can be accepted is:**</span>
* A. Unit testing
* B. Integration testing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Acceptance testing**</span>
* D. Regression testing

> **ব্যাখ্যা:** **Acceptance testing** (বিশেষত User Acceptance Testing বা UAT) করা হয় সফটওয়্যার ডেলিভারির চূড়ান্ত ধাপে—এটি যাচাই করার জন্য যে সিস্টেমটি গ্রাহকের সব ব্যবসায়িক চাহিদা পূরণ করছে কি না এবং ব্যবহারের জন্য গ্রহণযোগ্য কি না।
> * **উদাহরণ:** সফটওয়্যার কোম্পানি কোর ব্যাংকিং সিস্টেম বানিয়ে দেওয়ার পর ব্যাংকের কর্মকর্তারা নিজেরা টেস্ট লেনদেন চালিয়ে সিস্টেম বুঝে নিলেন—এটিই Acceptance testing।
> **অন্যান্য অপশনের কাজ:**
> * **Unit testing:** কোডের ক্ষুদ্রতম অংশ (যেমন একটি ফাংশন বা মেথড) আলাদাভাবে ঠিক কাজ করছে কি না তা পরীক্ষা করা।
> * **Integration testing:** একাধিক মডিউল বা কম্পোনেন্ট একসাথে যুক্ত করে তাদের মধ্যে ডেটা আদান-প্রদান ঠিক আছে কি না তা দেখা।
> * **Regression testing:** কোডে নতুন কোনো পরিবর্তন বা বাগ ফিক্স করার পর আগের কার্যকর ফিচারগুলো ভেঙে যায়নি তা নিশ্চিত করা।

<span style="color: #1D4ED8;">**Q65. A control-flow graph (one connected component) has 14 edges and 11 nodes. Its cyclomatic complexity is:**</span>
* A. 3
* B. 4
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 5**</span>
* D. 6

> **ব্যাখ্যা:** একটি প্রোগ্রামের Control-Flow Graph (CFG)-এ স্বাধীন পথের সংখ্যা বা জটিলতা মাপতে McCabe-এর **Cyclomatic Complexity** সূত্র ব্যবহৃত হয়: `V(G) = E - N + 2P`।
> * **ধাপ ১:** প্রশ্নে দেওয়া আছে: Edges (`E`) = `14`, Nodes (`N`) = `11`, Connected components (`P`) = `1`।
> * **ধাপ ২:** সূত্রে মান বসিয়ে পাই, `V(G) = 14 - 11 + 2(1)`।
> * **ধাপ ৩:** `V(G) = 3 + 2 = 5`। অর্থাৎ ন্যূনতম ৫টি স্বাধীন টেস্ট কেস হলে সব ব্রাঞ্চ কভার করা যাবে।

<span style="color: #1D4ED8;">**Q66. A well-modularized design typically shows:**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. High cohesion and low coupling**</span>
* B. Low cohesion and high coupling
* C. High cohesion and high coupling
* D. Low cohesion and low coupling

> **ব্যাখ্যা:** একটি সুসংগঠিত মডিউলার ডিজাইনের মূল লক্ষ্য হলো **High cohesion and low coupling**। **High cohesion** মানে একটি মডিউলের ভেতরের সব কাজ একই সুনির্দিষ্ট উদ্দেশ্যের সাথে ঘনিষ্ঠভাবে যুক্ত থাকা; আর **Low coupling** মানে এক মডিউলের ওপর অন্য মডিউলের নির্ভরতা কম থাকা।
> * **উদাহরণ:** গাড়ির ইঞ্জিন ও এসি ইউনিট যদি আলাদা মডিউল হয় (Low coupling), তবে এসি মেরামতের সময় ইঞ্জিন খুলতে হয় না; আর এসির ভেতরের সব যন্ত্রাংশ শুধু ঠান্ডা করার কাজেই নিয়োজিত (High cohesion)।

<span style="color: #1D4ED8;">**Q67. "A class should have only one reason to change" describes:**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Single Responsibility Principle**</span>
* B. Open/Closed Principle
* C. Liskov Substitution Principle
* D. Interface Segregation Principle

> **ব্যাখ্যা:** SOLID নীতির প্রথম নীতি হলো **Single Responsibility Principle (SRP)**, যার বক্তব্য: *"A class should have only one reason to change"*—অর্থাৎ একটি ক্লাস বা মডিউল কেবল একটি নির্দিষ্ট দায়িত্ব বা কাজের জন্যই দায়ী থাকবে।
> * **উদাহরণ:** একটি `Account` ক্লাসে যদি শুধু অ্যাকাউন্টের ব্যালেন্স হিসাব থাকে এবং রিপোর্ট প্রিন্ট বা ইমেইল পাঠানোর কোড আলাদা ক্লাসে থাকে, তবে ইমেইলের ফরম্যাট বদলালে `Account` ক্লাস পরিবর্তন করতে হবে না।
> **অন্যান্য অপশনের কাজ:**
> * **Open/Closed Principle:** কোড নতুন ফিচার যুক্ত করার জন্য উন্মুক্ত (open for extension), কিন্তু বিদ্যমান কোড পরিবর্তনের জন্য বন্ধ (closed for modification) থাকবে।
> * **Liskov Substitution Principle:** সাবক্লাসের অবজেক্টকে তার প্যারেন্ট ক্লাসের অবজেক্টের জায়গায় বসালেও প্রোগ্রামের আচরণ সঠিক থাকবে।
> * **Interface Segregation Principle:** বড় একটি ইন্টারফেস চাপিয়ে না দিয়ে ছোট ছোট নির্দিষ্ট কাজের ইন্টারফেস তৈরি করা।

<span style="color: #1D4ED8;">**Q68. Which pattern ensures a class has only one instance with a global access point?**</span>
* A. Factory Method
* B. Builder
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Singleton**</span>
* D. Decorator

> **ব্যাখ্যা:** **Singleton** ডিজাইন প্যাটার্ন নিশ্চিত করে যে পুরো অ্যাপ্লিকেশনের জীবনচক্রে একটি ক্লাসের কেবল **একটিমাত্র instance (object)** তৈরি হবে এবং যেকোনো জায়গা থেকে সেটি ব্যবহারের জন্য একটি গ্লোবাল অ্যাক্সেস পয়েন্ট থাকবে।
> * **উদাহরণ:** পুরো ব্যাংকিং অ্যাপ্লিকেশনের জন্য একটিমাত্র `DatabaseConnectionPool` বা `ConfigManager` অবজেক্ট রাখা, যাতে বারবার নতুন সংযোগ খুলে মেমোরি নষ্ট না হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Factory Method:** অবজেক্ট তৈরির কাজটি সাবক্লাস বা একটি ফ্যাক্টরি মেথডের হাতে ছেড়ে দেয়, সরাসরি কনস্ট্রাক্টর কল না করে।
> * **Builder:** জটিল অবজেক্টকে ধাপে ধাপে সহজভাবে তৈরি করার প্যাটার্ন।
> * **Decorator:** মূল ক্লাসের কোড না বদলেই রানটাইমে অবজেক্টে নতুন আচরণ বা বৈশিষ্ট্য যোগ করে।

<span style="color: #1D4ED8;">**Q69. Each time a new discount type is added, developers edit an existing if-else chain in Pricing Service. Which principle is mainly violated?**</span>
* A. Liskov Substitution
* B. Interface Segregation
* C. DRY
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Open/Closed**</span>

> **ব্যাখ্যা:** SOLID-এর **Open/Closed Principle (OCP)** বলে যে সফটওয়্যার এনটিটি নতুন ফিচার যোগ করার জন্য উন্মুক্ত (open for extension) থাকবে, কিন্তু পুরনো পরীক্ষিত কোড বদলানোর জন্য বন্ধ (closed for modification) থাকবে। প্রতিবার নতুন ডিসকাউন্ট যোগ করতে গিয়ে যদি পুরনো `if-else` চেইন এডিট করতে হয়, তবে স্পষ্টতই **Open/Closed Principle** ভঙ্গ হচ্ছে।
> * **উদাহরণ:** `DiscountStrategy` নামে একটি ইন্টারফেস রাখলে নতুন ডিসকাউন্টের জন্য শুধু নতুন ক্লাস বানালেই চলবে, `PricingService`-এর পুরনো কোডে হাত দিতে হবে না।
> **অন্যান্য অপশনের কাজ:**
> * **Liskov Substitution:** প্যারেন্ট ক্লাসের পরিবর্তে সাবক্লাস ব্যবহার করলে যেন বাগ না আসে তা নিশ্চিত করে।
> * **Interface Segregation:** অপ্রয়োজনীয় মেথডসহ বড় ইন্টারফেসের বদলে ছোট নির্দিষ্ট ইন্টারফেস ব্যবহার করতে বলে।
> * **DRY (Don't Repeat Yourself):** একই কোড বা লজিক বারবার কপি-পেস্ট না করে পুনর্ব্যবহারযোগ্য করার নীতি।

<span style="color: #1D4ED8;">**Q70. What does ACT stands for in Boehm model for software maintenance?**</span>
* A. Actual change track
* B. Annual change track
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Annual change traffic**</span>
* D. Actual change traffic

> **ব্যাখ্যা:** সফটওয়্যার ইঞ্জিনিয়ারিংয়ে ব্যারি বোয়েহম (Barry Boehm)-এর COCOMO সফটওয়্যার রক্ষণাবেক্ষণ মডেলে **ACT**-এর পূর্ণরূপ হলো **Annual Change Traffic**। এটি নির্ণয় করে এক বছরে সফটওয়্যারের মোট কোডের কত ভগ্নাংশ বা শতাংশ নতুন যোগ করা বা পরিবর্তন (added/modified) করা হচ্ছে, যা দিয়ে বার্ষিক মেইনটেন্যান্স প্রচেষ্টা (effort) হিসাব করা হয়।

### Cloud Computing, AI/ML & Emerging Tech (5)

<span style="color: #1D4ED8;">**Q71. Renting virtual machines, storage, OS and applications yourself is: and networks while managing the OS and applications yourself is:**</span>
* A. SaaS
* B. PaaS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. IaaS**</span>
* D. DBaaS

> **ব্যাখ্যা:** ক্লাউড কম্পিউটিংয়ের **IaaS (Infrastructure as a Service)** মডেলে ক্লাউড প্রদানকারী ভার্চুয়াল মেশিন, স্টোরেজ ও নেটওয়ার্কিং অবকাঠামো ভাড়া দেয়; আর ব্যবহারকারী নিজে Operating System, middleware ও অ্যাপ্লিকেশন ইনস্টল ও ম্যানেজ করে। *(প্রশ্নের মূল ইংরেজি লাইনটি OCR-এ সামান্য অগোছালো হলেও অর্থ এটাই।)*
> * **উদাহরণ:** AWS EC2 বা Google Compute Engine-এ ভার্চুয়াল সার্ভার ভাড়া নিয়ে নিজের মতো Ubuntu/Windows ও ব্যাংকিং সফটওয়্যার সেটআপ করা হলো IaaS।
> **অন্যান্য অপশনের কাজ:**
> * **SaaS (Software as a Service):** সরাসরি তৈরি সফটওয়্যার ইন্টারনেটে ব্যবহার করা (যেমন Gmail, Google Docs)।
> * **PaaS (Platform as a Service):** OS (Operating System) ও রানটাইম ক্লাউড প্রদানকারী ম্যানেজ করে, ডেভেলপার শুধু নিজের কোড ডেপ্লয় করে (যেমন Heroku, App Engine)।
> * **DBaaS (Database as a Service):** ক্লাউড থেকে রেডি-টু-ইউজ ম্যানেজড ডেটাবেস সার্ভিস ভাড়া নেওয়া (যেমন AWS (Amazon Web Services) RDS (Relational Database Service))।

<span style="color: #1D4ED8;">**Q72. In an LLM, a token is:**</span>
* A. A password for API access
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. A unit of text the model processes**</span>
* C. A neural network layer
* D. A GPU instruction

> **ব্যাখ্যা:** Large Language Model (LLM)-এ **Token** হলো টেক্সটের ক্ষুদ্রতম একক, যা ভেঙে মডেল লেখা পড়ে ও তৈরি করে। একটি টোকেন একটি সম্পূর্ণ শব্দ, শব্দের অংশ (sub-word), যতিচিহ্ন বা স্পেস হতে পারে।
> * **উদাহরণ:** সাধারণত ইংরেজিতে ১০০টি টোকেন প্রায় ৭৫টি শব্দের সমান হয়; যেমন `"banking"` একটি বা `"unbelievable"` ভেঙে ২-৩টি টোকেন হতে পারে। *(এটি API পাসওয়ার্ড, নিউরাল লেয়ার বা GPU নির্দেশনা নয়।)*

<span style="color: #1D4ED8;">**Q73. Supervised learning means training a model on:**</span>
* A. Unlabelled data to find clusters
* B. Rewards only, with no examples
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Labelled input-output examples**</span>
* D. Data with no target at all

> **ব্যাখ্যা:** **Supervised learning** হলো মেশিন লার্নিংয়ের এমন একটি পদ্ধতি যেখানে মডেলকে আগে থেকেই সঠিক উত্তর বা লেবেলযুক্ত ইনপুট-আউটপুট উদাহরণ (**labelled input-output examples**) দিয়ে প্রশিক্ষণ (train) দেওয়া হয়, যাতে পরে নতুন অজানা ডেটার জন্য সঠিক আউটপুট অনুমান করতে পারে।
> * **উদাহরণ:** ব্যাংকের বিগত ১০,০০০ লেনদেনের ডেটায় কোনগুলো `"Fraud"` আর কোনগুলো `"Normal"` তা আগে থেকেই চিহ্নিত (label) করে মডেলকে শেখানো।
> **অন্যান্য অপশনের কাজ:**
> * **Unlabelled data to find clusters:** এটি **Unsupervised learning** (যেমন K-means clustering)-এর কাজ।
> * **Rewards only, with no examples:** এটি **Reinforcement learning**-এর পদ্ধতি (পুরস্কার ও শাস্তির মাধ্যমে শেখা)।
> * **Data with no target at all:** টার্গেট না থাকলে তা unsupervised বা ডেটা অ্যানালাইসিস হয়, supervised নয়।

<span style="color: #1D4ED8;">**Q74. In the Model Context Protocol, resources, and prompts to an AI the component that exposes tools, application is the:**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. MCP server**</span>
* B. Vector database
* C. Tokenizer
* D. Reranker

> **ব্যাখ্যা:** **Model Context Protocol (MCP)** হলো AI অ্যাপ্লিকেশন (Client/Host) এবং বহিরাগত ডেটা/টুলের মধ্যে যোগাযোগের একটি উন্মুক্ত স্ট্যান্ডার্ড। এতে যে উপাদানটি AI অ্যাপ্লিকেশনের কাছে **tools, resources এবং prompts** উন্মুক্ত (expose) করে, তাকে **MCP server** বলে।
> * **উদাহরণ:** কোনো AI অ্যাসিস্ট্যান্ট যাতে ব্যাংকের অভ্যন্তরীণ ডেটাবেস বা ফাইল পড়তে পারে, সেজন্য তৈরি ছোট কানেক্টর সার্ভিসটিই হলো MCP server।
> **অন্যান্য অপশনের কাজ:**
> * **Vector database:** টেক্সট বা ছবির numerical embedding সংরক্ষণ ও semantic search করার ডেটাবেস।
> * **Tokenizer:** ইনপুট টেক্সটকে LLM (Large Language Model)-এর বোঝার উপযোগী টোকেনে রূপান্তর করে।
> * **Reranker:** সার্চ রেজাল্ট বা ডকুমেন্টগুলোকে প্রাসঙ্গিকতার ভিত্তিতে পুনরায় সাজায়।

<span style="color: #1D4ED8;">**Q75. The cosine similarity between vectors (1, 2, 2) and (2, 1, 2) is:**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 8/9**</span>
* B. 2/3
* C. 1/3
* D. 1

> **ব্যাখ্যা:** দুটি ভেক্টর $A = (a_1, a_2, a_3)$ এবং $B = (b_1, b_2, b_3)$-এর মধ্যকার কোসাইন সাদৃশ্য (**Cosine Similarity**) নির্ণয়ের সূত্র: $\cos(\theta) = \frac{A \cdot B}{\|A\| \|B\|}$।
> * **ধাপ ১ (Dot Product নির্ণয়):** $A \cdot B = (1 \times 2) + (2 \times 1) + (2 \times 2) = 2 + 2 + 4 = 8$।
> * **ধাপ ২ (ভেক্টরদ্বয়ের মান / Magnitude নির্ণয়):**
>   * $\|A\| = \sqrt{1^2 + 2^2 + 2^2} = \sqrt{1 + 4 + 4} = \sqrt{9} = 3$
>   * $\|B\| = \sqrt{2^2 + 1^2 + 2^2} = \sqrt{4 + 1 + 4} = \sqrt{9} = 3$
> * **ধাপ ৩ (অনুপাত নির্ণয়):** $\text{Cosine Similarity} = \frac{8}{3 \times 3} = \frac{8}{9}$।

### Mathematics & Analytical Ability (15)

<span style="color: #1D4ED8;">**Q76. The expression A + A' B simplifies to:**</span>
* A. A
* B. A'B
* C. AB
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. A + B**</span>

> **ব্যাখ্যা:** বুলিয়ান বীজগণিতের **Distributive Law** এবং **Complement Law** ব্যবহার করে রাশিটি সহজেই সরল করা যায়।
> * **ধাপ ১ (Distributive Law):** `A + A'B = (A + A')(A + B)` [যেহেতু `X + YZ = (X + Y)(X + Z)`]
> * **ধাপ ২ (Complement Law):** বুলিয়ান লজিকে `A + A' = 1`।
> * **ধাপ ৩ (Identity Law):** `1 · (A + B) = A + B`।
> * *(বিকল্প পদ্ধতি: `A = A(1 + B) = A + AB`, তাই `A + A'B = A + AB + A'B = A + B(A + A') = A + B·1 = A + B`।)*

<span style="color: #1D4ED8;">**Q77. At simple interest, a sum becomes 9 times itself in 32 years many years will it become 13 times itself?**</span>
* A. 40 years
* B. 44 years
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 48 years**</span>
* D. 52 years

> **ব্যাখ্যা:** সরল মুনাফায় (Simple Interest) প্রতি বছর আসলের (Principal $P$) ওপর সমান হারে সুদ যোগ হয়।
> * **ধাপ ১:** টাকা `32` বছরে নিজের `9` গুণ হয়। অর্থাৎ মোট সুদাসল = $9P$, যেখানে আসল $P$ এবং অর্জিত সুদ = $9P - P = 8P$।
> * **ধাপ ২:** $8P$ সুদ হতে সময় লাগে `32` বছর। তাহলে $1P$ (আসলের সমান) সুদ হতে সময় লাগবে = $\frac{32}{8} = 4$ বছর।
> * **ধাপ ৩:** টাকাকে `13` গুণ হতে হলে মোট সুদ হতে হবে $13P - P = 12P$।
> * **ধাপ ৪:** যেহেতু $1P$ সুদ হতে `4` বছর লাগে, তাই $12P$ সুদ হতে সময় লাগবে = `12 × 4 = 48` বছর।

<span style="color: #1D4ED8;">**Q78. If log x \= 2 and log y \= 3 then log (x²y) is:**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 7**</span>
* B. 8
* C. 10
* D. 12

> **ব্যাখ্যা:** লগারিদমের দুটি মৌলিক সূত্র ($\log(AB) = \log A + \log B$ এবং $\log(A^n) = n \log A$) ব্যবহার করে সহজেই মান বের করা যায়।
> * **ধাপ ১:** দেওয়া আছে `log x = 2` এবং `log y = 3`।
> * **ধাপ ২:** $\log(x^2 y) = \log(x^2) + \log(y)$।
> * **ধাপ ৩:** ঘাতকে সামনে এনে পাই: `2 log x + log y`।
> * **ধাপ ৪:** মান বসিয়ে পাই: `2(2) + 3 = 4 + 3 = 7`।

<span style="color: #1D4ED8;">**Q79. What is the smaller angle between the hour hand and the minute hand at 8:25?**</span>
* A. 97.5°
* B. 100°
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 102.5°**</span>
* D. 107.5°

> **ব্যাখ্যা:** ঘড়ির ঘণ্টা ও মিনিটের কাঁটার মধ্যকার কোণ বের করার সহজ সূত্র: $\theta = \left| 30H - \frac{11}{2}M \right|$ (যেখানে $H$ = ঘণ্টা এবং $M$ = মিনিট)।
> * **ধাপ ১:** এখানে সময় `8:25`, তাই $H = 8$ এবং $M = 25$।
> * **ধাপ ২:** সূত্রে মান বসিয়ে পাই: $\theta = \left| (30 \times 8) - (5.5 \times 25) \right|$।
> * **ধাপ ৩:** `30 × 8 = 240°` এবং `5.5 × 25 = 137.5°`।
> * **ধাপ ৪:** $\theta = |240 - 137.5| = 102.5^\circ$। (যেহেতু $102.5^\circ < 180^\circ$, তাই এটিই দুটি কাঁটার মধ্যকার ক্ষুদ্রতর কোণ।)

<span style="color: #1D4ED8;">**Q80. The ratio of milk to water in a mixture is 7:4. If 18 liters of water are added, the ratio becomes 7:10. The original quantity of milk was:**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 21 liters**</span>
* B. 28 liters
* C. 35 liters
* D. 42 liters

> **ব্যাখ্যা:** মিশ্রণে শুধু পানি যোগ করা হয়েছে, তাই দুধের পরিমাণ আগের মতোই স্থির থাকবে। অনুপাতের দুধের অংশ দুবারই `7` থাকায় হিসাব আরও সহজ!
> * **ধাপ ১:** শুরুতে `দুধ : পানি = 7 : 4` এবং ১৮ লিটার পানি যোগ করার পর `দুধ : পানি = 7 : 10`।
> * **ধাপ ২:** লক্ষ্য করুন, দুধের অনুপাত উভয় ক্ষেত্রেই `7` অংশ, কিন্তু পানির অনুপাত `4` অংশ থেকে বেড়ে `10` অংশ হয়েছে। অর্থাৎ পানি বেড়েছে `10 - 4 = 6` অংশ।
> * **ধাপ ৩:** প্রশ্নমতে, এই `6` অংশের মান = `18` লিটার। সুতরাং `1` অংশ = $\frac{18}{6} = 3$ লিটার।
> * **ধাপ ৪:** শুরুতে দুধ ছিল `7` অংশ = `7 × 3 = 21` লিটার।

<span style="color: #1D4ED8;">**Q81. A trawler on the Meghna River covers 72 km downstream in 4 hours and 48 km upstream in 6 hours. What is its speed in still water?**</span>
* A. 10 km/h
* B. 12 km/h
* C. 15 km/h
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 13 km/h**</span>

> **ব্যাখ্যা:** স্রোতের অনুকূলে (downstream) নৌকার বেগ = `স্থির পানিতে বেগ + স্রোতের বেগ`, এবং প্রতিকূলে (upstream) বেগ = `স্থির পানিতে বেগ - স্রোতের বেগ`।
> * **ধাপ ১ (অনুকূলে বেগ):** `72 km / 4 hours = 18 km/h`।
> * **ধাপ ২ (প্রতিকূলে বেগ):** `48 km / 6 hours = 8 km/h`।
> * **ধাপ ৩ (স্থির পানিতে বেগ):** $\frac{\text{অনুকূলে বেগ} + \text{প্রতিকূলে বেগ}}{2} = \frac{18 + 8}{2} = \frac{26}{2} = 13\text{ km/h}$।

<span style="color: #1D4ED8;">**Q82. Given that a + b \= 12 and a² + b² \= 74. Find the value of (a - b)² ?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 4**</span>
* B. 2
* C. 8
* D. 16

> **ব্যাখ্যা:** বীজগণিতের সূত্র $(a + b)^2 + (a - b)^2 = 2(a^2 + b^2)$ ব্যবহার করে সরাসরি উত্তর বের করা যায়।
> * **ধাপ ১:** দেওয়া আছে `a + b = 12` এবং `a² + b² = 74`।
> * **ধাপ ২:** সূত্রমতে, `(a - b)² = 2(a² + b²) - (a + b)²`।
> * **ধাপ ৩:** মান বসিয়ে পাই: `(a - b)² = 2(74) - (12)² = 148 - 144 = 4`।
> * *(বিকল্প পদ্ধতি: `2ab = (a+b)² - (a²+b²) = 144 - 74 = 70`, তাই `(a-b)² = a² + b² - 2ab = 74 - 70 = 4`।)*

<span style="color: #1D4ED8;">**Q83. Find the least positive number that leaves a remainder of 4 when divided by 5, 6, or 8 and is also a multiple of 11.**</span>
* A. 364
* B. 244
* C. 604
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 484**</span>

> **ব্যাখ্যা:** কোনো সংখ্যাকে `5, 6, 8` দিয়ে ভাগ করলে প্রতিবার `4` ভাগশেষ থাকে এবং সংখ্যাটি `11` দ্বারা নিঃশেষে বিভাজ্য।
> * **ধাপ ১ (ল.সা.গু. নির্ণয়):** `5, 6, 8`-এর ল.সা.গু. (LCM) = `120`।
> * **ধাপ ২ (সংখ্যাটির সাধারণ রূপ):** `5, 6, 8` দিয়ে ভাগ করলে `4` অবশিষ্ট থাকবে এমন সংখ্যাগুলো হলো `120k + 4` (যেখানে $k = 1, 2, 3...$)।
> * **ধাপ ৩ (`11` দিয়ে বিভাজ্যতা যাচাই):**
>   * $k = 1$ হলে `120(1) + 4 = 124` (`11` দিয়ে বিভাজ্য নয়)।
>   * $k = 2$ হলে `120(2) + 4 = 244` (`11` দিয়ে বিভাজ্য নয়)।
>   * $k = 3$ হলে `120(3) + 4 = 364` (`11` দিয়ে বিভাজ্য নয়)।
>   * $k = 4$ হলে `120(4) + 4 = 484`, যা `11 × 44 = 484` অর্থাৎ `11` দিয়ে নিঃশেষে বিভাজ্য!
> * **ফলাফল:** ক্ষুদ্রতম ধনাত্মক সংখ্যাটি হলো **484**।

<span style="color: #1D4ED8;">**Q84. A trader at New Market prices a saree 50% above its cost and then gives a 20% discount on that marked price. Find the profit percentage?**</span>
* A. 25%
* B. 10%
* C. 30%
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 20%**</span>

> **ব্যাখ্যা:** ধরি, শাড়িটির ক্রয়মূল্য (Cost Price) = `100` টাকা।
> * **ধাপ ১ (লিখিত মূল্য / Marked Price):** ক্রয়মূল্যের চেয়ে `50%` বেশি নির্ধারণ করায় লিখিত মূল্য = `100 + 50 = 150` টাকা।
> * **ধাপ ২ (ছাড় ও বিক্রয়মূল্য):** লিখিত মূল্যের ওপর `20%` ছাড় দিলে ছাড়ের পরিমাণ = $150 \times \frac{20}{100} = 30$ টাকা।
>   * অতএব বিক্রয়মূল্য = `150 - 30 = 120` টাকা।
> * **ধাপ ৩ (লাভের হার):** `100` টাকায় লাভ হয় `120 - 100 = 20` টাকা, অর্থাৎ **20%**।
> * *(শর্টকাট সূত্র: $+50 - 20 + \frac{(50)(-20)}{100} = 30 - 10 = +20\%$।)*

<span style="color: #1D4ED8;">**Q85. Mr. Hasan kept some money in a Bank for 2 years at 8% per annum. The compound interest, compounded annually, exceeds the simple interest by 192 taka. How much did he deposit?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 30,000 taka**</span>
* B. 25,000 taka
* C. 32,000 taka
* D. 28,000 taka

> **ব্যাখ্যা:** **2 বছরের** জন্য বার্ষিক চক্রবৃদ্ধি সুদ (CI) ও সরল সুদের (SI) পার্থক্য নির্ণয়ের সরাসরি সূত্র হলো: $\text{Difference} = P \times \left(\frac{r}{100}\right)^2$। *(এটি মূলত প্রথম বছরের সুদের ওপর দ্বিতীয় বছরে পাওয়া সুদ।)*
> * **ধাপ ১:** দেওয়া আছে, পার্থক্য = `192` টাকা, সুদের হার $r = 8\%$।
> * **ধাপ ২:** সূত্রে মান বসিয়ে পাই: $192 = P \times \left(\frac{8}{100}\right)^2$।
> * **ধাপ ৩:** $192 = P \times \frac{64}{10000}$।
> * **ধাপ ৪:** $P = \frac{192 \times 10000}{64} = 3 \times 10000 = 30,000$ টাকা।

<span style="color: #1D4ED8;">**Q86. Out of 50 students in a class, 32 passed in Bangla, 28 passed in English, and 6 failed in both. How many passed in both subjects?**</span>
* A. 14
* B. 18
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 16**</span>
* D. 20

> **ব্যাখ্যা:** ভেনচিত্র বা সেট তত্ত্বের সূত্র $n(A \cup B) = n(A) + n(B) - n(A \cap B)$ দিয়ে সমাধান করা যায়।
> * **ধাপ ১ (অন্তত একটি বিষয়ে পাস):** মোট শিক্ষার্থী `50` জন, উভয় বিষয়ে ফেল করেছে `6` জন। সুতরাং কমপক্ষে একটি বিষয়ে পাস করেছে = `50 - 6 = 44` জন।
> * **ধাপ ২ (উভয় বিষয়ে পাস):** বাংলায় পাস (`32`) + ইংরেজিতে পাস (`28`) = `60` জন (এখানে উভয় বিষয়ে পাস করা শিক্ষার্থীরা দুইবার গোনা হয়েছে)।
> * **ধাপ ৩:** অতএব, উভয় বিষয়ে পাস করেছে = `60 - 44 = 16` জন।

<span style="color: #1D4ED8;">**Q87. A job can be finished in 40 days by either 3 men or 5 boys. How long will 6 men and 10 boys take to finish it together?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 10 days**</span>
* B. 8 days
* C. 12 days
* D. 15 days

> **ব্যাখ্যা:** কাজের পরিমাণ সমান ধরে লোকসংখ্যা দ্বিগুণ হলে সময় অর্ধেক লাগে—এই যুক্তিতে সহজেই হিসাব করা যায়।
> * **ধাপ ১:** `3` জন পুরুষ কাজটি করে `40` দিনে ⇒ `6` জন পুরুষ (দ্বিগুণ লোক) কাজটি করবে $\frac{40}{2} = 20$ দিনে।
> * **ধাপ ২:** `5` জন বালক কাজটি করে `40` দিনে ⇒ `10` জন বালক (দ্বিগুণ লোক) কাজটি করবে $\frac{40}{2} = 20$ দিনে।
> * **ধাপ ৩:** এখন `6` জন পুরুষ ও `10` জন বালক একসাথে কাজ করলে, ১ দিনে মোট কাজের অংশ করবে = $\frac{1}{20} + \frac{1}{20} = \frac{2}{20} = \frac{1}{10}$ অংশ।
> * **ধাপ ৪:** অতএব সম্পূর্ণ কাজটি শেষ হতে সময় লাগবে **10 দিন**।

<span style="color: #1D4ED8;">**Q88. A father is three times as old as his son. After 12 years, he will be twice as old as his son. What is the son's present age?**</span>
* A. 10 years
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 12 years**</span>
* C. 14 years
* D. 16 years

> **ব্যাখ্যা:** ধরি, পুত্রের বর্তমান বয়স = $x$ বছর।
> * **ধাপ ১:** প্রশ্নমতে, পিতার বর্তমান বয়স পুত্রের ৩ গুণ, অর্থাৎ = $3x$ বছর।
> * **ধাপ ২:** `12` বছর পর পুত্রের বয়স হবে $(x + 12)$ এবং পিতার বয়স হবে $(3x + 12)$ বছর।
> * **ধাপ ৩:** শর্তানুযায়ী, `12` বছর পর পিতার বয়স পুত্রের বয়সের দ্বিগুণ হবে:
>   * $3x + 12 = 2(x + 12)$
>   * $\Rightarrow 3x + 12 = 2x + 24$
>   * $\Rightarrow 3x - 2x = 24 - 12 \Rightarrow x = 12$ বছর।
> * **ফলাফল:** পুত্রের বর্তমান বয়স **12 বছর** (এবং পিতার ৩৬ বছর; ১২ বছর পর ২৪ ও ৪৮ হবে)।

<span style="color: #1D4ED8;">**Q89. Find the missing number in the following sequence: 2, 6, 15, 31, 56, 92?**</span>
* A. 128
* B. 135
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 141**</span>
* D. 148

> **ব্যাখ্যা:** ধারাটির পরপর দুটি সংখ্যার পার্থক্য লক্ষ্য করলে একটি সুন্দর বর্গের (square) প্যাটার্ন পাওয়া যায়: `2, 6, 15, 31, 56, 92, ?`
> * **ধাপ ১ (পার্থক্য নির্ণয়):**
>   * `6 - 2 = 4` ($= 2^2$)
>   * `15 - 6 = 9` ($= 3^2$)
>   * `31 - 15 = 16` ($= 4^2$)
>   * `56 - 31 = 25` ($= 5^2$)
>   * `92 - 56 = 36` ($= 6^2$)
> * **ধাপ ২ (পরবর্তী সংখ্যা):** প্যাটার্ন অনুযায়ী পরের পার্থক্যটি হবে $7^2 = 49$।
> * **ধাপ ৩:** লুপ্ত সংখ্যাটি = `92 + 49 = 141`।

<span style="color: #1D4ED8;">**Q90. For which value of k does the equation x² - 6x + k \= 0 have two equal roots?**</span>
* A. 3
* B. 6
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 9**</span>
* D. 12

> **ব্যাখ্যা:** কোনো দ্বিঘাত সমীকরণ $ax^2 + bx + c = 0$-এর দুটি সমান মূল (two equal roots) থাকার শর্ত হলো এর নিশ্চায়ক (**Discriminant**) শূন্য হতে হবে, অর্থাৎ $b^2 - 4ac = 0$।
> * **ধাপ ১:** প্রদত্ত সমীকরণ $x^2 - 6x + k = 0$-কে আদর্শ রূপের সাথে তুলনা করে পাই: $a = 1$, $b = -6$, $c = k$।
> * **ধাপ ২:** শর্তমতে, $b^2 - 4ac = 0 \Rightarrow (-6)^2 - 4(1)(k) = 0$।
> * **ধাপ ৩:** $36 - 4k = 0 \Rightarrow 4k = 36 \Rightarrow k = \frac{36}{4} = 9$।
> * *(যাচাই: $x^2 - 6x + 9 = (x - 3)^2 = 0$, যার দুটি মূলই $3, 3$ অর্থাৎ সমান।)*

### General Knowledge — Bangladesh Affairs (6)

<span style="color: #1D4ED8;">**Q91. During the Liberation War in 1971, the Bangladesh Citizens' Committee (BCC) in the USA was established by-**</span>
* A. Fazle Hasan Abed
* B. Rehman Sobhan
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Abu Sayeed Chowdhury**</span>
* D. Dr. Muhammad Yunus

<span style="color: #1D4ED8;">**Q92. The first Bangladeshi to play 100 Tests is-**</span>
* A. Tamim Iqbal
* B. Shakib Al Hasan
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Mushfiqur Rahim**</span>
* D. Mahmudullah Riyad

<span style="color: #1D4ED8;">**Q93. The previous name of Bangladesh Bank was—**</span>
* A. Federal Bank of Pakistan
* B. Reserve Bank of Pakistan
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. State Bank of Pakistan**</span>
* D. National Bank of Pakistan

<span style="color: #1D4ED8;">**Q94. Tumbru Rohingya Camp of Bangladesh is located in —**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Cox's Bazar**</span>
* B. Rangamati
* C. Khagrachori
* D. Bandarban

<span style="color: #1D4ED8;">**Q95. Who serves as the Chairperson of Bangladesh's Executive Committee of the National Economic Council (ECNEC)?**</span>
* A. President
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Prime Minister**</span>
* C. Finance Minister
* D. Bangladesh Bank Governor

<span style="color: #1D4ED8;">**Q96. Which is the largest single source of revenue for the Government of Bangladesh?**</span>
* A. Land revenue
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Value Added Tax**</span>
* C. Export Duty
* D. Income Tax

### General Knowledge — International Affairs & Current Affairs (4)

<span style="color: #1D4ED8;">**Q97. Which one of the following policies was formulated by the European Union?**</span>
* A. The New Deal
* B. The Belt and Road Initia
* C. The Marshall Plan
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. The Green Deal**</span>

<span style="color: #1D4ED8;">**Q98. Which of the following is a Japanese multinational conglomerate investment company?**</span>
* A. Samsung
* B. Alibaba
* C. Oracle
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. SoftBank**</span>

<span style="color: #1D4ED8;">**Q99. Which country has no official capital city?**</span>
* A. Tuvalu
* B. The Marshall Island
* C. Monaco
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Nauru**</span>

<span style="color: #1D4ED8;">**Q100. The 2026 AFC Women's Asian Cup is being held in —**</span>
* A. Japan
* B. China
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Australia**</span>
* D. South Africa

---

## 2. ANE/ANSE-25109 (BSCS) - 16.10.2026 — 100 Questions

### Data Structures, Algorithms & Theory of Computation (5)

<span style="color: #1D4ED8;">**Q1. Which traversal of a binary search tree visits keys in ascending order?**</span>
* A. Preorder
* B. Postorder
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Inorder**</span>
* D. Level order

> **ব্যাখ্যা:** Binary Search Tree (BST)-এর নিয়ম অনুযায়ী প্রতিটি নোডের বাম সাবট্রিতে ছোট মান এবং ডান সাবট্রিতে বড় মান থাকে। তাই **Inorder traversal (Left → Root → Right)** অনুসরণ করলে BST-এর সব key **ছোট থেকে বড় (ascending order)** ক্রমে ভিজিট হয়।
> **উদাহরণ:** কোনো BST-তে যদি Root `20`, Left `10` এবং Right `30` হয়, তবে Inorder traversal করলে ফলাফল আসবে `10, 20, 30`।
> **অন্যান্য অপশনের কাজ:**
> * **Preorder (Root → Left → Right):** আগে রুট, তারপর বাম ও ডান সাবট্রি ভিজিট করে; ট্রি কপি করা বা prefix expression তৈরিতে ব্যবহৃত হয়।
> * **Postorder (Left → Right → Root):** সবার শেষে রুট ভিজিট করে; ট্রি ডিলিট করা বা postfix expression মূল্যায়নে ব্যবহৃত হয়।
> * **Level order:** Breadth-First পদ্ধতিতে ওপর থেকে নিচে প্রতিটি লেভেল ধরে বাম থেকে ডানে নোড ভিজিট করে।

<span style="color: #1D4ED8;">**Q2. An enterprise network experiences high jitter and packet drops on VoIP calls over a WAN link. Which Quality of Service (QoS) mechanism should be deployed so prioritize voice traffic into a strict priority queue?**</span>
* A. Weighted Random Early Detection (WRED)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Low Latency Queuing (LLQ)**</span>
* C. Class-Based Weighted Fair Queuing (CBWFQ) without priority
* D. Traffic Shaping with Leaky Bucket

> **ব্যাখ্যা:** VoIP কলের ক্ষেত্রে দেরি (latency) ও প্যাকেটের সময়ের হেরফের (jitter) কমাতে ভয়েস ট্রাফিককে অন্য সব সাধারণ ডেটার আগে পাঠাতে হয়। **Low Latency Queuing (LLQ)** মূলত CBWFQ-এর সাথে একটি **Strict Priority Queue (PQ)** যুক্ত করে, যার ফলে ভয়েস প্যাকেট আসামাত্রই অন্য কিউয়ের অপেক্ষা না করে সবার আগে WAN লিংক দিয়ে পাঠানো হয়।
> **উদাহরণ:** ব্যাংকের প্রধান কার্যালয় ও শাখা অফিসের মধ্যে একই WAN লিংকে বড় ফাইল ডাউনলোড ও IP ফোন কল চললে LLQ কনফিগার করে কলের অডিও কাটা বা jitter বন্ধ করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Weighted Random Early Detection (WRED (Weighted Random Early Detection)):** বাফার পুরোপুরি ভরে যাওয়ার আগেই তুলনামূলক কম গুরুত্বপূর্ণ প্যাকেট বেছে ড্রপ করে নেটওয়ার্ক জ্যাম (congestion) কমায়, কিন্তু ভয়েসকে strict priority দেয় না।
> * **CBWFQ (Class-Based Weighted Fair Queuing) without priority:** বিভিন্ন ক্লাসের জন্য ন্যূনতম ব্যান্ডউইথ বরাদ্দ দেয়, তবে রিয়েল-টাইম ট্রাফিকের জন্য আলাদা strict priority queue দেয় না।
> * **Traffic Shaping with Leaky Bucket:** অতিরিক্ত ট্রাফিক বাফার করে একটি নির্দিষ্ট হারে মসৃণভাবে পাঠায়, যা বাফারিংয়ের কারণে ভয়েস কলে অপ্রয়োজনীয় delay তৈরি করতে পারে।

<span style="color: #1D4ED8;">**Q3. Which switching technology breaks loops in Ethernet networks at Layer 2?**</span>
* A. Border Gateway Protocol (BGP)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Spanning Tree Protocol (STP)**</span>
* C. Open Shortest Path Find (OSPF)
* D. Virtual Local Area Network (VLAN)

> **ব্যাখ্যা:** ইথারনেট নেটওয়ার্কে রিডানড্যান্সির জন্য সুইচগুলোকে একাধিক পথে যুক্ত করলে Layer 2-তে লুপ (switching loop) তৈরি হয়ে broadcast storm হতে পারে। **Spanning Tree Protocol (STP)** (IEEE 802.1D) স্বয়ংক্রিয়ভাবে অপ্রয়োজনীয় বিকল্প পোর্টগুলোকে লজিক্যালি ব্লক করে **Layer 2 লুপ ভেঙে দেয়** এবং মূল পথটি নষ্ট হলে ব্লক করা পথটি চালু করে।
> **অন্যান্য অপশনের কাজ:**
> * **BGP (Border Gateway Protocol):** বিভিন্ন Autonomous System-এর মধ্যে ইন্টারনেট-স্কেল Layer 3 রাউটিং করে।
> * **OSPF (Open Shortest Path First):** একটি প্রতিষ্ঠানের ভেতরে Layer 3 লিংক-স্টেট রাউটিং করে।
> * **VLAN (Virtual Local Area Network):** একটি ফিজিক্যাল সুইচকে একাধিক লজিক্যাল ব্রডকাস্ট ডোমেইনে বিভক্ত করে, তবে সুইচিং লুপ আটকাতে STP (Spanning Tree Protocol)-ই প্রয়োজন হয়।

<span style="color: #1D4ED8;">**Q4. Which algorithm finds the shortest paths in a weighted graph with non-negative edge weights?**</span>
* A. BFS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Dijkstra**</span>
* C. DFS
* D. Prim

> **ব্যাখ্যা:** **Dijkstra's algorithm** হলো একটি greedy গ্রাফ অ্যালগরিদম, যা **অঋণাত্মক (non-negative) edge weight** যুক্ত weighted graph-এ একটি নির্দিষ্ট উৎস নোড থেকে বাকি সব নোডে যাওয়ার সবচেয়ে সংক্ষিপ্ত পথ (shortest path) নির্ণয় করে।
> **উদাহরণ:** OSPF নেটওয়ার্ক রাউটিং প্রোটোকল লিংকের cost-এর ওপর ভিত্তি করে সেরা রুট বের করতে Dijkstra অ্যালগরিদম ব্যবহার করে।
> **অন্যান্য অপশনের কাজ:**
> * **BFS (Breadth-First Search):** প্রতিটি ধাপের ওজন সমান বা unweighted গ্রাফে shortest path বের করে, কিন্তু ভিন্ন ভিন্ন ওজনের (weighted) গ্রাফে কাজ করে না।
> * **DFS (Depth-First Search):** একটি শাখার শেষ পর্যন্ত গভীরভাবে খুঁজে দেখে; এটি shortest path-এর নিশ্চয়তা দেয় না।
> * **Prim:** গ্রাফের সব নোডকে ন্যূনতম মোট খরচে যুক্ত করার জন্য Minimum Spanning Tree (MST (Minimum Spanning Tree)) তৈরি করে।

<span style="color: #1D4ED8;">**Q5. The outcome of Dijkstra's calculation is used to populate the**</span>
* A. Topology table
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Routing table**</span>
* C. Neighbor table
* D. Adjacency table

> **ব্যাখ্যা:** OSPF-এর মতো লিংক-স্টেট রাউটিং প্রোটোকল **Dijkstra's shortest path algorithm** চালিয়ে নেটওয়ার্কের প্রতিটি গন্তব্যের জন্য সবচেয়ে ভালো (কম cost-যুক্ত) পথ বের করে এবং সেই চূড়ান্ত ফলাফল দিয়েই রাউটারের **Routing table** পূরণ (populate) করে।
> **অন্যান্য অপশনের কাজ:**
> * **Topology table (বা LSDB):** নেটওয়ার্কের সব রাউটার ও লিংকের কাঁচা তথ্য জমা রাখে—এটি Dijkstra অ্যালগরিদমের **ইনপুট** হিসেবে কাজ করে, আউটপুট নয়।
> * **Neighbor table:** সরাসরি যুক্ত থাকা প্রতিবেশী রাউটারগুলোর তালিকা সংরক্ষণ করে।
> * **Adjacency table:** Cisco Express Forwarding (CEF)-এর জন্য পরবর্তী হপের Layer 2 (MAC (Media Access Control)) তথ্য সংরক্ষণ করে।

### Web Technologies & APIs (7)

<span style="color: #1D4ED8;">**Q6. Which REST constraint requires each request to contain the information needed to process it?**</span>
* A. Layered system
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Statelessness**</span>
* C. Code on demand
* D. Uniform interface

> **ব্যাখ্যা:** REST (Representational State Transfer) আর্কিটেকচারের **Statelessness** শর্ত অনুযায়ী ক্লায়েন্ট থেকে সার্ভারে পাঠানো প্রতিটি HTTP রিকোয়েস্টেই ওই রিকোয়েস্টটি প্রসেস করার জন্য **প্রয়োজনীয় সব তথ্য (যেমন authentication token, parameters)** থাকতে হবে। সার্ভার রিকোয়েস্টগুলোর মাঝখানে ক্লায়েন্টের কোনো সেশন অবস্থা মনে রাখে না।
> **উদাহরণ:** মোবাইল অ্যাপ থেকে প্রতিটি API কলে `Authorization: Bearer <JWT_token>` পাঠাতে হয়, যাতে সার্ভার আগের কলের তথ্য ছাড়াই প্রতিবার ব্যবহারকারীকে চিনে নিতে পারে।
> **অন্যান্য অপশনের কাজ:**
> * **Layered system:** ক্লায়েন্ট সরাসরি মূল সার্ভার নাকি মাঝের load balancer বা proxy-র সাথে কথা বলছে তা জানার প্রয়োজন হয় না।
> * **Code on demand:** একটি ঐচ্ছিক REST (Representational State Transfer) নিয়ম, যেখানে সার্ভার ক্লায়েন্টের কার্যকরী ক্ষমতা বাড়াতে এক্সিকিউটেবল কোড (যেমন JavaScript) পাঠাতে পারে।
> * **Uniform interface:** সব রিসোর্স অ্যাক্সেস করার জন্য নির্দিষ্ট URI (Uniform Resource Identifier) এবং `GET`, `POST`, `PUT`, `DELETE`-এর মতো স্ট্যান্ডার্ড ইন্টারফেস ব্যবহার করা।

<span style="color: #1D4ED8;">**Q7. What does API stand for?**</span>
* A. Application Process Interface
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Application Programming Interface**</span>
* C. Advanced Programming Integration
* D. Automated Program Integration

> **ব্যাখ্যা:** **API**-এর পূর্ণরূপ হলো **Application Programming Interface**। এটি এমন একটি নিয়মাবলি ও ইন্টারফেসের সেট, যার মাধ্যমে দুটি ভিন্ন সফটওয়্যার বা অ্যাপ্লিকেশন একে অপরের সাথে নিরাপদভাবে ডেটা ও সেবা আদান-প্রদান করতে পারে।
> **উদাহরণ:** কোনো ই-কমার্স ওয়েবসাইটে পেমেন্ট করার সময় পেমেন্ট গেটওয়ের সাথে যোগাযোগ করে লেনদেন সম্পন্ন করার জন্য ব্যাংকের পেমেন্ট API ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q8. What does a WebSocket connection support?**</span>
* A. One-way file storage
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Persistent two-way communication**</span>
* C. Static HTML only
* D. IP address allocation

> **ব্যাখ্যা:** **WebSocket** একটি একক TCP সংযোগের ওপর ভিত্তি করে ক্লায়েন্ট (ব্রাউজার) এবং সার্ভারের মধ্যে **স্থায়ী ও দ্বিমুখী (persistent two-way / full-duplex)** যোগাযোগ স্থাপন করে। সাধারণ HTTP-র মতো প্রতিবার ক্লায়েন্টকে রিকোয়েস্ট পাঠাতে হয় না; সার্ভারও নিজে থেকে রিয়েল-টাইমে ক্লায়েন্টে ডেটা পুশ করতে পারে।
> **উদাহরণ:** শেয়ার বাজারের লাইভ দর, রিয়েল-টাইম চ্যাট অ্যাপ বা লাইভ স্পোর্টস স্কোরবোর্ডে WebSocket ব্যবহার করা হয়।

<span style="color: #1D4ED8;">**Q9. Which technology supports remote procedure calls with strongly service contracts?**</span>
* A. CSS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. gRPC**</span>
* C. SMTP
* D. FTP

> **ব্যাখ্যা:** **gRPC** (Google Remote Procedure Call) হলো একটি আধুনিক ও উচ্চ-গতির RPC ফ্রেমওয়ার্ক (HTTP/2-এর ওপর চলে), যা **Protocol Buffers (`.proto` ফাইল)** ব্যবহার করে ক্লায়েন্ট ও সার্ভারের মধ্যে **strongly-typed service contracts** (অর্থাৎ কোন মেথডে কী ডেটা টাইপ যাবে ও ফিরবে তা কঠোরভাবে নির্ধারিত) অনুযায়ী রিমোট ফাংশন কল সমর্থন করে।
> **উদাহরণ:** দুটি অভ্যন্তরীণ মাইক্রোসার্ভিসের মধ্যে JSON-ভিত্তিক REST-এর চেয়ে দ্রুত ও টাইপ-নিরাপদ যোগাযোগের জন্য gRPC ব্যবহৃত হয়।
> **অন্যান্য অপশনের কাজ:**
> * **CSS (Cascading Style Sheets):** ওয়েবপেজের লেআউট, রঙ ও ডিজাইন সাজানোর স্টাইলশিট ভাষা।
> * **SMTP (Simple Mail Transfer Protocol):** ইমেইল পাঠানোর প্রোটোকল।
> * **FTP (File Transfer Protocol):** ফাইল আদান-প্রদানের প্রোটোকল।

<span style="color: #1D4ED8;">**Q10. Which server commonly serves web pages and acts as a reverse proxy?**</span>
* A. MySQL
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Nginx**</span>
* C. DHCP
* D. Redis

> **ব্যাখ্যা:** **Nginx** (উচ্চারণ "Engine-X") হলো একটি অত্যন্ত দ্রুতগতির ও জনপ্রিয় ওপেন-সোর্স **web server** যা সরাসরি স্ট্যাটিক ওয়েবপেজ পরিবেশন করে এবং একইসাথে **reverse proxy**, load balancer ও HTTP cache হিসেবেও ব্যাপকভাবে ব্যবহৃত হয়।
> **উদাহরণ:** বড় ব্যাংকিং পোর্টালের সামনে Nginx কে reverse proxy হিসেবে বসানো হয়—এটি ক্লায়েন্টের HTTPS রিকোয়েস্ট গ্রহণ করে ভেতরের অ্যাপ্লিকেশন সার্ভারগুলোতে নিরাপদে পাঠিয়ে দেয়।
> **অন্যান্য অপশনের কাজ:**
> * **MySQL:** একটি জনপ্রিয় ওপেন-সোর্স রিলেশনাল ডাটাবেস ম্যানেজমেন্ট সিস্টেম (RDBMS (Relational Database Management System))।
> * **DHCP (Dynamic Host Configuration Protocol):** ক্লায়েন্ট ডিভাইসগুলোকে স্বয়ংক্রিয়ভাবে IP (Internet Protocol) address বরাদ্দ দেওয়ার প্রোটোকল/সার্ভিস।
> * **Redis:** অত্যন্ত দ্রুতগতির in-memory key-value ডেটা স্টোর, যা সাধারণত ক্যাশিং ও সেশন স্টোরেজে ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q11. What does DOM stand for?**</span>
* A. Data Object Model
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Document Object Model**</span>
* C. Digital Object Model
* D. Document Operation Model

> **ব্যাখ্যা:** ওয়েব ডেভেলপমেন্টে **DOM**-এর পূর্ণরূপ হলো **Document Object Model**। ব্রাউজার যখন কোনো HTML বা XML ডকুমেন্ট লোড করে, তখন সেটিকে একটি গাছের মতো অবজেক্ট কাঠামোতে (tree of objects) সাজায়, যাতে JavaScript ব্যবহার করে ডাইনামিকভাবে ওয়েবপেজের কনটেন্ট, স্টাইল বা কাঠামো পরিবর্তন করা যায়।
> **উদাহরণ:** অনলাইন ফরমে ভুল পাসওয়ার্ড লিখলে পেজ রিলোড না হয়েই লাল রঙের যে error বার্তা ভেসে ওঠে, তা JavaScript-এর মাধ্যমে DOM পরিবর্তন করেই দেখানো হয়।

<span style="color: #1D4ED8;">**Q12. Which status code indicates that a request has been accept processing?**</span>
* A. 200
* B. 201
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 202**</span>
* D. 409

> **ব্যাখ্যা:** HTTP স্ট্যাটাস কোড **202 (Accepted)** নির্দেশ করে যে সার্ভার ক্লায়েন্টের রিকোয়েস্টটি **প্রসেসিংয়ের জন্য গ্রহণ করেছে**, তবে কাজটি এখনো পুরোপুরি শেষ হয়নি (সাধারণত ব্যাকগ্রাউন্ড বা asynchronous প্রসেসিংয়ের ক্ষেত্রে এটি ব্যবহৃত হয়)।
> **উদাহরণ:** ব্যাংকে একসাথে ১০,০০০ গ্রাহকের মাসিক স্টেটমেন্ট পিডিএফ তৈরির রিকোয়েস্ট দিলে সার্ভার তাৎক্ষণিক `202 Accepted` ফিরিয়ে দেয় এবং ব্যাকগ্রাউন্ডে কাজটি সম্পন্ন করে।
> **অন্যান্য অপশনের কাজ:**
> * **200 (OK):** রিকোয়েস্ট সফলভাবে সম্পন্ন হয়েছে এবং ফলাফল ফেরত দেওয়া হয়েছে।
> * **201 (Created):** রিকোয়েস্টের ফলে সার্ভারে সফলভাবে একটি নতুন রিসোর্স তৈরি হয়েছে।
> * **409 (Conflict):** সার্ভারের বর্তমান ডেটার অবস্থার সাথে রিকোয়েস্টের দ্বন্দ্ব তৈরি হয়েছে (যেমন আগে থেকেই থাকা ইমেইল দিয়ে আবার রেজিস্ট্রেশন চেষ্টা)।

### Computer Networks & Data Communication (26)

<span style="color: #1D4ED8;">**Q13. During a packet analysis using Wireshark, a sequence shows an ICMP packet with Type 3, Code 3. What does this message represent?**</span>
* A. Echo Request
* B. Echo Reply
* C. Time Exceeded: TIL expired in transit
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Destination Unreachable: Port Unreachable**</span>

> **ব্যাখ্যা:** ICMP (Internet Control Message Protocol) প্যাকেটে **Type 3** মানে হলো **Destination Unreachable** এবং **Code 3** মানে হলো **Port Unreachable**। যখন কোনো প্রেরক এমন একটি UDP পোর্টে ডেটা পাঠায় যেখানে কোনো অ্যাপ্লিকেশন বা সার্ভিস লিসেন করছে না, তখন গন্তব্য হোস্ট প্রেরকের কাছে `ICMP Type 3, Code 3` বার্তা পাঠিয়ে জানিয়ে দেয় যে পোর্টটি বন্ধ বা পাওয়া যাচ্ছে না।
> **উদাহরণ:** Wireshark-এ কোনো সার্ভারে বন্ধ থাকা UDP পোর্ট (যেমন 9999) টেস্ট করলে বা UDP-ভিত্তিক `traceroute` চালালে সার্ভার থেকে `Destination Unreachable (Port Unreachable)` উত্তর দেখা যায়।
> **অন্যান্য অপশনের কাজ:**
> * **Echo Request:** ICMP (Internet Control Message Protocol) Type 8, Code 0—কোনো হোস্ট সচল আছে কি না তা যাচাই করতে `ping` কমান্ডের মাধ্যমে পাঠানো হয়।
> * **Echo Reply:** ICMP (Internet Control Message Protocol) Type 0, Code 0—`Echo Request`-এর জবাবে গন্তব্য হোস্ট থেকে ফিরে আসা উত্তর।
> * **Time Exceeded: TTL (Time to Live) expired in transit:** ICMP (Internet Control Message Protocol) Type 11, Code 0—প্যাকেটের TTL (Time To Live) মান শূন্য হয়ে গেলে পথের রাউটার এটি পাঠায় (প্রশ্নপত্রে টাইপো হিসেবে `TIL` লেখা রয়েছে)।

<span style="color: #1D4ED8;">**Q14. Which protocol operates at the Application Layer to provide automatic dynamic IP address configuration to host devices?**</span>
* A. ARP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. DHCP**</span>
* C. ICMP
* D. IGMP

> **ব্যাখ্যা:** **DHCP (Dynamic Host Configuration Protocol)** হলো একটি Application Layer প্রোটোকল (UDP পোর্ট 67 ও 68 ব্যবহার করে), যা নেটওয়ার্কে যুক্ত হওয়া ডিভাইসগুলোকে স্বয়ংক্রিয়ভাবে (dynamically) IP address, subnet mask, default gateway এবং DNS সার্ভারের ঠিকানা বরাদ্দ দেয়।
> **উদাহরণ:** অফিসে বা ব্যাংকের ল্যাপটপ Wi-Fi-এ কানেক্ট করলে ম্যানুয়ালি IP না বসিয়েই কয়েক সেকেন্ডের মধ্যে যে IP address পায়, তা DHCP সার্ভার থেকেই আসে।
> **অন্যান্য অপশনের কাজ:**
> * **ARP (Address Resolution Protocol):** পরিচিত IP (Internet Protocol) address-এর বিপরীতে স্থানীয় নেটওয়ার্কে (LAN (Local Area Network)) ডিভাইসের MAC (Media Access Control) address খুঁজে বের করে।
> * **ICMP (Internet Control Message Protocol):** নেটওয়ার্কে ত্রুটি জানানো (error reporting) ও `ping`/`traceroute`-এর মতো ডায়াগনস্টিক কাজে ব্যবহৃত হয়।
> * **IGMP (Internet Group Management Protocol):** IPv4 (Internet Protocol version 4) নেটওয়ার্কে হোস্ট ও রাউটারের মধ্যে multicast group সদস্যপদ পরিচালনা করে।

<span style="color: #1D4ED8;">**Q15. Which network topology connects all nodes to a central device (such as a switch or hub), where a single cable failure affects only that node?**</span>
* A. Bus Topology
* B. Ring Topology
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Star Topology**</span>
* D. Mesh Topology

> **ব্যাখ্যা:** **Star Topology**-তে নেটওয়ার্কের প্রতিটি কম্পিউটার বা নোড আলাদা কেবলের মাধ্যমে একটি কেন্দ্রীয় ডিভাইসের (যেমন **Switch** বা **Hub**) সাথে যুক্ত থাকে। ফলে কোনো একটি নির্দিষ্ট কেবল নষ্ট হলে শুধু ওই একটি নোডের সংযোগ বিচ্ছিন্ন হয়, বাকি নেটওয়ার্ক সচল থাকে।
> **উদাহরণ:** আধুনিক অফিস বা ব্যাংকের ফ্লোরে প্রতিটি ডেস্কটপ পিসি আলাদা Cat6 কেবলের মাধ্যমে সার্ভার র‍্যাকে থাকা একটি সুইচের সাথে যুক্ত থাকে—এটিই Star Topology।
> **অন্যান্য অপশনের কাজ:**
> * **Bus Topology:** সব নোড একটি একক মূল backbone কেবলের সাথে যুক্ত থাকে; মূল কেবল নষ্ট হলে পুরো নেটওয়ার্ক অচল হয়ে পড়ে।
> * **Ring Topology:** প্রতিটি ডিভাইস বৃত্তাকারে তার পাশের দুটি ডিভাইসের সাথে যুক্ত থাকে; একমুখী রিংয়ে কোনো কেবল কাটলে পুরো রিংয়ের যোগাযোগ ব্যাহত হয়।
> * **Mesh Topology:** প্রতিটি ডিভাইস সরাসরি অন্য একাধিক বা সব ডিভাইসের সাথে যুক্ত থাকে; এতে ফল্ট টলারেন্স বেশি হলেও কেবল ও খরচ অনেক বেশি।

<span style="color: #1D4ED8;">**Q16. In telecommunications, what does BGP stand for?**</span>
* A. Basic Gateway Protocol
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Border Gateway Protocol**</span>
* C. Broadband Gateway Path
* D. Binary Grouping Protocol

> **ব্যাখ্যা:** টেলিযোগাযোগ ও ইন্টারনেট রাউটিংয়ে **BGP**-এর পূর্ণরূপ হলো **Border Gateway Protocol**। এটি একটি **Path-Vector** রাউটিং প্রোটোকল, যা ইন্টারনেটের বিভিন্ন Autonomous System (AS) বা বড় বড় ISP-গুলোর মধ্যে রাউটিং তথ্য আদান-প্রদান করে (TCP পোর্ট 179 ব্যবহার করে)।
> **উদাহরণ:** বাংলাদেশে একটি ব্যাংক বা ISP কীভাবে আন্তর্জাতিক সার্ভারের সাথে সবচেয়ে নির্ভরযোগ্য পথে যুক্ত হবে, তা BGP-র মাধ্যমেই নির্ধারিত হয়।

<span style="color: #1D4ED8;">**Q17. Which protocol is used by network management applications to query and collect monitoring data from routers, switches, and servers?**</span>
* A. SMTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SNMP**</span>
* C. NTP
* D. TFTP

> **ব্যাখ্যা:** **SNMP (Simple Network Management Protocol)** হলো নেটওয়ার্ক ম্যানেজমেন্ট অ্যাপ্লিকেশনগুলোর ব্যবহৃত স্ট্যান্ডার্ড প্রোটোকল, যার মাধ্যমে রাউটার, সুইচ, ফায়ারওয়াল ও সার্ভারের CPU ব্যবহার, ইন্টারফেস স্ট্যাটাস, ট্রাফিক ও তাপমাত্রা ইত্যাদি মনিটরিং তথ্য সংগ্রহ করা হয় (UDP পোর্ট 161 ও 162)।
> **উদাহরণ:** ব্যাংকে Zabbix, Nagios বা SolarWinds-এর মতো মনিটরিং টুল SNMP ব্যবহার করে ব্রাঞ্চের রাউটার ডাউন হলে সাথে সাথে অ্যালার্ট দেখায়।
> **অন্যান্য অপশনের কাজ:**
> * **SMTP (Simple Mail Transfer Protocol):** মেইল ক্লায়েন্ট থেকে সার্ভারে এবং এক মেইল সার্ভার থেকে অন্য মেইল সার্ভারে ইমেইল পাঠানোর প্রোটোকল।
> * **NTP (Network Time Protocol):** নেটওয়ার্কের সব সার্ভার ও ডিভাইসের ঘড়ির সময় সঠিকভাবে সিঙ্ক্রোনাইজ রাখে।
> * **TFTP (Trivial File Transfer Protocol):** কোনো লগইন বা authentication ছাড়াই সহজ ও ছোট ফাইল (যেমন রাউটার firmware বা boot image) ট্রান্সফারের হালকা প্রোটোকল।

<span style="color: #1D4ED8;">**Q18. What is the minimum segment length for a 1000BASE-T Ethernet connection using standard Category 6 (Cat6) twisted-pair copper cable?**</span>
* A. 50 meters
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 100 meters**</span>
* C. 185 meters
* D. 500 meters

> **ব্যাখ্যা:** প্রদত্ত প্রশ্নপত্রে `minimum segment length` লেখা থাকলেও, প্রকৃতপক্ষে IEEE 802.3ab (1000BASE-T) স্ট্যান্ডার্ড অনুযায়ী স্ট্যান্ডার্ড Cat5e/Cat6 টুইস্টেড-পেয়ার কপার কেবলের **সর্বোচ্চ (maximum) সেগমেন্ট দৈর্ঘ্য ১০০ মিটার (১০০m / ৩২৮ ফুট)**। এর বেশি দূরত্ব হলে সিগন্যাল দুর্বল (attenuation) হয়ে ডেটা প্যাকেট নষ্ট হতে পারে। তাই প্রশ্নের উত্তর হিসেবে **100 meters** সঠিক।
> **উদাহরণ:** অফিসের সার্ভার রুম থেকে কোনো ডেস্কটপ পিসির দূরত্ব ১০০ মিটারের বেশি হলে মাঝখানে একটি সুইচ বা ফাইবার অপটিক লিংক বসাতে হয়।

<span style="color: #1D4ED8;">**Q19. What is the fundamental difference between TCP and UDP headers in terms of header size and fields?**</span>
* A. TCP header is bytes, UDP header is 20 bytes.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. TCP header minimum size is 20 bytes; UDP header fixed size is 8 bytes.**</span>
* C. TCP header lacks port numbers, UDP header includes sequence numbers.
* D. Both TCP and UDP headers are fixed at 12 bytes with mandatory options.

> **ব্যাখ্যা:** **TCP** হলো নির্ভরযোগ্য (reliable) ও সংযোগ-ভিত্তিক প্রোটোকল; তাই এতে Sequence number, Acknowledgment number, Flags, Window size ইত্যাদি নিয়ন্ত্রণ তথ্য রাখতে **ন্যূনতম ২০ বাইট** হেডার লাগে (অপশনসহ সর্বোচ্চ ৬০ বাইট)। অন্যদিকে **UDP** হলো হালকা ও সংযোগহীন প্রোটোকল; এতে শুধু Source Port, Destination Port, Length এবং Checksum—এই ৪টি ২-বাইটের ফিল্ড থাকে, তাই এর হেডার সাইজ **নির্দিষ্ট ৮ বাইট**।
> **উদাহরণ:** অনলাইন ব্যাংকিংয়ে নির্ভুল ডেটা পাঠাতে ২০+ বাইটের TCP ব্যবহৃত হয়, আর দ্রুত DNS কুয়েরিতে মাত্র ৮ বাইটের UDP হেডার যথেষ্ট।

<span style="color: #1D4ED8;">**Q20. In an optical fiber communication link, if the input power to a 20 km, optical fiber is 10 mW and the fiber attenuation coefficient is 0.5 dB/km, what is the output optical power at the end of the link?**</span>
* A. 0.1mW
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 1.0 mW**</span>
* C. 2.5 mW
* D. 5.0 mW

> **ব্যাখ্যা:** অপটিক্যাল ফাইবারে দূরত্বের সাথে সিগন্যালের শক্তি কমে যাওয়াকে attenuation বলে। ধাপে ধাপে হিসাবটি নিচে দেওয়া হলো:
> * **ধাপ ১ (দেওয়া আছে):** ইনপুট পাওয়ার $P_{\text{in}} = 10\text{ mW}$, ফাইবারের দৈর্ঘ্য $L = 20\text{ km}$, এবং অ্যাটেনুয়েশন হার $\alpha = 0.5\text{ dB/km}$।
> * **ধাপ ২ (মোট লস নির্ণয়):** মোট অ্যাটেনুয়েশন $= 20\text{ km} \times 0.5\text{ dB/km} = 10\text{ dB}$।
> * **ধাপ ৩ (আউটপুট পাওয়ার নির্ণয়):** ডেসিবেল লসের সূত্র অনুযায়ী,
>   $\text{Loss (dB)} = 10 \log_{10}\left(\frac{P_{\text{in}}}{P_{\text{out}}}\right)$
>   $\Rightarrow 10 = 10 \log_{10}\left(\frac{10}{P_{\text{out}}}\right)$
>   $\Rightarrow \log_{10}\left(\frac{10}{P_{\text{out}}}\right) = 1 \Rightarrow \frac{10}{P_{\text{out}}} = 10^1 = 10$
>   $\Rightarrow P_{\text{out}} = \frac{10}{10} = 1.0\text{ mW}$।
> * **বিকল্প সহজ নিয়ম:** প্রতি $10\text{ dB}$ লসে পাওয়ার ১০ ভাগের ১ ভাগ হয়ে যায়; তাই $10\text{ mW}$ কমে $1.0\text{ mW}$ হবে।

<span style="color: #1D4ED8;">**Q21. Which routing algorithm is associated with RIP?**</span>
* A. Link-state
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Distance-vector**</span>
* C. Path-vector
* D. Flooding only

> **ব্যাখ্যা:** **RIP (Routing Information Protocol)** হলো একটি **Distance-vector** রাউটিং প্রোটোকল (Bellman-Ford অ্যালগরিদমের ওপর ভিত্তি করে চলে)। এতে রাউটারগুলো নিয়মিত (প্রতি ৩০ সেকেন্ডে) প্রতিবেশী রাউটারের সাথে পুরো রাউটিং টেবিল বিনিময় করে এবং পাথ নির্বাচনের মেট্রিক হিসেবে **Hop Count** (সর্বোচ্চ ১৫) ব্যবহার করে।
> **অন্যান্য অপশনের কাজ:**
> * **Link-state:** OSPF (Open Shortest Path First) বা IS-IS ব্যবহার করে, যেখানে প্রতিটি রাউটার পুরো নেটওয়ার্ক টপোলজির ম্যাপ তৈরি করে Dijkstra অ্যালগরিদম চালায়।
> * **Path-vector:** BGP (Border Gateway Protocol) ব্যবহার করে, যেখানে লুপ এড়াতে Autonomous System (AS) পথের তালিকা সংরক্ষণ করা হয়।
> * **Flooding only:** প্রাপ্ত প্যাকেট সব আউটগোয়িং লিংকে ছড়িয়ে দেয়; এটি নিজে কোনো পূর্ণাঙ্গ রাউটিং প্রোটোকল নয়।

<span style="color: #1D4ED8;">**Q22. What is the main purpose of ICMP-**</span>
* A. File transfer
* B. Hostname resolution
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Network error reporting and diagnostic messaging**</span>
* D. Dynamic IP address allocation

> **ব্যাখ্যা:** **ICMP (Internet Control Message Protocol)**-এর প্রধান কাজ হলো IP নেটওয়ার্কে **ত্রুটির তথ্য জানানো (error reporting)** এবং **নেটওয়ার্ক ডায়াগনস্টিক বার্তা** আদান-প্রদান করা (OSI Layer 3-তে কাজ করে)।
> **উদাহরণ:** কোনো গন্তব্য হোস্টে পৌঁছানো না গেলে রাউটার ICMP `Destination Unreachable` পাঠায়, আর নেটওয়ার্ক সংযোগ পরীক্ষা করতে ব্যবহৃত `ping` ও `traceroute` কমান্ডও ICMP ব্যবহার করে।

<span style="color: #1D4ED8;">**Q23. Which routing protocol uses link-state information?**</span>
* A. RIP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. OSPF**</span>
* C. ARP
* D. DHCP

> **ব্যাখ্যা:** **OSPF (Open Shortest Path First)** হলো একটি **Link-state** রাউটিং প্রোটোকল। এতে প্রতিটি রাউটার পুরো নেটওয়ার্কের লিংকগুলোর অবস্থা (link-state advertisement) সংগ্রহ করে একটি সম্পূর্ণ টপোলজি ম্যাপ তৈরি করে এবং **Dijkstra (SPF)** অ্যালগরিদমের মাধ্যমে ব্যান্ডউইথ-ভিত্তিক Cost হিসেব করে সেরা পথ বেছে নেয়।
> **অন্যান্য অপশনের কাজ:**
> * **RIP (Routing Information Protocol):** একটি **Distance-vector** রাউটিং প্রোটোকল, যা কেবল প্রতিবেশীর তথ্যের ওপর নির্ভর করে ও Hop Count মেট্রিক ব্যবহার করে।
> * **ARP (Address Resolution Protocol):** IP (Internet Protocol) address থেকে MAC (Media Access Control) address খুঁজে বের করে (রাউটিং প্রোটোকল নয়)।
> * **DHCP (Dynamic Host Configuration Protocol):** ডিভাইসগুলোকে স্বয়ংক্রিয়ভাবে IP (Internet Protocol) address বরাদ্দ দেয়।

<span style="color: #1D4ED8;">**Q24. Which technique reduces external electromagnetic interference in a cable?**</span>
* A. Compression
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Shielding**</span>
* C. Routing
* D. Multiplexing

> **ব্যাখ্যা:** **Shielding** পদ্ধতিতে কেবলের ভেতরের পরিবাহী তারগুলোর চারপাশে ধাতব ফয়েল বা ব্রেইডেড জাল (braided mesh) দিয়ে আবরণ দেওয়া হয়, যা বাইরের **electromagnetic interference (EMI)** ও radio-frequency interference (RFI) থেকে ভেতরের সিগন্যালকে রক্ষা করে।
> **উদাহরণ:** কারখানা বা ভারী বৈদ্যুতিক যন্ত্রপাতির কাছ দিয়ে নেটওয়ার্ক কেবল নিলে সাধারণ UTP কেবলের বদলে **STP (Shielded Twisted Pair)** কেবল ব্যবহার করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Compression:** ডেটার আকার সংকুচিত করে কম জায়গা বা ব্যান্ডউইথে পাঠানোর কৌশল।
> * **Routing:** নেটওয়ার্কে এক ডিভাইস থেকে অন্য ডিভাইসে প্যাকেট পাঠানোর পথ নির্ধারণ করা।
> * **Multiplexing:** একটি মাত্র ফিজিক্যাল মাধ্যম বা চ্যানেলের ভেতর দিয়ে একসাথে একাধিক সিগন্যাল পাঠানো।

<span style="color: #1D4ED8;">**Q25. Which device supplies power and data through a single Ethernet cable?**</span>
* A. UPS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. PoE switch**</span>
* C. Modem only
* D. Patch panel

> **ব্যাখ্যা:** **PoE (Power over Ethernet) switch** একটিমাত্র স্ট্যান্ডার্ড ইথারনেট কেবলের (যেমন Cat5e/Cat6) মাধ্যমে একসাথে **নেটওয়ার্ক ডেটা এবং বৈদ্যুতিক পাওয়ার (DC power)** উভয়ই সরবরাহ করে। ফলে দূরবর্তী ডিভাইসগুলোর জন্য আলাদা পাওয়ার সকেটের প্রয়োজন হয় না।
> **উদাহরণ:** অফিসের সিলিংয়ে লাগানো Wi-Fi Access Point, দেয়ালের IP CCTV ক্যামেরা বা ডেস্কে থাকা VoIP ফোন একটিমাত্র কেবলে PoE switch থেকে বিদ্যুৎ ও নেটওয়ার্ক পায়।
> **অন্যান্য অপশনের কাজ:**
> * **UPS (Uninterruptible Power Supply):** মেইন বিদ্যুৎ চলে গেলে ব্যাটারির মাধ্যমে তাৎক্ষণিক ব্যাকআপ পাওয়ার দেয়, ডেটা সরবরাহ করে না।
> * **Modem:** ডিজিটাল ও অ্যানালগ সিগন্যাল রূপান্তর করে ইন্টারনেট সংযোগ দেয়।
> * **Patch panel:** র‍্যাকের ভেতরে অনেকগুলো নেটওয়ার্ক কেবল সুন্দরভাবে টার্মিনেট ও অর্গানাইজ করার প্যাসিভ ডিভাইস—এটি নিজে পাওয়ার দেয় না।

<span style="color: #1D4ED8;">**Q26. Why are Ethernet pairs twisted?**</span>
* A. Reduce cable weight
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Reduce interference and crosstalk**</span>
* C. Increase voltage
* D. Store signals

> **ব্যাখ্যা:** ইথারনেট কেবলের (যেমন UTP/STP) দুটি তারকে একে অপরের সাথে পেঁচিয়ে (**twisted**) রাখা হয় মূলত **বাইরের ইলেকট্রোম্যাগনেটিক ইন্টারফেয়ারেন্স (EMI) এবং পাশাপাশি থাকা তারগুলোর মধ্যকার Crosstalk (এক তারের সিগন্যাল অন্য তারে প্রভাব ফেলা) কমানোর জন্য**। পেঁচানো থাকলে দুই তারে সমান বিপরীতমুখী নয়েজ তৈরি হয়ে তা পরস্পরকে বাতিল (cancel out) করে দেয়।
> **উদাহরণ:** Cat6 কেবলের ভেতরে থাকা ৪ জোড়া তার আলাদা আলাদা হারে পেঁচানো থাকে যাতে ১ Gbps বা ১০ Gbps গতিতেও সিগন্যালে গোলমাল না হয়।

<span style="color: #1D4ED8;">**Q27. The client in socket programming must know which information?**</span>
* A. IP address of Server
* B. Port number
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Both IP address of Server & Port number**</span>
* D. Only its own IP address

> **ব্যাখ্যা:** নেটওয়ার্ক সকেট প্রোগ্রামিংয়ে একটি ক্লায়েন্ট কোনো নির্দিষ্ট সার্ভারে সংযোগ স্থাপন করতে চাইলে তাকে অবশ্যই দুটি তথ্য জানতে হয়:
> 1. **সার্ভারের IP address** (কোন মেশিন বা সার্ভারে যেতে হবে তা চেনার জন্য), এবং
> 2. **Port number** (ওই সার্ভারে চলমান কোন নির্দিষ্ট অ্যাপ্লিকেশন বা সার্ভিসের সাথে যুক্ত হতে হবে তা চেনার জন্য)।
> **উদাহরণ:** ওয়েব সার্ভারের IP `192.168.1.10` এবং HTTP সার্ভিসের পোর্ট `80` জানা থাকলেই ক্লায়েন্ট সঠিক সকেটে কানেক্ট করতে পারে।

<span style="color: #1D4ED8;">**Q28. What is the default subnet mask for a Class B IPv4 network?**</span>
* A. 255.0.0.0
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 255.255.0.0**</span>
* C. 255.255.255.0
* D. 255.255.255.240

> **ব্যাখ্যা:** IPv4 ক্লাসফুল অ্যাড্রেসিংয়ে **Class B** নেটওয়ার্কের প্রথম অক্টেট `128–191` পর্যন্ত হয়ে থাকে, যেখানে প্রথম **১৬ বিট (২ অক্টেট)** নেটওয়ার্ক অংশ এবং শেষ **১৬ বিট** হোস্ট অংশ। তাই এর ডিফল্ট সাবনেট মাস্ক হলো **`255.255.0.0`** (CIDR নোটেশনে `/16`)।
> **অন্যান্য অপশনের কাজ:**
> * **`255.0.0.0` (`/8`):** Class A নেটওয়ার্কের ডিফল্ট সাবনেট মাস্ক।
> * **`255.255.255.0` (`/24`):** Class C নেটওয়ার্কের ডিফল্ট সাবনেট মাস্ক।
> * **`255.255.255.240` (`/28`):** সাবনেটিংয়ের মাধ্যমে তৈরি একটি ছোট সাবনেট মাস্ক (১৪টি usable হোস্টের জন্য)।

<span style="color: #1D4ED8;">**Q29. What is the maximum number of unable host addresses in in IPv4 subnet with a mask of /27?**</span>
* A. 14
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 30**</span>
* C. 32
* D. 62

> **ব্যাখ্যা:** প্রশ্নে `unable` মূলত টাইপো—সঠিক শব্দটি হবে **usable**। `/27` সাবনেট মাস্কে ব্যবহারযোগ্য হোস্ট সংখ্যা ধাপে ধাপে নির্ণয় করা হলো:
> * **ধাপ ১ (হোস্ট বিট নির্ণয়):** একটি IPv4 ঠিকানা মোট $32$ বিটের হয়। এখানে নেটওয়ার্ক বিট $= 27$, তাই হোস্ট বিট $h = 32 - 27 = 5$ বিট।
> * **ধাপ ২ (মোট IP নির্ণয়):** $5$ বিট দিয়ে মোট IP পাওয়া যায় $= 2^5 = 32$টি।
> * **ধাপ ৩ (Usable Host নির্ণয়):** প্রতি সাবনেটের প্রথম ঠিকানা (Network Address) এবং শেষ ঠিকানা (Broadcast Address) কোনো হোস্টকে দেওয়া যায় না। তাই,
>   $$\text{Usable Hosts} = 2^5 - 2 = 32 - 2 = 30\text{টি}$$

<span style="color: #1D4ED8;">**Q30. If a channel has a bandwidth of 3 MHz and a Signal-to-Noise Ratio (SNR) of 31 (or approximately 15 dB), what is the theoretical maximum channel capacity according to Shannon's Capacity Theorem?**</span>
* A. 3 Mbps
* B. 12 Mbps
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 15 Mbps**</span>
* D. 30 Mbps

> **ব্যাখ্যা:** নয়েজযুক্ত চ্যানেলে সর্বোচ্চ ডেটা পাঠানোর তাত্ত্বিক ক্ষমতা নির্ণয়ে **Shannon's Capacity Theorem** ব্যবহৃত হয়। ধাপে ধাপে সমাধান:
> * **ধাপ ১ (সূত্র):** $C = B \log_2(1 + \text{SNR})$, যেখানে $B$ হলো ব্যান্ডউইথ (Hz) এবং $\text{SNR}$ হলো অনুপাত মান (dB নয়)।
> * **ধাপ ২ (প্রদত্ত মান):** $B = 3\text{ MHz} = 3 \times 10^6\text{ Hz}$ এবং $\text{SNR} = 31$।
> * **ধাপ ৩ (গণনা):**
>   $$C = 3\text{ MHz} \times \log_2(1 + 31) = 3\text{ MHz} \times \log_2(32)$$
>   যেহেতু $32 = 2^5$, তাই $\log_2(32) = 5$।
>   $$\Rightarrow C = 3 \times 5 = 15\text{ Mbps}$$

<span style="color: #1D4ED8;">**Q31. You need to subnet the 10.1.0.0/16 network into small subnets that can support at least 5 host interfaces per point-to-point link or small segment with minimal wasted IP addresses. Which subnet mask offers the maximum efficiency?**</span>
* A. /28
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. /29**</span>
* C. /30
* D. /31

> **ব্যাখ্যা:** প্রতিটি সাবনেটে অন্তত **৫টি usable host interface** সাপোর্ট করবে এবং সর্বনিম্ন IP অপচয় হবে—এমন সাবনেট মাস্ক ধাপে ধাপে বের করা হলো:
> * **ধাপ ১ (হোস্টের শর্ত):** হোস্ট বিট $h$ হলে, $2^h - 2 \ge 5 \Rightarrow 2^h \ge 7$।
> * **ধাপ ২ (হোস্ট বিট পরীক্ষা):**
>   * $h = 2$ (`/30`) নিলে পাওয়া যায় $2^2 - 2 = 2$টি হোস্ট (৫টির জন্য অপর্যাপ্ত)।
>   * $h = 3$ (`/29`) নিলে পাওয়া যায় $2^3 - 2 = 8 - 2 = 6$টি usable হোস্ট, যা অন্তত ৫টি হোস্টের চাহিদা পূরণ করে এবং অপচয়ও সবচেয়ে কম (মাত্র ১টি অতিরিক্ত IP)।
>   * $h = 4$ (`/28`) নিলে ১৪টি হোস্ট পাওয়া যায়, কিন্তু ৯টি IP অযথা নষ্ট হয়।
> * **ধাপ ৩ (Prefix নির্ণয়):** প্রিফিক্স $= 32 - 3 = \mathbf{/29}$ (`255.255.255.248`)। (আর `/31` কেবল ২-পয়েন্ট লিংকে ব্যবহৃত হয়।)

<span style="color: #1D4ED8;">**Q32. An administrator executes a packet capture using Wireshark and notices TCP flags set to SYN followed by SYN-ACK, but the client repeatedly sends RST instead of ACK. What condition does this pattern most strongly indicate?**</span>
* A. Normal 3-way TCP handshake completion
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Port scanning or host discovery activity**</span>
* C. DNS cache poisoning attack
* D. Maximum Transmission Unit (MTU) path discovery

> **ব্যাখ্যা:** সাধারণ TCP 3-way handshake-এ ক্লায়েন্ট `SYN` পাঠায়, সার্ভার `SYN-ACK` দেয় এবং ক্লায়েন্ট `ACK` পাঠিয়ে সংযোগ সম্পন্ন করে। কিন্তু ক্লায়েন্ট `SYN-ACK` পাওয়ার পর `ACK` না পাঠিয়ে বারবার **`RST` (Reset)** পাঠিয়ে সংযোগ বিচ্ছিন্ন করলে বুঝতে হবে কেউ **Half-open (SYN stealth) Port Scan বা Host Discovery** চালাচ্ছে (যেমন `nmap -sS`)।
> **উদাহরণ:** আক্রমণকারী সার্ভারের কোন কোন পোর্ট খোলা আছে তা জানার জন্য `SYN` পাঠায়; `SYN-ACK` এলেই বুঝে যায় পোর্টটি খোলা, আর অ্যাপ্লিকেশন লগে ধরা না পড়তে সংযোগ সম্পূর্ণ না করে `RST` পাঠিয়ে কেটে দেয়।

<span style="color: #1D4ED8;">**Q33. Which layer of the TCP/IP model corresponds to the combined Data Link and Physical layers of the OSI model?**</span>
* A. Internet Layer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Network Access Layer**</span>
* C. Transport Layer
* D. Application Layer

> **ব্যাখ্যা:** **TCP/IP মডেলের (৪-স্তরের) Network Access Layer** (যাকে Link Layer বা Network Interface Layer-ও বলা হয়) ৭-স্তরের OSI মডেলের নিচের দুটি স্তর—**Physical Layer (Layer 1) ও Data Link Layer (Layer 2)**-এর সম্মিলিত কাজ সম্পন্ন করে।
> **অন্যান্য অপশনের কাজ:**
> * **Internet Layer:** OSI (Open Systems Interconnection) মডেলের **Network Layer (Layer 3)**-এর সমতুল্য (IP (Internet Protocol) ও রাউটিং)।
> * **Transport Layer:** OSI (Open Systems Interconnection) মডেলের **Transport Layer (Layer 4)**-এর সমতুল্য (TCP/UDP (Transmission Control Protocol / User Datagram Protocol))।
> * **Application Layer:** OSI (Open Systems Interconnection) মডেলের ওপরের তিনটি স্তর—**Session, Presentation ও Application Layer**-এর সমন্বিত রূপ।

<span style="color: #1D4ED8;">**Q34. What is the standard port number used by Secure Shell (SSH) for encrypted remote access?**</span>
* A. Port 20
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Port 22**</span>
* C. Port 25
* D. Port 443

> **ব্যাখ্যা:** **SSH (Secure Shell)** এনক্রিপ্টেড রিমোট লগইন ও কমান্ড চালানোর জন্য স্ট্যান্ডার্ড **TCP Port 22** ব্যবহার করে।
> **অন্যান্য অপশনের কাজ:**
> * **Port 20:** FTP (File Transfer Protocol)-এর **Data** ট্রান্সফার পোর্ট (আর পোর্ট ২১ কন্ট্রোল পোর্ট)।
> * **Port 25:** **SMTP (Simple Mail Transfer Protocol)** প্রোটোকলের মাধ্যমে মেইল সার্ভারগুলোর মধ্যে ইমেইল আদান-প্রদানের পোর্ট।
> * **Port 443:** **HTTPS** (HTTP (HyperText Transfer Protocol) over TLS/SSL)-এর মাধ্যমে সুরক্ষিত ওয়েব ব্রাউজিংয়ের পোর্ট।

<span style="color: #1D4ED8;">**Q35. Which IPv6 address type is equivalent to the IPv4 private addresses defined in RFC 1918?**</span>
* A. Global Unicast (2000::/3)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Unique Local (FC00::/7)**</span>
* C. Link-Local (FE80::/10)
* D. Multicast (FF00::/8)

> **ব্যাখ্যা:** IPv4-এ যেমন অভ্যন্তরীণ প্রাইভেট নেটওয়ার্কের জন্য RFC 1918 প্রাইভেট IP (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) রয়েছে, তেমনি IPv6-এ তার সমতুল্য ঠিকানা হলো **Unique Local Address (ULA) — `FC00::/7`** (বাস্তবে সাধারণত `FD00::/8` ব্লক ব্যবহৃত হয়), যা প্রতিষ্ঠানের অভ্যন্তরীণ রাউটিংয়ের জন্য ব্যবহার করা যায় কিন্তু পাবলিক ইন্টারনেটে রাউট হয় না।
> **অন্যান্য অপশনের কাজ:**
> * **Global Unicast (`2000::/3`):** ইন্টারনেটে রাউটেবল পাবলিক IPv6 (Internet Protocol version 6) ঠিকানা (IPv4 (Internet Protocol version 4) পাবলিক IP (Internet Protocol)-র মতো)।
> * **Link-Local (`FE80::/10`):** কেবল একই ফিজিক্যাল/লোকাল লিংকের মধ্যে স্বয়ংক্রিয়ভাবে যোগাযোগের জন্য ব্যবহৃত হয়; রাউটার এটি ফরওয়ার্ড করে না।
> * **Multicast (`FF00::/8`):** একসাথে নির্দিষ্ট একদল ডিভাইসে ডেটা পাঠানোর ঠিকানা (IPv6 (Internet Protocol version 6)-এ Broadcast নেই, তার বদলে Multicast ব্যবহৃত হয়)।

<span style="color: #1D4ED8;">**Q36. An engineer needs to configure an access list (ACL) to block standard web traffic (HTTP) targeting a specific web server host at 172.16.1.50. Which statement represents a valid extended ACL rule syntax?**</span>
* A. access-list 10 deny host 172.16.1.50 eq 80
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. access-list 101 deny tcp any host 172.16.1.50 eq 80**</span>
* C. access-list 101 block http host 172.16.1.50
* D. access-list 10 deny tcp host 172.16.1.50 any port 80

> **ব্যাখ্যা:** Cisco IOS-এ নির্দিষ্ট প্রোটোকল (`tcp`) এবং নির্দিষ্ট ডেস্টিনেশন পোর্ট (`eq 80` অর্থাৎ HTTP) ফিল্টার করতে হলে **Extended ACL** (নম্বর **১০০ থেকে ১৯৯** বা ২০০০–২৬৯৯) ব্যবহার করতে হয়। এর সঠিক সিনট্যাক্স হলো:
> `access-list 101 deny tcp any host 172.16.1.50 eq 80`
> অর্থাৎ যেকোনো উৎস (`any`) থেকে `172.16.1.50` হোস্টের TCP পোর্ট `80`-তে আসা HTTP ট্রাফিক ব্লক (deny) করবে।
> **অন্যান্য অপশন কেন ভুল:**
> * অপশন **A** ও **D**-তে ACL নম্বর **`10`** দেওয়া আছে, যা **Standard ACL** (১–৯৯)—এতে `tcp` বা `eq 80` পোর্ট ফিল্টার করা যায় না।
> * অপশন **C**-তে `block http` কোনো বৈধ Cisco ACL সিনট্যাক্স নয়।

<span style="color: #1D4ED8;">**Q37. An analog speech signal has a maximum frequency component of 3.4 kHz. If the signal is sampled at 8 kHz and quantized using 8 bits per ample, what is the resulting PCM bit rate?**</span>
* A. 27.2 kbps
* B. 56.0 kbps
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 64.0 kbps**</span>
* D. 128.0 kbps

> **ব্যাখ্যা:** অ্যানালগ ভয়েস সিগন্যালকে PCM (Pulse Code Modulation) পদ্ধতিতে ডিজিটাল বিট স্ট্রিমে রূপান্তর করলে মোট বিট রেট নির্ণয়ের সূত্রটি হলো:
> $$\text{PCM Bit Rate} = \text{Sampling Rate } (f_s) \times \text{Bits per Sample } (n)$$
> * **ধাপ ১ (প্রদত্ত মান):** স্যাম্পলিং রেট $f_s = 8\text{ kHz} = 8,000\text{ samples/sec}$ (যা Nyquist হার $2 \times 3.4 = 6.8\text{ kHz}$-এর চেয়ে বেশি, ফলে aliasing হবে না) এবং প্রতি স্যাম্পলে বিট $n = 8\text{ bits/sample}$ (প্রশ্নপত্রে `sample`-এর জায়গায় টাইপো হিসেবে `ample` লেখা রয়েছে)।
> * **ধাপ ২ (গুণফল):**
>   $$\text{Bit Rate} = 8,000 \times 8 = 64,000\text{ bps} = 64.0\text{ kbps}$$
> * **বাস্তব উদাহরণ:** টেলিফোনি সিস্টেমের স্ট্যান্ডার্ড G.711 ভয়েস চ্যানেল ঠিক এই `64 kbps` গতিতেই কাজ করে।

<span style="color: #1D4ED8;">**Q38. A network administrator splits the network 172.16.0.0/24 into subnets of /28 how many total subnets are created, and how many usable host?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Total subnets: 16, Usable hosts per subnet: 14**</span>
* B. Total subnets: 32, Usable hosts per subnet: 30
* C. Total subnets: 8, Usable hosts per subnet: 6
* D. Total subnets: 64, Usable hosts per subnet: 62

> **ব্যাখ্যা:** `172.16.0.0/24` নেটওয়ার্কটিকে `/28` সাবনেটে বিভক্ত করলে মোট সাবনেট ও usable হোস্ট সংখ্যা ধাপে ধাপে নির্ণয় করা হলো:
> * **ধাপ ১ (ধার করা সাবনেট বিট):** মূল মাস্ক `/24`, নতুন মাস্ক `/28`। সুতরাং সাবনেটিংয়ের জন্য ধার করা বিট $s = 28 - 24 = 4$ বিট।
> * **ধাপ ২ (মোট সাবনেট):** $\text{Total Subnets} = 2^s = 2^4 = 16\text{টি}$।
> * **ধাপ ৩ (অবশিষ্ট হোস্ট বিট):** $h = 32 - 28 = 4$ বিট।
> * **ধাপ ৪ (প্রতি সাবনেটে Usable হোস্ট):** $\text{Usable Hosts} = 2^h - 2 = 2^4 - 2 = 16 - 2 = 14\text{টি}$ (Network ও Broadcast ঠিকানা বাদ দিয়ে)।
> * সুতরাং সঠিক উত্তর: **Total subnets: 16, Usable hosts per subnet: 14**।

### Database Management Systems (DBMS & SQL) (3)

<span style="color: #1D4ED8;">**Q39. Which normal form eliminates partial dependency on a candidate key?**</span>
* A. 1NF
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 2NF**</span>
* C. 3NF
* D. BCNF

> **ব্যাখ্যা:** ডাটাবেস নরমালাইজেশনে **2NF (Second Normal Form)**-এর প্রধান শর্ত হলো টেবিলটি 1NF হতে হবে এবং কোনো non-key অ্যাট্রিবিউটে যেন কম্পোজিট ক্যান্ডিডেট কি-এর (composite candidate key) কেবল একটি অংশের ওপর নির্ভরতা অর্থাৎ **partial dependency** না থাকে।
> **উদাহরণ:** `(Student_ID, Course_ID)` কম্পোজিট প্রাইমারি কি হলে, `Student_Name` যদি শুধু `Student_ID`-এর ওপর নির্ভর করে (`Course_ID`-এর ওপর নয়), তবে সেটি partial dependency। টেবিলটি ভেঙে আলাদা `Students` টেবিলে নিলেই তা 2NF হয়।
> **অন্যান্য অপশনের কাজ:**
> * **1NF:** প্রতিটি সেলে অ্যাটমিক (একক ও অবিভাজ্য) মান নিশ্চিত করে এবং repeating group দূর করে।
> * **3NF:** **Transitive dependency** দূর করে (অর্থাৎ একটি non-key কলাম যেন অন্য non-key কলামের ওপর নির্ভর না করে)।
> * **BCNF (Boyce-Codd Normal Form):** 3NF-এর চেয়েও কঠোর রূপ, যেখানে প্রতিটি কার্যকর নির্ভরতার (functional dependency) বাম পাশের determinant অবশ্যই একটি **superkey** হতে হয়।

<span style="color: #1D4ED8;">**Q40. The two phase locking protocol consists of ___**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. growing & shrinking phase**</span>
* B. shrinking & creation phase
* C. creation & growing phase
* D. destruction & creation phase

> **ব্যাখ্যা:** ডাটাবেস কনকারেন্সি কন্ট্রোলে **Two-Phase Locking (2PL)** প্রোটোকল সিরিয়ালাইজেবিলিটি (serializability) নিশ্চিত করতে দুটি ধাপে কাজ করে:
> 1. **Growing phase:** এই ধাপে ট্রানজ্যাকশন নতুন লক (lock) সংগ্রহ করতে পারে, কিন্তু কোনো লক ছাড়তে (release) পারে না।
> 2. **Shrinking phase:** এই ধাপে ট্রানজ্যাকশন সংগৃহীত লকগুলো ছাড়তে পারে, কিন্তু আর কোনো নতুন লক নিতে পারে না।
> **উদাহরণ:** ব্যাংকের ফান্ড ট্রান্সফারের সময় দুই অ্যাকাউন্টের ওপর লক নেওয়া হলো growing phase, আর আপডেট শেষে লকগুলো ছেড়ে দেওয়া হলো shrinking phase।

<span style="color: #1D4ED8;">**Q41. Which property of ACID guarantees that a transaction's changes committed completely or rolled back?**</span>
* A. Consistency
* B. Isolation
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Atomicity**</span>
* D. Durability

> **ব্যাখ্যা:** ডাটাবেস ট্রানজ্যাকশনের ACID বৈশিষ্ট্যের মধ্যে **Atomicity** ("All or Nothing" নীতি) নিশ্চিত করে যে একটি ট্রানজ্যাকশনের ভেতরের সব কাজ হয় **সম্পূর্ণভাবে সম্পন্ন (commit)** হবে, নতুবা কোনো একটি অংশ ব্যর্থ হলে পুরো ট্রানজ্যাকশনটি **বাতিল হয়ে আগের অবস্থায় ফিরে (roll back)** যাবে।
> **উদাহরণ:** একজন গ্রাহক ১০,০০০ টাকা ট্রান্সফার করলে তাঁর অ্যাকাউন্ট থেকে টাকা কাটা যাওয়ার পর যদি প্রাপকের অ্যাকাউন্টে যোগ হওয়ার আগে সার্ভার ক্র্যাশ করে, তবে Atomicity-র কারণে কাটা টাকাও ফেরত চলে আসবে—আংশিক লেনদেন হবে না।
> **অন্যান্য অপশনের কাজ:**
> * **Consistency:** ট্রানজ্যাকশনের আগে ও পরে ডাটাবেস সব নিয়মকানুন ও ডেটা-ইন্টিগ্রিটি বজায় রাখে।
> * **Isolation:** একসাথে চলা একাধিক ট্রানজ্যাকশন একে অপরের অন্তর্বর্তী অবস্থায় হস্তক্ষেপ করতে পারে না।
> * **Durability:** ট্রানজ্যাকশন সফলভাবে commit হয়ে গেলে বিদ্যুৎ বিভ্রাট বা সিস্টেম ক্র্যাশ হলেও সেই পরিবর্তন স্থায়ীভাবে ডাটাবেসে থেকে যায়।

### Operating Systems & System Administration (7)

<span style="color: #1D4ED8;">**Q42. The dirty bit (d) is set, before which operation is carried out**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. write**</span>
* B. read
* C. initialization
* D. none of the mentioned

> **ব্যাখ্যা:** অপারেটিং সিস্টেমের ভার্চুয়াল মেমোরি বা CPU ক্যাশে কোনো পেজ বা ব্লকে পরিবর্তন (**write** অপারেশন) করার আগে সেটির **dirty bit (d)**-কে `1` সেট করা হয়। এর ফলে পরবর্তীতে ওই পেজটি মেমোরি থেকে সরানোর (swap out/evict) সময় OS বুঝতে পারে যে এতে নতুন পরিবর্তন আছে এবং ডিস্কে সেভ (write-back) করা জরুরি।
> **উদাহরণ:** শুধু **read** করলে ডেটা বদলায় না বলে dirty bit `0` থাকে, তাই মেমোরি খালি করার সময় সেটি পুনরায় ডিস্কে লেখার দরকার হয় না।

<span style="color: #1D4ED8;">**Q43. In Linux system administration, which file contains the local host-to-IP address static mappings?**</span>
* A. /etc/resolv.conf
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. /etc/hosts**</span>
* C. /etc/network/interfaces
* D. /etc/nsswitch.conf

> **ব্যাখ্যা:** Linux সিস্টেমে **`/etc/hosts`** হলো একটি লোকাল টেক্সট ফাইল, যেখানে ম্যানুয়ালি IP address ও hostname-এর স্ট্যাটিক ম্যাপিং সংরক্ষণ করা থাকে। সাধারণত সিস্টেম কোনো ডোমেইন নাম খোঁজার সময় বাহ্যিক DNS সার্ভারে যাওয়ার আগে এই ফাইলটি পরীক্ষা করে।
> **উদাহরণ:** `/etc/hosts` ফাইলে `127.0.0.1 localhost` বা `10.10.1.50 corebank.local` লিখে দিলে ইন্টারনেট DNS ছাড়াই সার্ভার ওই নামে IP খুঁজে পায়।
> **অন্যান্য অপশনের কাজ:**
> * **`/etc/resolv.conf`:** সিস্টেম কোন DNS (Domain Name System) সার্ভারের IP (Internet Protocol) ব্যবহার করে ডোমেইন নাম resolve করবে তা নির্ধারণ করে।
> * **`/etc/network/interfaces`:** Debian/Ubuntu-ভিত্তিক Linux-এ নেটওয়ার্ক ইন্টারফেসের IP (Internet Protocol), netmask ও gateway কনফিগারেশন সংরক্ষণ করে।
> * **`/etc/nsswitch.conf`:** নাম রেজোলিউশন বা তথ্যের উৎস খোঁজার অগ্রাধিকার ক্রম ঠিক করে (যেমন আগে `files` অর্থাৎ `/etc/hosts` দেখবে নাকি `dns`)।

<span style="color: #1D4ED8;">**Q44. When using the command tcpdump -i eth0 -n "tcp port 80 and host 192.168.1.100" on a Linux server, what packet stream is captured?**</span>
* A. All UDP and TCP traffic originating from host 192.168.1.100
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Only HTTP (TCP port 80) traffic involving host 192.168.1.100 on interface eth0, with IP resolution disabled**</span>
* C. ICMP and TCP port 80 broadcast frames targeting interface eth0.
* D. All traffic from 192.168.1.100 except port 80 HTTP requests.

> **ব্যাখ্যা:** Linux-এর `tcpdump` কমান্ডে প্রতিটি অংশের আলাদা অর্থ রয়েছে:
> * `-i eth0`: কেবল `eth0` নেটওয়ার্ক ইন্টারফেস থেকে প্যাকেট ক্যাপচার করবে।
> * `-n`: IP address ও port number-কে hostname বা সার্ভিস নামে রূপান্তর (DNS resolution) করা বন্ধ রাখবে—ফলে দ্রুত ও সরাসরি সংখ্যাগত IP দেখাবে।
> * `"tcp port 80 and host 192.168.1.100"`: কেবল `192.168.1.100` হোস্টের সাথে যুক্ত (উৎস বা গন্তব্য হিসেবে) এবং TCP পোর্ট 80 (HTTP) ব্যবহারকারী প্যাকেটগুলোই ফিল্টার করে দেখাবে।
> **উদাহরণ:** সার্ভারে ওয়েব ট্রাফিকের সমস্যা ট্রাবলশুট করার সময় অপ্রয়োজনীয় SSH বা DNS প্যাকেট বাদ দিয়ে শুধু নির্দিষ্ট ক্লায়েন্টের HTTP প্যাকেট দেখতে এই কমান্ড ব্যবহার করা হয়।

<span style="color: #1D4ED8;">**Q45. Which protocol is commonly used to securely access a remote Linux server through a command-line interface?**</span>
* A. Telnet
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SSH**</span>
* C. FTP
* D. SNMP

> **ব্যাখ্যা:** **SSH (Secure Shell)** হলো একটি এনক্রিপ্টেড নেটওয়ার্ক প্রোটোকল (স্ট্যান্ডার্ড পোর্ট **২২**), যা দূরবর্তী কোনো Linux/Unix সার্ভারে নিরাপদ কমান্ড-লাইন ইন্টারফেস (CLI) অ্যাক্সেস দেয়। এতে ব্যবহারকারীর নাম, পাসওয়ার্ড ও কমান্ড সবকিছু এনক্রিপ্ট হয়ে যায়।
> **অন্যান্য অপশনের কাজ:**
> * **Telnet:** পোর্ট ২৩ ব্যবহার করে রিমোট CLI (Command-Line Interface) অ্যাক্সেস দেয়, তবে সব ডেটা ও পাসওয়ার্ড **এনক্রিপশন ছাড়া (plaintext)** পাঠায় বলে এটি অত্যন্ত অনিরাপদ।
> * **FTP (File Transfer Protocol):** পোর্ট ২০/২১ ব্যবহার করে শুধু ফাইল আপলোড ও ডাউনলোডের জন্য ব্যবহৃত হয়, রিমোট শেল কমান্ড চালানোর জন্য নয়।
> * **SNMP (Simple Network Management Protocol):** নেটওয়ার্ক ডিভাইস মনিটর ও কনফিগারেশন তথ্য সংগ্রহের প্রোটোকল।

<span style="color: #1D4ED8;">**Q46. Which command-line tool provides active socket connections, listening ports, and routing tables on Linux/Windows hosts?**</span>
* A. dig
* B. ipconfig
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. netstat**</span>
* D. arp

> **ব্যাখ্যা:** **`netstat` (Network Statistics)** হলো Linux ও Windows উভয় অপারেটিং সিস্টেমেই থাকা একটি কমান্ড-লাইন টুল, যার মাধ্যমে সক্রিয় TCP/UDP সকেট সংযোগ, কোন কোন পোর্ট লিসেন করছে (listening ports) এবং সিস্টেমের রাউটিং টেবিল (`netstat -r`) দেখা যায়।
> **উদাহরণ:** Windows-এ `netstat -ano` বা Linux-এ `netstat -tulnp` চালিয়ে দেখা যায় সার্ভারের ৮০ বা ৪৪৩ পোর্টে কোন প্রসেস চালু আছে।
> **অন্যান্য অপশনের কাজ:**
> * **`dig`:** DNS (Domain Name System) সার্ভার কুয়েরি করে ডোমেইনের `A`, `MX`, `TXT` ইত্যাদি রেকর্ড যাচাই করে।
> * **`ipconfig`:** Windows-এ নেটওয়ার্ক অ্যাডাপ্টারগুলোর IP (Internet Protocol), subnet mask ও gateway প্রদর্শন করে।
> * **`arp`:** সিস্টেমের ARP (Address Resolution Protocol) ক্যাশে থাকা IP (Internet Protocol)-to-MAC (Media Access Control) address ম্যাপিং টেবিল দেখায় বা পরিবর্তন করে।

<span style="color: #1D4ED8;">**Q47. Which utility command on a Windows operating system displays the current NetBIOS over TCP/IP statistics and table?**</span>
* A. netsh
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. nbtstat**</span>
* C. pathping
* D. route print

> **ব্যাখ্যা:** Windows অপারেটিং সিস্টেমে **`nbtstat`** (NetBIOS over TCP/IP Statistics) কমান্ডটি বর্তমান **NetBIOS over TCP/IP** প্রোটোকল পরিসংখ্যান, লোকাল ও রিমোট NetBIOS নামের টেবিল এবং নেম ক্যাশে প্রদর্শন ও ট্রাবলশুট করতে ব্যবহৃত হয়।
> **অন্যান্য অপশনের কাজ:**
> * **`netsh`:** Windows-এর নেটওয়ার্ক ইন্টারফেস, IP (Internet Protocol), Wi-Fi এবং ফায়ারওয়াল কনফিগার করার শক্তিশালী কমান্ড-লাইন টুল।
> * **`pathping`:** `ping` ও `tracert`-এর সমন্বয়ে গন্তব্যের পথে থাকা প্রতিটি রাউটারে প্যাকেট লস ও লেটেন্সি পরিমাপ করে।
> * **`route print`:** Windows পিসির বর্তমান IPv4 (Internet Protocol version 4) ও IPv6 (Internet Protocol version 6) রাউটিং টেবিল দেখায়।

<span style="color: #1D4ED8;">**Q48. What is the full form of DHCP?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Dynamic Host Configuration Protocol**</span>
* B. Digital Host Configuration Protocol
* C. Dynamic Hardware Communication Protocol
* D. Data Host Communication Process

> **ব্যাখ্যা:** **DHCP**-এর পূর্ণরূপ হলো **Dynamic Host Configuration Protocol**। এটি একটি নেটওয়ার্কে যুক্ত হওয়া কম্পিউটার, স্মার্টফোন বা প্রিন্টারকে স্বয়ংক্রিয়ভাবে IP address, subnet mask, default gateway ও DNS সার্ভারের তথ্য প্রদান করে—ফলে প্রতিটি ডিভাইসে আলাদাভাবে ম্যানুয়ালি IP বসানোর ঝামেলা থাকে না।
> **উদাহরণ:** ব্যাংকের নতুন কোনো ডেস্কটপ পিসি LAN পোর্টে যুক্ত করলে DHCP সার্ভারের DORA (Discover, Offer, Request, Acknowledge) প্রক্রিয়ায় স্বয়ংক্রিয়ভাবে একটি বৈধ IP পেয়ে যায়।

### Computer Architecture, Hardware, Digital Logic Design & EEE (4)

<span style="color: #1D4ED8;">**Q49. What is the decimal equivalent of the binary number 101101?**</span>
* A. 35
* B. 43
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 45**</span>
* D. 53

> **ব্যাখ্যা:** বাইনারি সংখ্যা `101101`-কে দশমিকে (Decimal) রূপান্তর করতে প্রতিটি বিটকে ডান দিক থেকে $2^0, 2^1, 2^2, \dots$ দিয়ে গুণ করে যোগ করতে হয়:
> * **ধাপ ১ (স্থানীয় মান বসানো):**
>   বাম থেকে ডানে বিটগুলো হলো: `1`, `0`, `1`, `1`, `0`, `1` (মোট ৬টি বিট, তাই সর্বোচ্চ ঘাত $2^5$)
> * **ধাপ ২ (গুণ ও যোগ):**
>   $= (1 \times 2^5) + (0 \times 2^4) + (1 \times 2^3) + (1 \times 2^2) + (0 \times 2^1) + (1 \times 2^0)$
>   $= (1 \times 32) + (0 \times 16) + (1 \times 8) + (1 \times 4) + (0 \times 2) + (1 \times 1)$
>   $= 32 + 0 + 8 + 4 + 0 + 1 = 45$।
> * **সহজ ট্রিক:** যে অবস্থানে `1` আছে শুধু সেই স্থানীয় মানগুলো (`32 + 8 + 4 + 1`) যোগ করলেই উত্তর `45` পাওয়া যায়।

<span style="color: #1D4ED8;">**Q50. Which type of memory is generally the fastest among the following?**</span>
* A. Hard disk
* B. RAM
* C. L3 cache
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. CPU registers**</span>

> **ব্যাখ্যা:** কম্পিউটারের মেমোরি হায়ারার্কিতে CPU কোরের একদম ভেতরে অবস্থিত **CPU registers** হলো **সবচেয়ে দ্রুতগতির** মেমোরি (মাত্র ১ ক্লক সাইকেল বা ন্যানোসেকেন্ডের ভগ্নাংশে অ্যাক্সেস হয়), যদিও এর ধারণক্ষমতা খুব কম।
> **উদাহরণ (দ্রুততম থেকে ধীরগতির ক্রম):**
> `CPU Registers` > `L1/L2/L3 Cache` > `RAM (Main Memory)` > `SSD / Hard Disk`।
> তাই প্রদত্ত অপশনগুলোর মধ্যে **CPU registers** সবচেয়ে দ্রুত।

<span style="color: #1D4ED8;">**Q51. Communication between processors using a common system bus and common memory takes place in ___**</span>
* A. loosely coupled system
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. tightly coupled system**</span>
* C. tightly and loosely coupled system
* D. none of the mentioned

> **ব্যাখ্যা:** **Tightly coupled system** (অর্থাৎ shared-memory multiprocessor সিস্টেম)-এ একাধিক প্রসেসর একই কমন সিস্টেম বাস এবং একটি **অভিন্ন প্রধান মেমোরি (common shared memory)** ব্যবহার করে পরস্পরের সাথে ডেটা আদান-প্রদান ও যোগাযোগ করে।
> **বিপরীত ধারণা:** **Loosely coupled system** (যেমন ক্লাস্টার বা ডিস্ট্রিবিউটেড সিস্টেম)-এ প্রতিটি নোডের নিজস্ব আলাদা মেমোরি থাকে এবং তারা নেটওয়ার্কের মাধ্যমে message passing করে যোগাযোগ করে।

<span style="color: #1D4ED8;">**Q52. In a JK flip-flop, if J \= 0, K \= 1 and the current state is Q \= 1, what will be the next output after one clock pulse?**</span>
* A. Q will remain 1; Q' will remain 0
* B. Q will toggle to 0; Q' will toggle to 1
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Q will be reset to 0; Q' will be set to 1**</span>
* D. The output will be undefined

> **ব্যাখ্যা:** **JK Flip-Flop**-এর ট্রুথ টেবিল অনুযায়ী ইনপুটের ৪টি অবস্থার ফলাফল হলো:
> * `J = 0, K = 0` → Hold (পূর্বের অবস্থাই থাকে)
> * `J = 0, K = 1` → **Reset** ($Q = 0, Q' = 1$)
> * `J = 1, K = 0` → **Set** ($Q = 1, Q' = 0$)
> * `J = 1, K = 1` → **Toggle** ($Q$ উল্টে যায়)
> * **সমাধান:** প্রশ্নে `J = 0` এবং `K = 1` দেওয়া আছে এবং বর্তমান অবস্থা $Q = 1$। যেহেতু `J = 0, K = 1` মানেই **Reset** অবস্থা, তাই একটি ক্লক পালসের পর বর্তমান অবস্থা যা-ই থাকুক না কেন আউটপুট রিসেট হয়ে **$Q = 0$ এবং $Q' = 1$** হয়ে যাবে।

### Cyber Security, Cryptography & Software Security (15)

<span style="color: #1D4ED8;">**Q53. Which technology distributes incoming requests across multiple servers?**</span>
* A. ARP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Load balancing**</span>
* C. Subnetting
* D. Encapsulation

> **ব্যাখ্যা:** **Load balancing** প্রযুক্তি ক্লায়েন্টদের কাছ থেকে আসা বিপুল সংখ্যক অনুরোধ (requests) একটিমাত্র সার্ভারে না পাঠিয়ে পেছনে থাকা **একাধিক সার্ভারের মধ্যে সুষমভাবে বণ্টন** করে দেয়। এতে কোনো একটি সার্ভারের ওপর অতিরিক্ত চাপ পড়ে না এবং একটি সার্ভার নষ্ট হলেও সিস্টেম সচল থাকে।
> **উদাহরণ:** ঈদের আগে মোবাইল ব্যাংকিং অ্যাপে লাখ লাখ ব্যবহারকারী একসাথে লগইন করলে Load Balancer ট্রাফিককে ১০–২০টি ওয়েব সার্ভারে ভাগ করে দেয়।
> **অন্যান্য অপশনের কাজ:**
> * **ARP (Address Resolution Protocol):** IP (Internet Protocol) address-এর বিপরীতে MAC (Media Access Control) address খুঁজে বের করে।
> * **Subnetting:** একটি বড় IP (Internet Protocol) নেটওয়ার্ককে ছোট ছোট অংশে ভাগ করে।
> * **Encapsulation:** OSI (Open Systems Interconnection) লেয়ারগুলোতে ডেটার সাথে প্রয়োজনীয় হেডার ও ট্রেইলার যুক্ত করার প্রক্রিয়া।

<span style="color: #1D4ED8;">**Q54. Which type of backup can preserve a point-in-time view of a system or data?**</span>
* A. Differential Backup
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Snapshot**</span>
* C. Incremental Backup
* D. Full Backup

> **ব্যাখ্যা:** **Snapshot** হলো একটি নির্দিষ্ট মুহূর্তের (**point-in-time**) সিস্টেম, ভার্চুয়াল মেশিন বা ডেটার অবস্থার তাৎক্ষণিক প্রতিচ্ছবি। কোনো বড় আপডেট বা কনফিগারেশন পরিবর্তনের আগে snapshot নিলে সমস্যা হলে দ্রুত ঠিক আগের অবস্থায় ফিরে যাওয়া যায়।
> **উদাহরণ:** ব্যাংকের কোর সার্ভারে সফটওয়্যার প্যাচ আপডেট করার আগে VMware-এ একটি Snapshot নিয়ে রাখা হয়, যাতে আপডেট ব্যর্থ হলে কয়েক সেকেন্ডেই আগের অবস্থায় রোলব্যাক করা যায়।
> **অন্যান্য অপশনের কাজ:**
> * **Differential Backup:** সর্বশেষ **Full backup**-এর পর থেকে পরিবর্তিত সব ফাইল ব্যাকআপ নেয়।
> * **Incremental Backup:** সর্বশেষ যেকোনো ব্যাকআপের (Full বা Incremental) পর থেকে কেবল নতুন পরিবর্তিত ডেটা ব্যাকআপ নেয়।
> * **Full Backup:** প্রতিবার নির্ধারিত সম্পূর্ণ ডেটার পুরো কপি সংরক্ষণ করে।

<span style="color: #1D4ED8;">**Q55. Which technique is commonly used to protect stored passwords against offline guessing attacks?**</span>
* A. Store passwords in plaintext
* B. Use reversible encryption alone
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Use a unique salt and a password-hashing**</span>
* D. None

> **ব্যাখ্যা:** ডাটাবেসে পাসওয়ার্ড সরাসরি (plaintext) বা শুধু সাধারণ এনক্রিপশনে রাখলে ডাটাবেস ফাঁস হওয়ার পর হ্যাকাররা সহজেই পাসওয়ার্ড বের করে ফেলতে পারে। এর বিরুদ্ধে সবচেয়ে নিরাপদ পদ্ধতি হলো প্রতিটি পাসওয়ার্ডের সাথে একটি অনন্য র‍্যান্ডম স্ট্রিং (**unique salt**) যোগ করে ধীরগতির **password-hashing algorithm** (যেমন `bcrypt`, `Argon2` বা `PBKDF2`) দিয়ে হ্যাশ করে রাখা।
> **উদাহরণ:** দুটি ব্যাংক অ্যাকাউন্টের পাসওয়ার্ড এক হলেও ভিন্ন unique salt যুক্ত থাকার কারণে তাদের সংরক্ষিত হ্যাশ সম্পূর্ণ আলাদা হয়, ফলে precomputed rainbow table বা offline guessing attack ব্যর্থ হয়।

<span style="color: #1D4ED8;">**Q56. Which algorithm is a cryptographic hash function?**</span>
* A. AES
* B. RSA
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SHA-256**</span>
* D. Diffie-Hellman

> **ব্যাখ্যা:** **SHA-256 (Secure Hash Algorithm 256-bit)** হলো একটি একমুখী (one-way) **cryptographic hash function**, যা যেকোনো আকারের ইনপুট ডেটাকে একটি নির্দিষ্ট **২৫৬-বিট (৬৪টি হেক্সাডেসিমাল অক্ষর)**-এর ডাইজেস্ট বা হ্যাশে রূপান্তর করে। হ্যাশ থেকে মূল ডেটা ফিরিয়ে আনা যায় না।
> **উদাহরণ:** ফাইল ডাউনলোডের পর ফাইলটি আসল ও অক্ষত আছে কি না তা যাচাই করতে বা ডিজিটাল সিগনেচারে SHA-256 চেকসাম ব্যবহার করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **AES (Advanced Encryption Standard):** একটি **symmetric** এনক্রিপশন অ্যালগরিদম, যেখানে একই key দিয়ে ডেটা encrypt ও decrypt করা হয়।
> * **RSA (Rivest-Shamir-Adleman):** একটি **asymmetric** (public-key ও private-key) এনক্রিপশন ও ডিজিটাল সিগনেচার অ্যালগরিদম।
> * **Diffie-Hellman:** অনিরাপদ নেটওয়ার্কের ওপর দিয়ে দুই পক্ষের মধ্যে গোপনে shared secret key বিনিময় করার প্রোটোকল।

<span style="color: #1D4ED8;">**Q57. Which attack tricks a browser into sending an authenticated request?**</span>
* A. XSS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. CSRF**</span>
* C. DDoS
* D. Brute force

> **ব্যাখ্যা:** **CSRF (Cross-Site Request Forgery)** হলো এমন একটি ওয়েব আক্রমণ যেখানে আক্রমণকারী ব্যবহারকারীর ব্রাউজারকে প্রতারিত করে তার অজান্তেই কোনো বিশ্বস্ত ওয়েবসাইটে (যেখানে ব্যবহারকারী আগে থেকেই লগইন করা আছেন) একটি **authenticated request** পাঠিয়ে দেয়। ব্রাউজার স্বয়ংক্রিয়ভাবে সেশন কুকি পাঠিয়ে দেওয়ায় সার্ভার সেটিকে বৈধ অনুরোধ মনে করে।
> **উদাহরণ:** একজন গ্রাহক তাঁর ইন্টারনেট ব্যাংকিং অ্যাকাউন্টে লগইন থাকা অবস্থায় অন্য ট্যাবে একটি ক্ষতিকর লিংকে ক্লিক করলে সেই পেজ গোপনে ব্যাংকের টাকা স্থানান্তরের অনুরোধ পাঠিয়ে দিতে পারে (যদি CSRF token সুরক্ষা না থাকে)।
> **অন্যান্য অপশনের কাজ:**
> * **XSS (Cross-Site Scripting):** ওয়েবসাইটে ক্ষতিকর JavaScript কোড ঢুকিয়ে দিয়ে অন্য ব্যবহারকারীর ব্রাউজারে তা চালিয়ে সেশন কুকি বা ডেটা চুরি করা।
> * **DDoS (Distributed Denial of Service):** অসংখ্য কম্পিউটার থেকে একযোগে ভুয়া ট্রাফিক পাঠিয়ে সার্ভারকে অচল করে দেওয়া।
> * **Brute force:** সফটওয়্যারের মাধ্যমে অসংখ্য সম্ভাব্য পাসওয়ার্ড একের পর এক চেষ্টা করে অ্যাকাউন্ট ভাঙা।

<span style="color: #1D4ED8;">**Q58. Which attack redirects users to a fake website?**</span>
* A. Phishing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Pharming**</span>
* C. Man-in-the-Middle (MitM)
* D. SQL Injection

> **ব্যাখ্যা:** **Pharming** হলো এমন একটি সাইবার আক্রমণ যেখানে ব্যবহারকারীর ডিভাইসের `hosts` ফাইল পরিবর্তন করে অথবা DNS সার্ভারকে বিষাক্ত (**DNS cache poisoning**) করে ব্যবহারকারী আসল ওয়েবসাইটের ঠিকানা টাইপ করলেও তাকে গোপনে একটি **ভুয়া (fake) ওয়েবসাইটে রিডাইরেক্ট** করে দেওয়া হয়।
> **উদাহরণ:** গ্রাহক ব্রাউজারে সঠিকভাবে ব্যাংকের ওয়েব ঠিকানা লিখলেও DNS হেরফেরের কারণে তিনি হ্যাকারের বানানো হুবহু নকল লগইন পেজে চলে যান এবং পাসওয়ার্ড দিয়ে ফেলেন।
> **অন্যান্য অপশনের কাজ:**
> * **Phishing:** প্রতারণামূলক ইমেইল, SMS বা ভুয়া লিংকের মাধ্যমে ব্যবহারকারীকে ভুলিয়ে তথ্য নেওয়া (এখানে ব্যবহারকারী নিজেই ভুয়া লিংকে ক্লিক করেন)।
> * **Man-in-the-Middle (MitM (Man-in-the-Middle)):** প্রেরক ও গ্রাহকের যোগাযোগের মাঝপথে আড়ি পেতে ডেটা চুরি বা পরিবর্তন করা।
> * **SQL (Structured Query Language) Injection:** ওয়েব অ্যাপ্লিকেশনের ইনপুট ফিল্ডে ক্ষতিকর SQL কোড দিয়ে ডাটাবেসের তথ্য চুরি বা ধ্বংস করা।

<span style="color: #1D4ED8;">**Q59. Which of the below-mentioned tool is used for Wi-Fi hacking?**</span>
* A. Wireshark
* B. Nessus
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Aircrack-ng**</span>
* D. Snort

> **ব্যাখ্যা:** **Aircrack-ng** হলো Wi-Fi বা ওয়্যারলেস নেটওয়ার্ক নিরাপত্তা পরীক্ষা (auditing) ও হ্যাকিংয়ের জন্য ব্যবহৃত একটি জনপ্রিয় সফটওয়্যার স্যুট। এর মাধ্যমে Wi-Fi প্যাকেট ক্যাপচার করে WEP এবং WPA/WPA2-PSK পাসওয়ার্ড ক্র্যাক করা যায়।
> **অন্যান্য অপশনের কাজ:**
> * **Wireshark:** নেটওয়ার্কে চলাচল করা ডেটা প্যাকেট ক্যাপচার ও বিশ্লেষণ (packet analysis) করার টুল।
> * **Nessus:** সার্ভার ও নেটওয়ার্কের নিরাপত্তা দুর্বলতা (vulnerabilities) খুঁজে বের করার স্ক্যানার।
> * **Snort:** একটি ওপেন-সোর্স Network Intrusion Detection ও Prevention System (NIDS/NIPS), যা সন্দেহজনক ট্রাফিক শনাক্ত ও ব্লক করে।

<span style="color: #1D4ED8;">**Q60. Which attack creates a fake wireless access point?**</span>
* A. MAC filtering
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Evil twin**</span>
* C. Port scanning
* D. Packet fragmentation

> **ব্যাখ্যা:** **Evil twin** হলো এমন একটি ওয়্যারলেস অ্যাটাক যেখানে আক্রমণকারী কোনো বৈধ Wi-Fi নেটওয়ার্কের (যেমন কফি শপ, বিমানবন্দর বা অফিসের Wi-Fi) হুবহু একই নাম (SSID) দিয়ে একটি **ভুয়া ওয়্যারলেস অ্যাক্সেস পয়েন্ট (fake AP)** তৈরি করে। ব্যবহারকারীর ডিভাইস শক্তিশালী সিগন্যাল পেয়ে ভুয়া AP-তে যুক্ত হলে হ্যাকার সব ট্রাফিক দেখতে পায়।
> **অন্যান্য অপশনের কাজ:**
> * **MAC (Media Access Control) filtering:** কেবল অনুমোদিত MAC address-যুক্ত ডিভাইসকেই নেটওয়ার্কে যুক্ত হতে দেওয়ার একটি নিরাপত্তা প্রক্রিয়া।
> * **Port scanning:** টার্গেট সার্ভারে কোন কোন নেটওয়ার্ক পোর্ট খোলা আছে তা খুঁজে বের করা (যেমন `nmap` দিয়ে)।
> * **Packet fragmentation:** বড় ডেটা প্যাকেটকে নেটওয়ার্কের MTU (Maximum Transmission Unit) অনুযায়ী ছোট ছোট খণ্ডে বিভক্ত করা।

<span style="color: #1D4ED8;">**Q61. What is the principle of least privilege?**</span>
* A. Every user receives administrator access
* B. All services must run as root
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Users and processes receive only the permissions necessary for their tasks**</span>
* D. Passwords should never expire

> **ব্যাখ্যা:** **Principle of Least Privilege (PoLP)** নিরাপত্তা নীতি অনুসারে কোনো ব্যবহারকারী, প্রোগ্রাম বা প্রসেসকে তার নির্দিষ্ট কাজ সম্পন্ন করার জন্য **যতটুকু ন্যূনতম অনুমতি (permissions) প্রয়োজন, ঠিক ততটুকুই** দেওয়া উচিত—এর বেশি নয়। এতে কোনো অ্যাকাউন্ট হ্যাক হলেও ক্ষতির পরিধি সীমিত থাকে।
> **উদাহরণ:** ব্যাংকের একজন ক্যাশ কাউন্টার কর্মকর্তাকে শুধু গ্রাহকের লেনদেন দেখার ও এন্ট্রি করার অনুমতি দেওয়া হয়, পুরো কোর ডাটাবেস ডিলিট বা সার্ভার কনফিগার করার admin অ্যাক্সেস দেওয়া হয় না।

<span style="color: #1D4ED8;">**Q62. Which attack tries common passwords against many different accounts?**</span>
* A. SQL injection
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Password spraying**</span>
* C. XSS
* D. Replay attack

> **ব্যাখ্যা:** **Password spraying** হলো এমন একটি ব্রুট-ফোর্স কৌশল যেখানে একজন আক্রমণকারী একটি অ্যাকাউন্টের ওপর হাজার হাজার পাসওয়ার্ড চেষ্টা না করে (যাতে অ্যাকাউন্ট লক হয়ে যায়), বরং **অনেকগুলো ভিন্ন ভিন্ন অ্যাকাউন্টের বিরুদ্ধে অল্প কয়েকটি খুব সাধারণ পাসওয়ার্ড** (যেমন `Password123`, `Welcome@2026`) চেষ্টা করে। এতে account lockout এড়ানো যায়।
> **অন্যান্য অপশনের কাজ:**
> * **SQL (Structured Query Language) injection:** ওয়েবসাইটের ইনপুটে SQL কোড ঢুকিয়ে ডাটাবেসে অননুমোদিত অ্যাক্সেস নেওয়া।
> * **XSS (Cross-Site Scripting):** ওয়েবপেজে ক্ষতিকর স্ক্রিপ্ট ইনজেক্ট করে ব্যবহারকারীর ব্রাউজারে রান করানো।
> * **Replay attack:** নেটওয়ার্ক থেকে বৈধ লগইন বা অথেনটিকেশন প্যাকেট চুরি করে পরে পুনরায় পাঠিয়ে প্রবেশের চেষ্টা করা।

<span style="color: #1D4ED8;">**Q63. Firewall examines each ___ that are entering or leaving the internal network.**</span>
* A. emails users
* B. updates
* C. connections
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. data packets**</span>

> **ব্যাখ্যা:** **Firewall** হলো এমন একটি নেটওয়ার্ক নিরাপত্তা প্রাচীর যা কোনো অভ্যন্তরীণ (internal) নেটওয়ার্কে প্রবেশ করা বা সেখান থেকে বের হওয়া প্রতিটি **data packet** পরীক্ষা করে এবং পূর্বনির্ধারিত নিরাপত্তা নিয়ম (ACL/rules) অনুযায়ী সেটিকে যাওয়ার অনুমতি (allow) দেয় বা আটকে (block/drop) দেয়।

<span style="color: #1D4ED8;">**Q64. Which network security component is designed to passively monitor traffic and alert administrators to suspicious patterns without dropping packets inline?**</span>
* A. Stateful Firewall
* B. Intrusion Prevention System (IPS)
* C. Proxy Server
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Intrusion Detection System (IDS)**</span>

> **ব্যাখ্যা:** **Intrusion Detection System (IDS)** হলো এমন একটি নিরাপত্তা উপাদান যা নেটওয়ার্ক ট্রাফিকের কপি (যেমন switch SPAN/mirror port দিয়ে) **নিষ্ক্রিয়ভাবে (passively)** পর্যবেক্ষণ করে এবং কোনো সন্দেহজনক বা আক্রমণাত্মক প্যাটার্ন ধরা পড়লে অ্যাডমিনিস্ট্রেটরকে **অ্যালার্ট** পাঠায়; তবে এটি সরাসরি ট্রাফিকের পথে (inline) থেকে প্যাকেট ড্রপ বা ব্লক করে না।
> **অন্যান্য অপশনের কাজ:**
> * **Stateful Firewall:** সক্রিয়ভাবে নেটওয়ার্ক সংযোগের অবস্থা ট্র্যাক করে অননুমোদিত প্যাকেট ব্লক করে।
> * **Intrusion Prevention System (IPS (Intrusion Prevention System)):** নেটওয়ার্কের পথে **inline** বসে আক্রমণ শনাক্ত হওয়ামাত্রই প্যাকেট ড্রপ বা সংযোগ বন্ধ করে দেয়।
> * **Proxy Server:** ক্লায়েন্টের হয়ে মধ্যস্থতাকারী হিসেবে রিকোয়েস্ট পাঠায় এবং কন্টেন্ট ফিল্টারিং বা ক্যাশিং করে।

<span style="color: #1D4ED8;">**Q65. Which Wireless LAN (WLAN) security standard introduced Counter Mode CBC-MAC Protocol (CCMP) with AES encryption?**</span>
* A. WEP
* B. WPA
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. WPA2**</span>
* D. WPS

> **ব্যাখ্যা:** **WPA2 (Wi-Fi Protected Access 2)** নিরাপত্তা স্ট্যান্ডার্ড (IEEE 802.11i) শক্তিশালী **AES (Advanced Encryption Standard)** এনক্রিপশনসহ **CCMP (Counter Mode with Cipher Block Chaining Message Authentication Code Protocol)** প্রোটোকল চালু করে।
> **অন্যান্য অপশনের কাজ:**
> * **WEP (Wired Equivalent Privacy):** খুব পুরনো ও দুর্বল RC4-ভিত্তিক নিরাপত্তা ব্যবস্থা, যা কয়েক মিনিটেই ক্র্যাক করা যায়।
> * **WPA (Wi-Fi Protected Access):** WEP (Wired Equivalent Privacy)-এর দুর্বলতা কাটাতে সাময়িকভাবে **TKIP** (RC4-ভিত্তিক) এনেছিল, যা পরবর্তীকালে WPA2 (Wi-Fi Protected Access 2)-এর CCMP/AES দ্বারা প্রতিস্থাপিত হয়।
> * **WPS (Wi-Fi Protected Setup):** পিন বা বাটন চেপে সহজে রাউটারে ডিভাইস যুক্ত করার পদ্ধতি—এটি এনক্রিপশন স্ট্যান্ডার্ড নয়।

<span style="color: #1D4ED8;">**Q66. What is the main purpose of Network Address Translation (NAT) in modern networking?**</span>
* A. Encrypting data packets in transit
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Conserving public IPv4 addresses by mapping private IPs to public IPs**</span>
* C. Automatically assigning IP addresses to end devices
* D. Translating domain names into IP addresses

> **ব্যাখ্যা:** **NAT (Network Address Translation)**-এর প্রধান উদ্দেশ্য হলো প্রতিষ্ঠানের ভেতরের অসংখ্য প্রাইভেট IP-যুক্ত ডিভাইসকে একটি বা অল্প কিছু পাবলিক IPv4 ঠিকানায় রূপান্তর (map) করে ইন্টারনেটে যুক্ত করা—যার ফলে সীমিত ও মূল্যবান **পাবলিক IPv4 ঠিকানার সাশ্রয় (conservation)** হয়।
> **উদাহরণ:** একটি ব্যাংকে ৫০০টি কম্পিউটারের প্রাইভেট IP (`192.168.1.x`) থাকলেও রাউটার NAT (বিশেষত PAT/Overload) ব্যবহার করে মাত্র ১টি বা কয়েকটি পাবলিক IP দিয়ে সবাইকে ইন্টারনেট ব্যবহারের সুযোগ দেয়।

<span style="color: #1D4ED8;">**Q67. Which OOP concept allows the same interface or method call to exhibit different behavior depending on the actual object?**</span>
* A. Encapsulation only
* B. Serialization
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Polymorphism**</span>
* D. Tokenization

> **ব্যাখ্যা:** অবজেক্ট-ওরিয়েন্টেড প্রোগ্রামিংয়ের (OOP) **Polymorphism** (বহুরূপতা) ধারণার মাধ্যমে একই নামের মেথড বা ইন্টারফেস কল করলে প্রকৃত অবজেক্টের ধরন অনুযায়ী ভিন্ন ভিন্ন আচরণ পাওয়া যায় (যেমন method overriding ও method overloading)।
> **উদাহরণ:** একটি `Account` সুপারক্লাসে `calculateInterest()` মেথড থাকলে, `SavingsAccount` অবজেক্টের জন্য ৪% সুদ এবং `FixedDeposit` অবজেক্টের জন্য ৮% সুদ হিসাব হবে—কল করার ধরন একই হলেও অবজেক্টভেদে ফলাফল ভিন্ন।
> **অন্যান্য অপশনের কাজ:**
> * **Encapsulation:** ডেটা ও কোডকে একসাথে ক্লাসের মধ্যে আবদ্ধ করে বাইরে থেকে সরাসরি অ্যাক্সেস সুরক্ষিত রাখা।
> * **Serialization:** প্রোগ্রামের অবজেক্টকে ফাইল বা নেটওয়ার্ক দিয়ে পাঠানোর উপযোগী byte stream-এ রূপান্তর করা।
> * **Tokenization:** বড় টেক্সটকে ছোট অংশে ভাগ করা বা সংবেদনশীল ডেটা (যেমন কার্ড নম্বর)-কে নিরাপত্তা টোকেনে রূপান্তর করা।

### Software Engineering & System Design (SDLC) (3)

<span style="color: #1D4ED8;">**Q68. What is a key characteristic of microservices?**</span>
* A. Single executable for all functions
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Independent deployment**</span>
* C. One shared process
* D. No network communication

> **ব্যাখ্যা:** **Microservices** আর্কিটেকচারে একটি বড় সফটওয়্যারকে একটি বিশাল একক প্রোগ্রামের (monolith) বদলে অনেকগুলো ছোট, স্বতন্ত্র সার্ভিসে ভাগ করা হয়। এর অন্যতম মূল বৈশিষ্ট্য হলো **Independent deployment**—অর্থাৎ একটি সার্ভিসে পরিবর্তন বা আপডেট আনলে পুরো সিস্টেম বন্ধ না করে শুধু ওই নির্দিষ্ট সার্ভিসটিই আলাদাভাবে ডিপ্লয় করা যায়।
> **উদাহরণ:** একটি ব্যাংকিং সিস্টেমে Account Service, Payment Service ও Notification Service আলাদা মাইক্রোসার্ভিস হলে, শুধু Notification Service আপডেট করার সময় লেনদেন সেবা বন্ধ রাখতে হয় না।

<span style="color: #1D4ED8;">**Q69. Which testing level verifies interactions between integrated software components?**</span>
* A. Unit testing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Integration testing**</span>
* C. Stress testing
* D. Acceptance testing

> **ব্যাখ্যা:** **Integration testing** সফটওয়্যার টেস্টিংয়ের সেই স্তর যেখানে একাধিক একক মডিউল বা কম্পোনেন্টকে একসাথে যুক্ত করার পর তারা পরস্পরের সাথে সঠিকভাবে ডেটা আদান-প্রদান ও কাজ করছে কি না তা যাচাই করা হয়।
> **উদাহরণ:** কোনো ব্যাংকিং অ্যাপে Login মডিউল এবং Account Balance API আলাদাভাবে ঠিক কাজ করার পর, লগইন সফল হলে ব্যালেন্স সঠিকভাবে লোড হচ্ছে কি না তা পরীক্ষা করাই Integration testing।
> **অন্যান্য অপশনের কাজ:**
> * **Unit testing:** সফটওয়্যারের সবচেয়ে ছোট একক অংশ (যেমন একটি ফাংশন বা মেথড) বিচ্ছিন্নভাবে সঠিক কাজ করছে কি না তা পরীক্ষা করে।
> * **Stress testing:** স্বাভাবিক ধারণক্ষমতার চেয়ে অতিরিক্ত লোড চাপিয়ে সিস্টেমের সহনশীলতা ও ভেঙে পড়ার সীমা পরীক্ষা করে।
> * **Acceptance testing:** সফটওয়্যারটি ব্যবহারকারী বা ক্লায়েন্টের সব ব্যবসায়িক চাহিদা পূরণ করেছে কি না তা চূড়ান্তভাবে যাচাই করে।

<span style="color: #1D4ED8;">**Q70. Which development model emphasizes short iterations and frequent feedback?**</span>
* A. Waterfall
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Agile**</span>
* C. Big bang
* D. Pure maintenance

> **ব্যাখ্যা:** **Agile** সফটওয়্যার ডেভেলপমেন্ট মডেলে পুরো প্রজেক্ট একসাথে শেষ না করে **ছোট ছোট পুনরাবৃত্তি (short iterations/sprints)** আকারে কাজ করা হয় এবং প্রতিটি ধাপের পর গ্রাহকের কাছ থেকে **দ্রুত ফিডব্যাক** নিয়ে পরিবর্তন যুক্ত করা হয়।
> **উদাহরণ:** ২ সপ্তাহের প্রতিটি sprint শেষে ব্যাংকিং অ্যাপের একটি করে কার্যকর ফিচার (যেমন আগে ফান্ড ট্রান্সফার, পরে বিল পেমেন্ট) ক্লায়েন্টকে দেখিয়ে অনুমোদন নেওয়া Agile পদ্ধতির বৈশিষ্ট্য।
> **অন্যান্য অপশনের কাজ:**
> * **Waterfall:** একটি রৈখিক ও ধাপে ধাপে চলা মডেল—আগের ধাপ (যেমন Requirement Analysis) পুরোপুরি শেষ না করে পরের ধাপে যাওয়া যায় না এবং পরিবর্তন আনা কঠিন।
> * **Big bang:** সুনির্দিষ্ট পরিকল্পনা ছাড়াই সব কোড একসাথে লিখে ফেলা ও শেষে টেস্ট করা (ছোট প্রজেক্ট ছাড়া ঝুঁকিপূর্ণ)।
> * **Pure maintenance:** সফটওয়্যার ডেলিভারি হওয়ার পর শুধু বাগ ফিক্স ও রক্ষণাবেক্ষণ পর্যায়।

### Cloud Computing, AI/ML & Emerging Tech (5)

<span style="color: #1D4ED8;">**Q71. Which cloud service model provides virtual machines, storage, and networking resources on demand?**</span>
* A. SaaS
* B. PaaS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. IaaS**</span>
* D. DaaS

> **ব্যাখ্যা:** **IaaS (Infrastructure as a Service)** ক্লাউড মডেলে ক্লাউড প্রোভাইডার ইন্টারনেটের মাধ্যমে অন-ডিমান্ড ভার্চুয়াল মেশিন (VM), স্টোরেজ ডিস্ক ও ভার্চুয়াল নেটওয়ার্কিং সরবরাহ করে। ব্যবহারকারী নিজস্ব পছন্দমতো অপারেটিং সিস্টেম ও সফটওয়্যার ইনস্টল করে পরিচালনা করতে পারেন।
> **উদাহরণ:** AWS EC2, Google Compute Engine বা Azure Virtual Machines ব্যবহার করে সার্ভার ভাড়া নেওয়া হলো IaaS-এর উদাহরণ।
> **অন্যান্য অপশনের কাজ:**
> * **SaaS (Software as a Service):** সরাসরি ব্যবহারের জন্য সম্পূর্ণ তৈরি সফটওয়্যার ইন্টারনেটের মাধ্যমে দেয় (যেমন Gmail, Microsoft 365)।
> * **PaaS (Platform as a Service):** ডেভেলপারদের অ্যাপ তৈরি, রান ও ডিপ্লয় করার জন্য প্রস্তুত প্ল্যাটফর্ম ও রানটাইম দেয় (যেমন Heroku, Google App Engine); OS (Operating System) বা সার্ভার ম্যানেজ করতে হয় না।
> * **DaaS (Desktop as a Service):** ক্লাউড থেকে ব্যবহারকারীদের জন্য ভার্চুয়াল ডেস্কটপ পরিবেশ সরবরাহ করে (যেমন Amazon WorkSpaces)।

<span style="color: #1D4ED8;">**Q72. What is a hypervisor?**</span>
* A. Database engine
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Virtual machine manager**</span>
* C. Web browser
* D. Network cable

> **ব্যাখ্যা:** **Hypervisor** (যাকে **Virtual Machine Monitor/Manager বা VMM**-ও বলা হয়) হলো এমন একটি সফটওয়্যার বা ফার্মওয়্যার যা একটি ফিজিক্যাল সার্ভারের হার্ডওয়্যার রিসোর্স (CPU, RAM, Storage) ভাগ করে একাধিক **Virtual Machine (VM)** তৈরি ও পরিচালনা করে।
> **উদাহরণ:** ডেটা সেন্টারে সরাসরি হার্ডওয়্যারের ওপর চলা **Type 1 (Bare-metal)** হাইপারভাইজর হলো VMware ESXi, Microsoft Hyper-V ও KVM; আর Windows/Linux-এর ওপর চলা **Type 2 (Hosted)** হাইপারভাইজর হলো VirtualBox ও VMware Workstation।

<span style="color: #1D4ED8;">**Q73. Which algorithm is commonly used for classification?**</span>
* A. K-means
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Decision tree**</span>
* C. PCA
* D. Apriori

> **ব্যাখ্যা:** **Decision tree** হলো একটি জনপ্রিয় supervised machine learning অ্যালগরিদম, যা **classification** (শ্রেণিবিভাগ) ও regression উভয় কাজে ব্যবহৃত হয়। এটি ডেটার বৈশিষ্ট্য (features) অনুযায়ী গাছের শাখার মতো শর্ত তৈরি করে সিদ্ধান্ত নেয়।
> **উদাহরণ:** ব্যাংকের কোনো গ্রাহকের আয়, বয়স ও ক্রেডিট স্কোর দেখে তাকে ঋণ অনুমোদন দেওয়া হবে কি না (`Approved` / `Rejected`) তা শ্রেণিবিন্যাস করতে Decision tree ব্যবহার করা যায়।
> **অন্যান্য অপশনের কাজ:**
> * **K-means:** একটি unsupervised **clustering** অ্যালগরিদম, যা লেবেলবিহীন ডেটাকে K সংখ্যক দলে ভাগ করে।
> * **PCA (Principal Component Analysis):** উচ্চ-মাত্রিক ডেটার বৈশিষ্ট্য কমিয়ে আনার (**dimensionality reduction**) কৌশল।
> * **Apriori:** ডেটা মাইনিংয়ে **association rule learning**-এর জন্য ব্যবহৃত হয় (যেমন ক্রেতারা কোন পণ্যের সাথে কোন পণ্য বেশি কেনে)।

<span style="color: #1D4ED8;">**Q74. Which of the following is a type of artificial intelligence agent?**</span>
* A. Learning AI Agent
* B. Simple Reflex AI Agent
* C. Goal-Based AI Agent
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. All of the above**</span>

> **ব্যাখ্যা:** কৃত্রিম বুদ্ধিমত্তায় (AI) পরিবেশ থেকে সেন্সরের মাধ্যমে তথ্য নিয়ে অ্যাকচুয়েটরের মাধ্যমে কাজ করার ক্ষমতার ওপর ভিত্তি করে ৫ ধরনের AI এজেন্ট রয়েছে: **Simple Reflex Agent**, **Model-Based Reflex Agent**, **Goal-Based Agent**, **Utility-Based Agent** এবং **Learning Agent**। যেহেতু অপশন A, B এবং C তিনটিই স্বীকৃত AI এজেন্টের ধরন, তাই সঠিক উত্তর **All of the above**।
> **অপশনগুলোর সংক্ষিপ্ত পরিচয়:**
> * **Simple Reflex AI Agent:** অতীত না ভেবে কেবল বর্তমান অবস্থা দেখে পূর্বনির্ধারিত নিয়ম (`if-then`) অনুযায়ী কাজ করে (যেমন সাধারণ থার্মোস্ট্যাট)।
> * **Goal-Based AI Agent:** কাঙ্ক্ষিত লক্ষ্য (goal) অর্জনের জন্য ভবিষ্যৎ ফলাফল ভেবে সিদ্ধান্ত নেয় (যেমন GPS রুট ফাইন্ডার)।
> * **Learning AI Agent:** অতীত অভিজ্ঞতা ও ফিডব্যাক থেকে শিখে সময়ের সাথে নিজের পারফরম্যান্স উন্নত করে।

<span style="color: #1D4ED8;">**Q75. What is the form of Fuzzy logic?**</span>
* A. Two-valued logic
* B. Crisp set logic
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Many-valued logic**</span>
* D. Binary set logic

> **ব্যাখ্যা:** **Fuzzy logic** হলো একটি **Many-valued logic (বহু-মানবিশিষ্ট যুক্তি)**। প্রচলিত বাইনারি বা ক্রিস্প লজিকে কোনো বিবৃতি কেবল পুরোপুরি সত্য (`1`) অথবা পুরোপুরি মিথ্যা (`0`) হতে পারে; কিন্তু Fuzzy logic-এ সত্যতার মাত্রা `0` থেকে `1`-এর মধ্যে যেকোনো ভগ্নাংশ (যেমন `0.2`, `0.75`) হতে পারে।
> **উদাহরণ:** আধুনিক ওয়াশিং মেশিন বা এয়ার কন্ডিশনারে "তাপমাত্রা কিছুটা বেশি (0.65)" বা "কাপড় মাঝারি ময়লা (0.5)"—এ ধরনের বাস্তবসম্মত সিদ্ধান্ত নিতে Fuzzy logic ব্যবহৃত হয়।

### Mathematics & Analytical Ability (16)

<span style="color: #1D4ED8;">**Q76. In digital logic, what is the simplified output expression Y for a circuit defined by Y \= AB + AB' + A'B?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. A + B**</span>
* B. AB
* C. A' + B
* D. A xor B

> **ব্যাখ্যা:** বুলিয়ান অ্যালজেব্রার নিয়ম ব্যবহার করে রাশিটি ধাপে ধাপে সরল করা হলো:
> * **ধাপ ১ (প্রদত্ত রাশি):** $Y = AB + AB' + A'B$
> * **ধাপ ২ (প্রথম দুটি পদ থেকে $A$ কমন নেওয়া):**
>   $$Y = A(B + B') + A'B$$
> * **ধাপ ৩ (Complement law: $B + B' = 1$ ব্যবহার করে):**
>   $$Y = A(1) + A'B = A + A'B$$
> * **ধাপ ৪ (Absorption/Distributive law: $A + A'B = (A + A')(A + B) = 1 \cdot (A + B)$ ব্যবহার করে):**
>   $$Y = A + B$$
> * **সহজ যাচাই:** $(A, B) = (0,0)$ ছাড়া বাকি তিনটি ইনপুট `(0,1)`, `(1,0)`, `(1,1)`-এর জন্যই $Y=1$ হয়—যা সরাসরি **OR গেট (`A + B`)**।

<span style="color: #1D4ED8;">**Q77. For which value of k does the x² - 5x + k \= 0 have two square roots?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 3**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 6**</span>
* C. 9
* D. 12

> **ব্যাখ্যা:** প্রশ্নে `two square roots` বলতে মূলত **দুটি ভিন্ন বাস্তব মূল (two distinct real roots)** বোঝানো হয়েছে। ধাপে ধাপে সমাধান:
> * **ধাপ ১ (সমীকরণ তুলনা):** $x^2 - 5x + k = 0$ কে আদর্শ দ্বিঘাত সমীকরণ $ax^2 + bx + c = 0$-এর সাথে তুলনা করলে পাই: $a = 1, b = -5, c = k$।
> * **ধাপ ২ (নিশ্চায়ক বা Discriminant শর্ত):** দুটি ভিন্ন বাস্তব মূল থাকার শর্ত হলো $D = b^2 - 4ac > 0$।
>   $$\Rightarrow (-5)^2 - 4(1)(k) > 0 \Rightarrow 25 - 4k > 0 \Rightarrow 4k < 25 \Rightarrow k < 6.25$$
> * **ধাপ ৩ (অপশন যাচাই):**
>   * **$k = 3$ (A)** হলে $D = 25 - 12 = 13 > 0$ (দুটি ভিন্ন বাস্তব মূল পাওয়া যায়)।
>   * **$k = 6$ (B)** হলে $D = 25 - 24 = 1 > 0$ (দুটি ভিন্ন পূর্ণসংখ্যার মূল $x = 2, 3$ পাওয়া যায়)।
>   * **$k = 9$ (C)** বা **$12$ (D)** হলে $D < 0$ (কোনো বাস্তব মূল থাকে না)।
> * তাই গাণিতিকভাবে **A (3)** এবং **B (6)** উভয়ই শর্ত পূরণ করে (উত্তরপত্রেও দুটিই চিহ্নিত রয়েছে; তবে পূর্ণসংখ্যার মূল চাইলে $k = 6$ বিশেষভাবে উল্লেখযোগ্য)।

<span style="color: #1D4ED8;">**Q78. The sum of the interior angles of a pentagon is:**</span>
* A. 360
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 540**</span>
* C. 720
* D. 900

> **ব্যাখ্যা:** যেকোনো $n$-ভুজের (polygon) অভ্যন্তরীণ কোণগুলোর সমষ্টি নির্ণয়ের সূত্র হলো:
> $$\text{Sum of interior angles} = (n - 2) \times 180^\circ$$
> * **ধাপ ১:** একটি পঞ্চভুজের (Pentagon) বাহুর সংখ্যা $n = 5$।
> * **ধাপ ২:** সূত্রে মান বসিয়ে পাই,
>   $$(5 - 2) \times 180^\circ = 3 \times 180^\circ = 540^\circ$$
> * **অতিরিক্ত তথ্য:** চতুর্ভুজ ($n=4$) $= 360^\circ$, ষড়ভুজ ($n=6$) $= 720^\circ$।

<span style="color: #1D4ED8;">**Q79. A square is inscribed in a circle, and the circle is inscribed in another square. What percentage of the larger square's area is by the smaller square?**</span>
* A. 40%
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 50%**</span>
* C. 60%
* D. 75%

> **ব্যাখ্যা:** ধাপে ধাপে জ্যামিতিক সমাধান:
> * **ধাপ ১ (ব্যাসার্ধ ধরা):** ধরি বৃত্তটির ব্যাসার্ধ $= r$, তাহলে বৃত্তটির ব্যাস $= 2r$।
> * **ধাপ ২ (বড় বর্গের ক্ষেত্রফল):** যেহেতু বৃত্তটি বড় বর্গের ভেতরে অন্তর্লিখিত (inscribed), তাই বড় বর্গের এক বাহুর দৈর্ঘ্য বৃত্তের ব্যাসের সমান $= 2r$।
>   সুতরাং বড় বর্গের ক্ষেত্রফল $= (2r)^2 = 4r^2$।
> * **ধাপ ৩ (ছোট বর্গের ক্ষেত্রফল):** যেহেতু ছোট বর্গটি বৃত্তের ভেতরে অন্তর্লিখিত, তাই ছোট বর্গের কর্ণ (diagonal) বৃত্তের ব্যাসের সমান $= 2r$।
>   আমরা জানি, বর্গের ক্ষেত্রফল $= \frac{\text{কর্ণ}^2}{2} = \frac{(2r)^2}{2} = \frac{4r^2}{2} = 2r^2$।
> * **ধাপ ৪ (শতকরা হিসাব):**
>   $$\text{Percentage} = \frac{2r^2}{4r^2} \times 100\% = \frac{1}{2} \times 100\% = 50\%$$

<span style="color: #1D4ED8;">**Q80. What is the sum of 1 + 3 + 5 ..... + 21?**</span>
* A. 81
* B. 100
* C. 110
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 121**</span>

> **ব্যাখ্যা:** এটি ১ থেকে শুরু হওয়া ধারাবাহিক বিজোড় সংখ্যার সমান্তর ধারা। দুটি সহজ পদ্ধতিতে সমাধান:
> * **পদ্ধতি ১ (শর্টকাট সূত্র — প্রথম $n$-টি বিজোড় সংখ্যার যোগফল $= n^2$):**
>   * মোট পদসংখ্যা $n = \frac{\text{শেষ পদ} - \text{প্রথম পদ}}{\text{সাধারণ অন্তর}} + 1 = \frac{21 - 1}{2} + 1 = \frac{20}{2} + 1 = 11$টি।
>   * যোগফল $= n^2 = 11^2 = 121$।
> * **পদ্ধতি ২ (সমান্তর ধারার সাধারণ সূত্র):**
>   $$S = \frac{n}{2}(\text{প্রথম পদ} + \text{শেষ পদ}) = \frac{11}{2}(1 + 21) = \frac{11 \times 22}{2} = 11 \times 11 = 121$$

<span style="color: #1D4ED8;">**Q81. In a class of 40 candidates, 25 passed English and 22 passed Mathematics. If 5 failed both subjects, how many passed both subjects?**</span>
* A. 7
* B. 10
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 12**</span>
* D. 15

> **ব্যাখ্যা:** সেট তত্ত্বের সূত্র ব্যবহার করে ধাপে ধাপে সমাধান:
> * **ধাপ ১ (অন্তত একটি বিষয়ে পাস):** মোট পরীক্ষার্থী $= 40$ জন, এবং উভয় বিষয়ে ফেল করেছে $= 5$ জন।
>   সুতরাং অন্তত একটি বিষয়ে পাস করেছে $= 40 - 5 = 35$ জন, অর্থাৎ $n(E \cup M) = 35$।
> * **ধাপ ২ (উভয় বিষয়ে পাস নির্ণয়):** সেটের সূত্র অনুযায়ী,
>   $$n(E \cup M) = n(E) + n(M) - n(E \cap M)$$
>   এখানে ইংরেজিতে পাস $n(E) = 25$ এবং গণিতে পাস $n(M) = 22$।
>   $$\Rightarrow 35 = 25 + 22 - n(E \cap M)$$
>   $$\Rightarrow 35 = 47 - n(E \cap M)$$
>   $$\Rightarrow n(E \cap M) = 47 - 35 = 12\text{ জন}$$

<span style="color: #1D4ED8;">**Q82. Find the missing number: 5, 11, 23, 47, ..... ?**</span>
* A. 91
* B. 93
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 95**</span>
* D. 97

> **ব্যাখ্যা:** ধারাটির সংখ্যাগুলোর মধ্যকার সম্পর্ক বা প্যাটার্ন লক্ষ্য করি:
> * **ধাপ ১:** প্রতিটি সংখ্যাকে $2$ দিয়ে গুণ করে তার সাথে $1$ যোগ করলে পরবর্তী সংখ্যা পাওয়া যায় (অথবা পার্থক্যগুলো দ্বিগুণ করে বাড়ছে: $+6, +12, +24, +48$):
>   * $5 \times 2 + 1 = 10 + 1 = 11$
>   * $11 \times 2 + 1 = 22 + 1 = 23$
>   * $23 \times 2 + 1 = 46 + 1 = 47$
> * **ধাপ ২ (পরবর্তী সংখ্যা নির্ণয়):**
>   $$47 \times 2 + 1 = 94 + 1 = 95$$
> * (বিকল্পভাবে পার্থক্য ধরে: $47 + 48 = 95$।)

<span style="color: #1D4ED8;">**Q83. A boat can travel 60 km downstream in 5 hours and 42 km upstream in 6 hours. Find the speed of the boat in still?**</span>
* A. 5.2 km/h
* B. 2.9 km/h
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 9.5 km/h**</span>
* D. 2.5 km

> **ব্যাখ্যা:** নৌকা ও স্রোতের অঙ্কে ধাপে ধাপে সমাধান (প্রশ্নে `in still` বলতে স্থির পানিতে বা `in still water` বোঝানো হয়েছে):
> * **ধাপ ১ (অনুকূলে বেগ / Downstream speed):**
>   $$v_d = \frac{60\text{ km}}{5\text{ hours}} = 12\text{ km/h}$$
> * **ধাপ ২ (প্রতিকূলে বেগ / Upstream speed):**
>   $$v_u = \frac{42\text{ km}}{6\text{ hours}} = 7\text{ km/h}$$
> * **ধাপ ৩ (স্থির পানিতে নৌকার বেগ):**
>   $$\text{Speed in still water} = \frac{v_d + v_u}{2} = \frac{12 + 7}{2} = \frac{19}{2} = 9.5\text{ km/h}$$

<span style="color: #1D4ED8;">**Q84. The average of six numbers is 30. The average of the first four numbers is 25, and the average of the last three numbers is 35. What is the fourth number?**</span>
* A. 23
* B. 24
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 25**</span>
* D. 26

> **ব্যাখ্যা:** গড়ের অঙ্কটি ধাপে ধাপে সমাধান করা হলো:
> * **ধাপ ১:** ৬টি সংখ্যার মোট যোগফল $= 6 \times 30 = 180$।
> * **ধাপ ২:** প্রথম ৪টি সংখ্যার যোগফল $= 4 \times 25 = 100$।
> * **ধাপ ৩:** শেষ ৩টি সংখ্যার যোগফল $= 3 \times 35 = 105$।
> * **ধাপ ৪ (৪র্থ সংখ্যা নির্ণয়):** লক্ষ্য করলে দেখা যায়, প্রথম ৪টি ও শেষ ৩টি সংখ্যা মিলে মোট $4 + 3 = 7$টি সংখ্যা যোগ হয়েছে—অর্থাৎ **৪র্থ সংখ্যাটি দুইবার** গোনা হয়েছে। তাই,
>   $$\text{4th number} = (100 + 105) - 180 = 205 - 180 = 25$$

<span style="color: #1D4ED8;">**Q85. The difference between compound interest and simple interest on a sum for 2 years at 10% per annum is 100 taka. If compound interest is calculated annually, what is the principal?**</span>
* A. 5,000 taka
* B. 8,000 taka
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 10,000 taka**</span>
* D. 12,000 taka

> **ব্যাখ্যা:** ২ বছরের চক্রবৃদ্ধি ও সরল মুনাফার পার্থক্য থেকে মূলধন নির্ণয়ের দুটি পদ্ধতি:
> * **পদ্ধতি ১ (সরাসরি শর্টকাট সূত্র):** ২ বছরের জন্য $\text{CI} - \text{SI} = P \left(\frac{r}{100}\right)^2$
>   * দেওয়া আছে পার্থক্য $= 100$ টাকা, সুদের হার $r = 10\%$।
>   * $100 = P \left(\frac{10}{100}\right)^2 = P \times (0.1)^2 = 0.01 P$
>   * $\Rightarrow P = \frac{100}{0.01} = 10,000$ টাকা।
> * **পদ্ধতি ২ (শতকরা হিসাব):** ১০% হারে ২ বছরে সরল মুনাফা $= 10\% + 10\% = 20\%$ এবং চক্রবৃদ্ধি মুনাফা $= 10 + 10 + \frac{10 \times 10}{100} = 21\%$। পার্থক্য $= 21\% - 20\% = 1\%$। অর্থাৎ মূলধনের $1\% = 100$ টাকা হলে, $100\% = 10,000$ টাকা।

<span style="color: #1D4ED8;">**Q86. A father is three times as old as his son. After 12 years, he will be twice as old as his son. What is the son's present age?**</span>
* A. 10 years
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 12 years**</span>
* C. 14 years
* D. 16 years

> **ব্যাখ্যা:** সমীকরণ গঠন করে ধাপে ধাপে সমাধান:
> * **ধাপ ১ (বর্তমান বয়স ধরা):** ধরি, পুত্রের বর্তমান বয়স $= x$ বছর। তাহলে পিতার বর্তমান বয়স $= 3x$ বছর।
> * **ধাপ ২ (১২ বছর পরের শর্ত):** ১২ বছর পর পুত্রের বয়স হবে $(x + 12)$ এবং পিতার বয়স হবে $(3x + 12)$। প্রশ্নমতে,
>   $$3x + 12 = 2(x + 12)$$
> * **ধাপ ৩ (সমাধান):**
>   $$3x + 12 = 2x + 24$$
>   $$\Rightarrow 3x - 2x = 24 - 12 \Rightarrow x = 12\text{ বছর}$$
> * **যাচাই:** বর্তমানে পুত্র ১২ ও পিতা ৩৬ বছর; ১২ বছর পর পুত্র ২৪ ও পিতা ৪৮ বছর (ঠিক দ্বিগুণ)।

<span style="color: #1D4ED8;">**Q87. A shopkeeper marks an article 40% above its cost price and then allows a 15% discount on the marked price. What is the profit percentage?**</span>
* A. 15%
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 19%**</span>
* C. 25%
* D. 40%

> **ব্যাখ্যা:** ক্রয়মূল্য (Cost Price) `100` টাকা ধরে ধাপে ধাপে সমাধান:
> * **ধাপ ১ (লিখিত মূল্য / Marked Price):** ক্রয়মূল্য $= 100$ টাকা হলে, ৪০% বেশি লিখিত মূল্য $= 100 + 40 = 140$ টাকা।
> * **ধাপ ২ (ছাড় / Discount):** লিখিত মূল্যের ওপর ১৫% ছাড় $= 140 \times \frac{15}{100} = 21$ টাকা।
> * **ধাপ ৩ (বিক্রয়মূল্য / Selling Price):** বিক্রয়মূল্য $= 140 - 21 = 119$ টাকা।
> * **ধাপ ৪ (শতকরা লাভ):** লাভ $= 119 - 100 = 19$ টাকা, অর্থাৎ **১৯%**।
> * **শর্টকাট সূত্র:** $x - y - \frac{xy}{100} = 40 - 15 - \frac{40 \times 15}{100} = 25 - 6 = 19\%$।

<span style="color: #1D4ED8;">**Q88. In an office, the ratio of male to female employees is 5:3. After 12 female employees join, the ratio becomes 5:4. How many employees were there originally?**</span>
* A. 72
* B. 84
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 96**</span>
* D. 108

> **ব্যাখ্যা:** অনুপাতের অঙ্কটি ধাপে ধাপে সমাধান করা হলো:
> * **ধাপ ১ (শুরুর সংখ্যা ধরা):** ধরি, শুরুতে পুরুষ কর্মী $= 5x$ জন এবং নারী কর্মী $= 3x$ জন। সুতরাং শুরুতে মোট কর্মী $= 5x + 3x = 8x$ জন।
> * **ধাপ ২ (১২ জন নারী যোগ দেওয়ার পর):** নতুন শর্তানুযায়ী,
>   $$\frac{5x}{3x + 12} = \frac{5}{4}$$
> * **ধাপ ৩ (সমাধান):** বজ্রগুণন করে পাই,
>   $$20x = 5(3x + 12) \Rightarrow 20x = 15x + 60 \Rightarrow 5x = 60 \Rightarrow x = 12$$
> * **ধাপ ৪ (শুরুতে মোট কর্মী):** $8x = 8 \times 12 = 96$ জন।
> * **সহজ ট্রিক:** পুরুষের অনুপাত দুই ক্ষেত্রেই `5` অপরিবর্তিত আছে, আর নারীর অনুপাত `3` থেকে `4` (১ ভাগ বেড়েছে)। অর্থাৎ $1\text{ ভাগ} = 12$ হলে, শুরুর $5 + 3 = 8\text{ ভাগ} = 8 \times 12 = 96$ জন।

<span style="color: #1D4ED8;">**Q89. If a + b \= 10 and a² + b² \= 58 what is the value of (a - b)²?**</span>
* A. 12
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 16**</span>
* C. 21
* D. 42

> **ব্যাখ্যা:** বীজগণিতের সূত্র ব্যবহার করে ধাপে ধাপে সমাধান:
> * **ধাপ ১ (প্রদত্ত মান):** $a + b = 10$ এবং $a^2 + b^2 = 58$।
> * **ধাপ ২ ($2ab$-এর মান বের করা):** আমরা জানি, $(a + b)^2 = a^2 + b^2 + 2ab$
>   $$\Rightarrow 10^2 = 58 + 2ab \Rightarrow 100 = 58 + 2ab \Rightarrow 2ab = 100 - 58 = 42$$
> * **ধাপ ৩ ($(a - b)^2$ নির্ণয়):**
>   $$(a - b)^2 = a^2 + b^2 - 2ab = 58 - 42 = 16$$
> * **বিকল্প শর্টকাট:** $(a + b)^2 + (a - b)^2 = 2(a^2 + b^2) \Rightarrow 100 + (a - b)^2 = 2(58) = 116 \Rightarrow (a - b)^2 = 16$।

<span style="color: #1D4ED8;">**Q90. If log x \= 2 and log y \= 3 then log (x²y) is:**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 7**</span>
* B. 8
* C. 10
* D. 12

> **ব্যাখ্যা:** লগারিদমের গুণ ও ঘাতের সূত্র ব্যবহার করে ধাপে ধাপে সমাধান:
> * **ধাপ ১ (লগারিদমের সূত্র):** $\log(AB) = \log A + \log B$ এবং $\log(A^n) = n \log A$।
> * **ধাপ ২ (রাশি ভাঙা):**
>   $$\log(x^2 y) = \log(x^2) + \log(y) = 2\log x + \log y$$
> * **ধাপ ৩ (মান বসানো):** দেওয়া আছে $\log x = 2$ এবং $\log y = 3$।
>   $$\Rightarrow 2(2) + 3 = 4 + 3 = 7$$

<span style="color: #1D4ED8;">**Q91. If the difference between the squares of two natural numbers is 15. What is the sum of the squares of the two numbers?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 113**</span>
* B. 116
* C. 225
* D. 240

> **ব্যাখ্যা:** দুটি স্বাভাবিক সংখ্যার (natural numbers: $1, 2, 3, \dots$) বর্গের পার্থক্য ১৫ হলে তাদের বর্গের সমষ্টি ধাপে ধাপে নির্ণয় করা হলো:
> * **ধাপ ১ (সমীকরণ):** ধরি বড় সংখ্যাটি $a$ ও ছোট সংখ্যাটি $b$ ($a > b \ge 1$)।
>   $$a^2 - b^2 = 15 \Rightarrow (a + b)(a - b) = 15$$
> * **ধাপ ২ ($15$-এর উৎপাদক বিশ্লেষণ):** $15$-কে দুটি ধনাত্মক পূর্ণসংখ্যার গুণফল হিসেবে দুটি উপায়ে লেখা যায়:
>   * **সম্ভাবনা ১:** $a - b = 1$ এবং $a + b = 15$। যোগ করে পাই $2a = 16 \Rightarrow a = 8$ এবং $b = 7$।
>     তাহলে বর্গের সমষ্টি: $a^2 + b^2 = 8^2 + 7^2 = 64 + 49 = 113$।
>   * **সম্ভাবনা ২:** $a - b = 3$ এবং $a + b = 5 \Rightarrow a = 4, b = 1$। তখন $a^2 + b^2 = 16 + 1 = 17$ (যা অপশনে নেই)।
> * যেহেতু অপশনে `113` রয়েছে, তাই সঠিক উত্তর **113**।

### General Knowledge — Bangladesh Affairs (5)

<span style="color: #1D4ED8;">**Q92. The President of the 81st Session of the United Nations General Assembly was from which country?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. South Africa**</span>
* B. Portugal
* C. South Korea
* D. Bangladesh

<span style="color: #1D4ED8;">**Q93. In which year was the Tk 1000 bank note introduced in Bangladesh?**</span>
* A. 2006
* B. 2007
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 2008**</span>
* D. 2009

<span style="color: #1D4ED8;">**Q94. Ety Khatun is a Bangladeshi sportsperson associated with which sports?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Archery**</span>
* B. Athletics
* C. Shooting
* D. Boxing

<span style="color: #1D4ED8;">**Q95. Which district of Bangladesh is Char Jongli located in?**</span>
* A. Patuakhali
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Bhola**</span>
* C. Barguna
* D. Noakhali

<span style="color: #1D4ED8;">**Q96. Which numbered General Election was held in Bangladesh in 2026?**</span>
* A. 11th
* B. 12th
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 13th**</span>
* D. 14th

### General Knowledge — International Affairs & Current Affairs (4)

<span style="color: #1D4ED8;">**Q97. Usain Bolt is from which country?**</span>
* A. Bahamas
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Jamaica**</span>
* C. Grenada
* D. Barbados

<span style="color: #1D4ED8;">**Q98. Which two country is hosting FIFA ASEAN Cup 2026?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Indonesia and Hongkong**</span>
* B. Philippines and Hongkong
* C. Malaysia and Indonesia
* D. Philippines and Indonesia

<span style="color: #1D4ED8;">**Q99. Which famous concept was proposed by Satoshi Nakamoto?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Bitcoin**</span>
* B. Lite Coin
* C. Doge Coin
* D. Polkadot

<span style="color: #1D4ED8;">**Q100. What is the full form of QR Code?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Quick Response Code**</span>
* B. Quick Read Code
* C. Quality Response Code
* D. Quick Record Code

> **ব্যাখ্যা:** **QR Code**-এর পূর্ণরূপ হলো **Quick Response Code**। ১৯৯৪ সালে জাপানের Denso Wave কোম্পানির মাসাহিরো হারা ও তাঁর দল প্রচলিত ১ডি বারকোডের চেয়ে দ্রুত স্ক্যানযোগ্য এবং অনেক বেশি তথ্য ধারণক্ষম ২ডি ম্যাট্রিক্স বারকোড হিসেবে এটি উদ্ভাবন করেন।
> **উদাহরণ:** বাংলা QR বা ব্যাংকের মোবাইল অ্যাপ দিয়ে দোকানে পেমেন্ট করার সময় স্ক্যান করলে মুহূর্তেই মার্চেন্টের অ্যাকাউন্ট নম্বর ও তথ্য লোড হয়ে যায়।

---

## 3. Officer (IT) - 27.07.2026 — 100 Questions

### Programming Languages & OOP (6)

<span style="color: #1D4ED8;">**Q1. Object-Oriented Programming (OOP) is based on:**</span>
* A. Functions only
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Objects and Classes**</span>
* C. Variables only
* D. Database Tables

> **ব্যাখ্যা:** **Object-Oriented Programming (OOP)** এমন একটি প্রোগ্রামিং পদ্ধতি যা **Objects এবং Classes**-এর ওপর ভিত্তি করে গড়ে উঠেছে। এখানে বাস্তব বিশ্বের যেকোনো কিছুকে `Class` (নকশা) ও `Object` (বাস্তব উপাদান) হিসেবে চিন্তা করে ডেটা (Attributes) ও কাজ (Methods)-কে একসাথে গুছিয়ে রাখা হয়। **উদাহরণ:** ব্যাংকিং সফটওয়্যারে `BankAccount` হলো একটি Class, আর গ্রাহক রহিম ও করিমের অ্যাকাউন্ট দুটি হলো আলাদা Object।

> **অন্যান্য অপশনের কাজ:**
> * **Functions only:** শুধু ফাংশনের ওপর ভিত্তি করে গড়ে ওঠে **Procedural Programming** (যেমন C)।
> * **Database Tables:** ডেটা সংরক্ষণের কাঠামো হলো Relational Database (SQL (Structured Query Language)), প্রোগ্রামিং প্যারাডাইম নয়।

<span style="color: #1D4ED8;">**Q2. Which Java keyword is used to allocate memory and create a new object?**</span>
* A. class
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. new**</span>
* C. delete
* D. malloc

> **ব্যাখ্যা:** Java প্রোগ্রামিংয়ে নতুন কোনো অবজেক্ট তৈরি করতে এবং **Heap Memory**-তে তার জন্য জায়গা বরাদ্দ (Allocate) করতে **`new`** কিওয়ার্ড ব্যবহার করা হয়। এটি অবজেক্ট তৈরির পর ক্লাসের Constructor-কে কল করে। **উদাহরণ:** `Account acc = new Account();` লিখলে মেমোরিতে একটি নতুন `Account` অবজেক্ট তৈরি হয়।

> **অন্যান্য অপশনের কাজ:**
> * **class:** নতুন একটি ক্লাসের নকশা বা সংজ্ঞা ঘোষণা করতে ব্যবহৃত হয়, অবজেক্ট তৈরি করতে নয়।
> * **delete:** C++ ভাষায় ডায়নামিক মেমোরি মুক্ত করতে ব্যবহৃত হয়; Java-তে অপ্রয়োজনীয় অবজেক্ট স্বয়ংক্রিয়ভাবে **Garbage Collector** মুছে দেয়, `delete` কিওয়ার্ড নেই।
> * **malloc:** C ভাষায় ডায়নামিকভাবে মেমোরি বরাদ্দ করার একটি ফাংশন।

<span style="color: #1D4ED8;">**Q3. Which loop is guaranteed to execute at least once?**</span>
* A. for
* B. while
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. do...while**</span>
* D. None of the above

> **ব্যাখ্যা:** প্রোগ্রামিংয়ে **`do...while`** হলো একটি **Exit-controlled loop**, অর্থাৎ এখানে প্রথমে লুপের ভেতরের কোড ব্লকটি একবার চালানো হয় এবং **তারপর** শর্ত (`while` condition) পরীক্ষা করা হয়। তাই শর্ত শুরু থেকেই মিথ্যা হলেও লুপটি **কমপক্ষে একবার** চলবেই। **উদাহরণ:** এটিএম মেশিনে ইউজারকে অন্তত একবার মেনু বা পিন দেওয়ার অপশন দেখানো, তারপর ইউজার "Exit" না চাপলে পুনরায় দেখানো—এক্ষেত্রে `do...while` আদর্শ।

> **অন্যান্য অপশনের কাজ:**
> * **for:** এটি Entry-controlled loop; শুরুতেই শর্ত যাচাই করে, তাই শর্ত মিথ্যা হলে একবারও চলে না (নির্দিষ্ট সংখ্যক বার চালানোর জন্য ব্যবহৃত)।
> * **while:** এটিও Entry-controlled loop; শর্ত সত্য না হলে বডির ভেতরে ঢোকেই না।

<span style="color: #1D4ED8;">**Q4. An object is an instance of a:**</span>
* A. Method
* B. Variable
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Class**</span>
* D. Package

> **ব্যাখ্যা:** OOP-তে **Object** হলো একটি **Class**-এর বাস্তব রূপ বা **Instance**। `Class` হলো কেবল একটি ছাঁচ বা ব্লুপ্রিন্ট (যেখানে কী কী বৈশিষ্ট্য ও কাজ থাকবে তা লেখা থাকে), আর সেই Class ব্যবহার করে মেমোরিতে যে আসল সত্তা তৈরি হয় তা-ই `Object`। **উদাহরণ:** বাড়ি তৈরির নকশা হলো `Class`, আর সেই একই নকশা দেখে তৈরি করা আলাদা আলাদা বাড়ি হলো `Object`।

> **অন্যান্য অপশনের কাজ:**
> * **Method:** ক্লাস বা অবজেক্টের ভেতরে লেখা ফাংশন, যা অবজেক্টের আচরণ বা কাজ নির্ধারণ করে (যেমন `deposit()`)।
> * **Variable:** মেমোরিতে কোনো মান বা ডেটা ধরে রাখার নামযুক্ত স্থান।
> * **Package:** সম্পর্কিত একাধিক ক্লাস ও ইন্টারফেসকে একসাথে গুছিয়ে রাখার ফোল্ডার বা নেমস্পেস।

<span style="color: #1D4ED8;">**Q5. Which keyword is used to include classes from another package?**</span>
* A. include
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. import**</span>
* C. using
* D. package

> **ব্যাখ্যা:** Java (এবং Python)-এর মতো ভাষায় অন্য কোনো প্যাকেজ বা মডিউলে থাকা ক্লাস নিজের কোডে ব্যবহার করার জন্য **`import`** কিওয়ার্ড ব্যবহৃত হয়। **উদাহরণ:** Java-তে ইউজারের কাছ থেকে ইনপুট নিতে `java.util` প্যাকেজের `Scanner` ক্লাস আনতে লিখতে হয়: `import java.util.Scanner;`।

> **অন্যান্য অপশনের কাজ:**
> * **include:** C/C++ প্রোগ্রামিংয়ে হেডার ফাইল যুক্ত করতে (`#include <stdio.h>`) এবং PHP (Hypertext Preprocessor)-তে ফাইল যুক্ত করতে ব্যবহৃত হয়।
> * **using:** C# (যেমন `using System;`) এবং C++ (`using namespace std;`)-এ নেমস্পেস যুক্ত করতে ব্যবহৃত হয়।
> * **package:** Java-তে বর্তমান ফাইলটি কোন প্যাকেজের অংশ তা ঘোষণা (Declare) করতে ফাইলের একদম শুরুতে লেখা হয় (`package com.bank.app;`), অন্য প্যাকেজ ইমপোর্ট করতে নয়।

<span style="color: #1D4ED8;">**Q6. Which keyword is used to define a function in Python?**</span>
* A. function
* B. define
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. def**</span>
* D. func

> **ব্যাখ্যা:** Python প্রোগ্রামিং ভাষায় যেকোনো ফাংশন (Function) তৈরি বা সংজ্ঞায়িত করার জন্য **`def`** কিওয়ার্ড ব্যবহার করা হয়। **উদাহরণ:** ব্যাংক অ্যাকাউন্টের সুদ হিসাব করার একটি পাইথন ফাংশন:
> `def calc_interest(balance, rate):`
> `    return balance * rate`

> **অন্যান্য অপশনের কাজ:**
> * **function:** এটি JavaScript এবং PHP (Hypertext Preprocessor)-তে ফাংশন লেখার কিওয়ার্ড, Python-এ নয়।
> * **func:** এটি Go (Golang) এবং Swift ভাষায় ফাংশন লেখার কিওয়ার্ড।
> * **define:** Python-এ এমন কোনো কিওয়ার্ড নেই (C/C++-এ `#define` ম্যাক্রো তৈরি করতে ব্যবহৃত হয়)।

### Data Structures, Algorithms & Theory of Computation (2)

<span style="color: #1D4ED8;">**Q7. Which traversal of a Binary Search Tree (BST) visits the nodes in ascending order?**</span>
* A. Preorder Traversal
* B. Preorder Inorder
* C. Level-order Traversal
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Inorder Traversal**</span>

> **ব্যাখ্যা:** Binary Search Tree (BST)-এর নিয়ম হলো: বাম সাব-ট্রি-র সব মান রুটের চেয়ে ছোট এবং ডান সাব-ট্রি-র সব মান রুটের চেয়ে বড়। তাই **Inorder Traversal** (**Left $\to$ Root $\to$ Right**) করলে নোডগুলো সবসময় ছোট থেকে বড় (**Ascending Order**) ক্রমে পাওয়া যায়। **উদাহরণ:** একটি BST-এর Root যদি `20`, বাম child `10` এবং ডান child `30` হয়, তবে Inorder Traversal করলে ফলাফল আসবে `10, 20, 30`।

> **অন্যান্য অপশনের কাজ:**
> * **Preorder Traversal:** প্রথমে **Root $\to$ Left $\to$ Right** ভিজিট করে (উপরের উদাহরণে `20, 10, 30`); এটি ট্রি-র কপি তৈরি করতে কাজে লাগে।
> * **Preorder Inorder:** এটি একটি ভুল/অস্বাভাবিক অপশন (সম্ভবত প্রশ্নপত্রে Postorder-এর জায়গায় টাইপো হয়েছে; প্রকৃত **Postorder Traversal** হলো **Left $\to$ Right $\to$ Root**)।
> * **Level-order Traversal:** ট্রি-কে স্তরে স্তরে (উপর থেকে নিচে, বাম থেকে ডানে) ভিজিট করে, যা BFS (Breadth-First Search) ব্যবহার করে।

<span style="color: #1D4ED8;">**Q8. What is the term commonly used for inserting a new node at the beginning of a singly linked list?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. O(1)**</span>
* B. O(log n)
* C. O(n)
* D. O(n²)

> **ব্যাখ্যা:** (দ্রষ্টব্য: প্রশ্নে Time Complexity-র কথা জানতে চাওয়া হয়েছে)। একটি **Singly Linked List**-এর শুরুতে (Head-এ) নতুন কোনো নোড যুক্ত করতে পুরো লিস্ট ঘুরে দেখতে হয় না—শুধু নতুন নোডের `next` পয়েন্টারে বর্তমান `head`-এর ঠিকানা বসিয়ে `head`-কে নতুন নোডে নিয়ে এলেই কাজ শেষ। ইনপুট সাইজ $n$ যত বড়ই হোক না কেন, এতে সমান ও ধ্রুব সংখ্যক ধাপ লাগে, তাই এর Time Complexity হলো **$O(1)$** (Constant Time)। **উদাহরণ:** লাইনের সবার সামনে একজনকে দাঁড় করিয়ে দেওয়া—পিছনে ১০ জন থাকুক বা ১০ হাজার জন, সময় একই লাগে।

> **অন্যান্য অপশনের কাজ:**
> * **O(log n):** প্রতি ধাপে সমস্যা অর্ধেক হয়ে যাওয়ার সময় জটিলতা (যেমন সাজানো অ্যারেতে Binary Search)।
> * **O(n):** প্রতিটি উপাদান একবার করে দেখতে হলে (যেমন Linked List-এর শেষে ইনসার্ট করতে যদি tail পয়েন্টার না থাকে বা কোনো মান খুঁজতে)।
> * **O(n²):** নেস্টেড লুপের মতো প্রতিটি উপাদানের জন্য বাকি সবার সাথে তুলনা করলে (যেমন Bubble Sort)।

### Web Technologies & APIs (2)

<span style="color: #1D4ED8;">**Q9. Which markup language is primarily used to create the structure of a web page?**</span>
* A. CSS
* B. JavaScript
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. HTML**</span>
* D. PHP

> **ব্যাখ্যা:** একটি ওয়েবপেজের মূল কাঠামো (Structure)—যেমন শিরোনাম, অনুচ্ছেদ, ছবি, টেবিল ও লিংক—তৈরি করার জন্য **HTML (HyperText Markup Language)** ব্যবহৃত হয়। এটি কোনো প্রোগ্রামিং ল্যাঙ্গুয়েজ নয়, বরং ট্যাগ-ভিত্তিক মার্কআপ ল্যাঙ্গুয়েজ। **উদাহরণ:** একটি বাড়ির সাথে তুলনা করলে ইট-বালুর মূল কাঠামো হলো **HTML**, রঙ-সাজসজ্জা হলো CSS, আর লাইট-ফ্যান-লিফটের কার্যকারিতা হলো JavaScript।

> **অন্যান্য অপশনের কাজ:**
> * **CSS (Cascading Style Sheets):** HTML (HyperText Markup Language) দিয়ে তৈরি কাঠামোকে সুন্দর রঙ, ফন্ট, লেআউট ও ডিজাইন (Styling) দেয়।
> * **JavaScript:** ওয়েবপেজে ডায়নামিক আচরণ ও ইন্টারঅ্যাক্টিভিটি (যেমন বাটন ক্লিকে ভ্যালিডেশন বা ডেটা আপডেট) যোগ করে।
> * **PHP (Hypertext Preprocessor):** একটি সার্ভার-সাইড স্ক্রিপ্টিং ভাষা, যা সার্ভার থেকে ডেটাবেস প্রসেস করে HTML (HyperText Markup Language) পেজ তৈরি করে পাঠায়।

<span style="color: #1D4ED8;">**Q10. Which HTML tag is used to create a hyperlink (link) to another web page?**</span>
* A. <img>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. <a>**</span>
* C. <link>
* D. <href>

> **ব্যাখ্যা:** HTML-এ এক ওয়েবপেজ থেকে অন্য ওয়েবপেজে যাওয়ার ক্লিকেবল লিংক (**Hyperlink**) তৈরি করতে **`<a>`** (Anchor) ট্যাগ ব্যবহার করা হয় এবং এর `href` অ্যাট্রিবিউটে গন্তব্য ঠিকানা দেওয়া হয়। **উদাহরণ:** `<a href="https://www.bb.org.bd">Bangladesh Bank</a>` লিখলে ওয়েবপেজে ক্লিকযোগ্য লিংক তৈরি হয়।

> **অন্যান্য অপশনের কাজ:**
> * **`<img>`:** ওয়েবপেজে ছবি (Image) প্রদর্শন করার জন্য ব্যবহৃত ট্যাগ।
> * **`<link>`:** পেজের `<head>` অংশে বসে বাহ্যিক রিসোর্স (যেমন CSS (Cascading Style Sheets) স্টাইলশিট বা ফ্যাভিকন) পেজের সাথে যুক্ত করতে, এটি ক্লিকেবল হাইপারলিংক বানায় না।
> * **`<href>`:** এটি কোনো HTML (HyperText Markup Language) ট্যাগই নয়; `href` হলো `<a>` বা `<link>` ট্যাগের ভেতরে ব্যবহৃত একটি Attribute।

### Computer Networks & Data Communication (9)

<span style="color: #1D4ED8;">**Q11. A bank employee uses Microsoft Outlook to receive emails. Which protocol downloads emails to the local computer and usually removes them from the mail server?**</span>
* A. SMTP
* B. IMAP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. POP3**</span>
* D. SNMP

> **ব্যাখ্যা:** **POP3 (Post Office Protocol version 3)** ইমেইল গ্রহণ (Receive) করার একটি প্রোটোকল, যা সার্ভার থেকে ইমেইলগুলো ব্যবহারকারীর লোকাল কম্পিউটারে ডাউনলোড করে নেয় এবং সাধারণত সার্ভার থেকে মুছে ফেলে (ডিফল্ট সেটিংসে)। ফলে অফলাইনেও ডাউনলোড করা ইমেইল পড়া যায়, কিন্তু অন্য ডিভাইস থেকে সেই ইমেইল আর দেখা যায় না। **উদাহরণ:** অফিসের নির্দিষ্ট একটি পিসিতে Outlook কনফিগার করে সব মেইল পিসির হার্ডডিস্কে নামিয়ে রাখলে POP3 ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **SMTP (Simple Mail Transfer Protocol):** ইমেইল পাঠানোর (Send) কাজে ব্যবহৃত প্রোটোকল।
> * **IMAP (Internet Message Access Protocol):** ইমেইল সার্ভারেই সংরক্ষিত রাখে এবং সব ডিভাইসে (ফোন, ল্যাপটপ, ওয়েব) সিঙ্ক (Sync) করে দেখায়।
> * **SNMP (Simple Network Management Protocol):** এটি ইমেইল প্রোটোকল নয়; রাউটার, সুইচ বা সার্ভারের নেটওয়ার্ক অবস্থা পর্যবেক্ষণের প্রোটোকল।

<span style="color: #1D4ED8;">**Q12. Which network device connects multiple computers within a Local Area Network?**</span>
* A. Modem
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Switch**</span>
* C. Scanner
* D. Printer

> **ব্যাখ্যা:** **Switch** হলো একটি নেটওয়ার্কিং ডিভাইস (OSI Layer 2), যা একটি **Local Area Network (LAN)**-এর ভেতর একাধিক কম্পিউটার, প্রিন্টার ও সার্ভারকে কেবলের মাধ্যমে পরস্পরের সাথে যুক্ত করে। এটি **MAC Address Table** ব্যবহার করে বুদ্ধিমত্তার সাথে শুধু নির্দিষ্ট প্রাপক ডিভাইসেই ডেটা ফ্রেম পাঠায়। **উদাহরণ:** একটি ব্যাংক শাখার ২০টি কাউন্টার পিসি ও শাখা সার্ভারকে এক নেটওয়ার্কে যুক্ত করতে ২৪-পোর্টের নেটওয়ার্ক Switch ব্যবহার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Modem (Modulator-Demodulator):** টেলিফোন/ফাইবার/কেবল লাইনের সিগন্যালকে কম্পিউটারের উপযোগী ডিজিটাল ডেটায় রূপান্তর করে ইন্টারনেটের সাথে যুক্ত করে।
> * **Scanner:** কাগজের ডকুমেন্ট বা ছবিকে স্ক্যান করে কম্পিউটারে ডিজিটাল ইমেজ/PDF হিসেবে নেয় (Input Device)।
> * **Printer:** কম্পিউটারের ডিজিটাল ডকুমেন্ট কাগজে ছাপায় (Output Device)।

<span style="color: #1D4ED8;">**Q13. What is the primary function of Network Address Translation (NAT)?**</span>
* A. Encrypt network traffic
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Convert private IP addresses into public IP addresses**</span>
* C. Assign MAC addresses
* D. Block viruses

> **ব্যাখ্যা:** **NAT (Network Address Translation)** রাউটার বা ফায়ারওয়ালের একটি গুরুত্বপূর্ণ কাজ, যা অফিস বা বাসার ভেতরের **Private IP** ঠিকানাগুলোকে (যেমন `192.168.x.x`, `10.x.x.x`) ইন্টারনেটে পাঠানোর সময় একটি **Public IP** ঠিকানায় রূপান্তর করে দেয়। এর ফলে হাজার হাজার ডিভাইস মাত্র একটি বা কয়েকটি Public IP ব্যবহার করে ইন্টারনেট চালাতে পারে এবং IPv4 ঠিকানার সাশ্রয় হয়। **উদাহরণ:** ব্যাংকের একটি শাখায় ৫০টি কম্পিউটারের প্রাইভেট আইপি থাকলেও শাখার রাউটার NAT ব্যবহার করে আইএসপি-র দেওয়া একটি পাবলিক আইপির মাধ্যমে সবগুলোকে হেড অফিস বা ইন্টারনেটে যুক্ত করে।

> **অন্যান্য অপশনের কাজ:**
> * **Encrypt network traffic:** ডেটা গোপন করতে এনক্রিপ্ট করে VPN (IPsec/WireGuard) বা HTTPS/TLS।
> * **Assign MAC (Media Access Control) addresses:** MAC ঠিকানা ডিভাইসের নেটওয়ার্ক কার্ড (NIC) তৈরির সময়ই নির্মাতা কোম্পানি স্থায়ীভাবে দিয়ে দেয়।
> * **Block viruses:** ভাইরাস শনাক্ত ও ব্লক করে Antivirus, IPS (Intrusion Prevention System) বা Next-Gen Firewall।

<span style="color: #1D4ED8;">**Q14. Which technique allows subnets of different sizes within the same network?**</span>
* A. NAT
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. VLSM**</span>
* C. VLAN
* D. STP

> **ব্যাখ্যা:** **VLSM (Variable Length Subnet Mask)** হলো এমন একটি সাবনেটিং পদ্ধতি, যার মাধ্যমে একই মূল নেটওয়ার্ককে প্রয়োজন অনুযায়ী **ভিন্ন ভিন্ন আকারের (Size)** সাবনেটে ভাগ করা যায়। এতে বড় শাখায় বেশি IP এবং পয়েন্ট-টু-পয়েন্ট লিংকে মাত্র ২টি IP বরাদ্দ দিয়ে মূল্যবান IP অ্যাড্রেসের অপচয় কমানো যায়। **উদাহরণ:** হেড অফিসের জন্য `/24` (২৫৪টি হোস্ট), ছোট শাখার জন্য `/27` (৩০টি হোস্ট) এবং দুটি রাউটারের সংযোগের জন্য `/30` (২টি হোস্ট) ব্যবহার করা হলো VLSM।

> **অন্যান্য অপশনের কাজ:**
> * **NAT (Network Address Translation):** Private IP (Internet Protocol)-কে Public IP-তে রূপান্তর করে।
> * **VLAN (Virtual LAN (Local Area Network)):** একটি ফিজিক্যাল সুইচের ভেতরে লজিক্যালভাবে একাধিক আলাদা নেটওয়ার্ক (Broadcast Domain) তৈরি করে।
> * **STP (Spanning Tree Protocol):** একাধিক সুইচ যুক্ত থাকলে নেটওয়ার্কে যেন **Layer 2 Loop** ও Broadcast Storm তৈরি না হয় তা প্রতিরোধ করে।

<span style="color: #1D4ED8;">**Q15. Which video compression standard is widely used in modern surveillance systems?**</span>
* A. MPEG-1
* B. BMP
* C. TIFF
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. H.265 (HEVC)**</span>

> **ব্যাখ্যা:** আধুনিক সিসিটিভি ও ভিডিও নজরদারি (Surveillance) সিস্টেমে সবচেয়ে বেশি ব্যবহৃত ভিডিও কমপ্রেশন স্ট্যান্ডার্ড হলো **H.265 বা HEVC (High Efficiency Video Coding)**। এটি পূর্ববর্তী H.264 স্ট্যান্ডার্ডের তুলনায় প্রায় অর্ধেক ব্যান্ডউইথ ও স্টোরেজেই সমান মানের (HD/4K) ভিডিও সংরক্ষণ করতে পারে। **উদাহরণ:** ব্যাংকের NVR সার্ভারে ৩০ দিনের সিসিটিভি ফুটেজ জমা রাখতে চাইলে H.265 ব্যবহার করলে হার্ডডিস্কের জায়গা ও নেটওয়ার্ক চাপ প্রায় ৫০% কমে যায়।

> **অন্যান্য অপশনের কাজ:**
> * **MPEG-1:** অনেক পুরোনো (১৯৯০-এর দশকের VCD যুগের) কম-রেজোলিউশনের ভিডিও/অডিও স্ট্যান্ডার্ড।
> * **BMP (Bitmap):** সাধারণত আনকম্প্রেসড স্থির ছবি (Image) সংরক্ষণের ফরম্যাট, ভিডিও কমপ্রেশন নয়।
> * **TIFF (Tagged Image File Format):** উচ্চমানের স্থির ছবি ও স্ক্যান করা ডকুমেন্টের ইমেজ ফরম্যাট।

<span style="color: #1D4ED8;">**Q16. Which cable is commonly used for analog CCTV cameras?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Coaxial Cable**</span>
* B. Fiber Optic Cable
* C. HDMI Cable
* D. SATA Cable

> **ব্যাখ্যা:** প্রচলিত **অ্যানালগ সিসিটিভি (Analog CCTV)** ক্যামেরা থেকে DVR পর্যন্ত ভিডিও সিগন্যাল পাঠাতে সাধারণত **Coaxial Cable** (যেমন RG59 বা RG6 কেবল ও BNC কানেক্টর) ব্যবহার করা হয়। এর ভেতরের তামার তার ও চারপাশের শিল্ডিং ইলেক্ট্রোম্যাগনেটিক নয়েজ কমিয়ে দীর্ঘ দূরত্বে ভিডিও সিগন্যাল ঠিক রাখে। (নোট: আধুনিক IP ক্যামেরায় Cat5e/Cat6 Ethernet কেবল ও PoE ব্যবহৃত হয়)। **উদাহরণ:** ব্যাংকের ভল্ট বা কাউন্টারের অ্যানালগ ক্যামেরাগুলো RG59 কো-অ্যাক্সিয়াল কেবলের মাধ্যমে DVR-এ যুক্ত থাকে।

> **অন্যান্য অপশনের কাজ:**
> * **Fiber Optic Cable:** আলোর মাধ্যমে খুব দূরবর্তী স্থানে উচ্চগতির ডেটা নেটওয়ার্কিংয়ের জন্য ব্যবহৃত হয় (অ্যানালগ ক্যামেরার সরাসরি কেবল নয়)।
> * **HDMI (High-Definition Multimedia Interface) Cable:** টিভি বা মনিটরে স্বল্প দূরত্বে ডিজিটাল অডিও-ভিডিও দেখানোর কেবল (যেমন DVR থেকে মনিটরে)।
> * **SATA (Serial ATA) Cable:** কম্পিউটার/DVR-এর ভেতরে মাদারবোর্ডের সাথে হার্ডডিস্ক যুক্ত করার অভ্যন্তরীণ কেবল।

<span style="color: #1D4ED8;">**Q17. Which camera is most commonly installed inside banks and offices?**</span>
* A. Bullet Camera
* B. Action Camera
* C. Thermal Camera
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Dome Camera**</span>

> **ব্যাখ্যা:** ব্যাংক, অফিস ও দোকানের ভেতরে (Indoor) সিলিংয়ে লাগানোর জন্য সবচেয়ে বেশি ব্যবহৃত হয় **Dome Camera**। এর গম্বুজাকার গোলাকার ডিজাইনের কারণে এটি অফিসের সৌন্দর্য নষ্ট করে না, প্রশস্ত এলাকা (Wide Angle) কাভার করে এবং গাঢ় কাচের আবরণের কারণে ক্যামেরাটি ঠিক কোন দিকে তাক করে আছে তা সহজে বোঝা যায় না ও ভাঙচুর করা কঠিন। **উদাহরণ:** ব্যাংকের ক্যাশ কাউন্টার, লবি ও লকার রুমের ছাদে সাধারণত Dome Camera লাগানো থাকে।

> **অন্যান্য অপশনের কাজ:**
> * **Bullet Camera:** লম্বা নলাকার ক্যামেরা, যা সাধারণত ভবনের বাইরে (Outdoor), গেট বা দূরবর্তী স্থান ফোকাস করার জন্য দেয়ালে লাগানো হয়।
> * **Action Camera:** খেলাধুলা বা ভ্রমণের ভিডিও করার ছোট পোর্টেবল ক্যামেরা (যেমন GoPro)।
> * **Thermal Camera:** দৃশ্যমান আলোর বদলে তাপ (Infrared Radiation) শনাক্ত করে ছবি তোলে; সীমান্ত নিরাপত্তা বা শিল্পকারখানায় ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q18. Which switching technique is used by the Internet?**</span>
* A. Circuit Switching
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Packet Switching**</span>
* C. Message Switching
* D. Bus Switching

> **ব্যাখ্যা:** ইন্টারনেট ডেটা আদান-প্রদানের জন্য **Packet Switching** পদ্ধতি ব্যবহার করে। এখানে বড় কোনো ডেটা বা ফাইলকে একসাথে না পাঠিয়ে ছোট ছোট **Packet**-এ ভাগ করা হয়; প্রতিটি প্যাকেট নিজের গন্তব্য ঠিকানা (IP Header) নিয়ে নেটওয়ার্কের সবচেয়ে ফাঁকা বা দ্রুত পথ ধরে গন্তব্যে পৌঁছায় এবং সেখানে গিয়ে আবার জোড়া লাগে। **উদাহরণ:** আপনি ব্যাংক থেকে একটি পিডিএফ স্টেটমেন্ট ডাউনলোড করলে সেটি অসংখ্য ছোট ডেটা প্যাকেট হয়ে ইন্টারনেটের রাউটারগুলো ঘুরে আপনার ফোনে এসে পুরো ফাইলে রূপ নেয়।

> **অন্যান্য অপশনের কাজ:**
> * **Circuit Switching:** যোগাযোগের শুরু থেকে শেষ পর্যন্ত প্রেরক ও প্রাপকের মাঝে একটি নির্দিষ্ট (Dedicated) পথ দখল করে রাখে (যেমন প্রথাগত ল্যান্ডলাইন টেলিফোন কল)।
> * **Message Switching:** ডেটাকে ছোট প্যাকেটে ভাগ না করে পুরো মেসেজটিকেই প্রতিটি মধ্যবর্তী নোডে সম্পূর্ণ জমা রেখে (Store-and-Forward) পরের নোডে পাঠায়।
> * **Bus Switching:** এটি কোনো ইন্টারনেট সুইচিং পদ্ধতি নয়; সাধারণত কম্পিউটার বা হার্ডওয়্যার ব্যাকপ্লেনের অভ্যন্তরীণ বাস বোঝাতে ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q19. Which transport layer protocol operates in a connection-oriented, connection-based, reliable, real-time streaming environment, typically associated with live communications?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Transmission Control Protocol (TCP)**</span>
* B. User Datagram Protocol (UDP)
* C. Internet Control Message Protocol (ICMP)
* D. Address Resolution Protocol (ARP)

> **ব্যাখ্যা:** **TCP (Transmission Control Protocol)** হলো Transport Layer-এর একটি **Connection-oriented** (তিন-ধাপের হ্যান্ডশেক দিয়ে সংযোগ তৈরি করে) এবং **Reliable** (নির্ভরযোগ্য) প্রোটোকল। এটি নিশ্চিত করে যে পাঠানো প্রতিটি ডেটা প্যাকেট সঠিক ক্রমে ও কোনো হারানো ছাড়াই গন্তব্যে পৌঁছাবে—হারিয়ে গেলে আবার পাঠাবে। *(দ্রষ্টব্য: প্রশ্নে 'real-time streaming / live communications' উল্লেখ থাকলেও 'connection-oriented' এবং 'reliable' মূল বৈশিষ্ট্য থাকায় সঠিক উত্তর **TCP**; সাধারণত বাফার ছাড়া লাইভ ভিডিও/অডিও কলে সামান্য প্যাকেট লস মেনে নিয়ে দ্রুততার জন্য **UDP** ব্যবহার করা হয়)*। **উদাহরণ:** ব্যাংকের ফান্ড ট্রান্সফার বা ওয়েবপেজ লোড (HTTPS) করার সময় এক বাইট ডেটাও হারানো যাবে না বলে TCP ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **UDP (User Datagram Protocol):** এটি Connectionless ও Unreliable, কিন্তু অত্যন্ত দ্রুত—ভিডিও কল, অনলাইন গেমিং ও DNS (Domain Name System)-এ ব্যবহৃত হয়।
> * **ICMP (Internet Control Message Protocol):** নেটওয়ার্কের ত্রুটি জানানো ও সংযোগ পরীক্ষার প্রোটোকল (`ping`, `tracert`)।
> * **ARP (Address Resolution Protocol):** একটি নির্দিষ্ট IP (Internet Protocol) ঠিকানা থেকে সেই ডিভাইসের MAC (Physical) ঠিকানা খুঁজে বের করে।

### Database Management Systems (DBMS & SQL) (2)

<span style="color: #1D4ED8;">**Q20. If you want to sort the results of a student list query based on their GPA from highest to lowest, which clause would you append?**</span>
* A. GROUP BY GPA ASC
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. ORDER BY GPA DESC**</span>
* C. SORT BY GPA
* D. HAVING GPA HIGHEST

> **ব্যাখ্যা:** SQL-এ কুয়েরির ফলাফল কোনো কলামের মান অনুযায়ী ছোট থেকে বড় বা বড় থেকে ছোট আকারে সাজাতে **`ORDER BY`** ক্লজ ব্যবহার করা হয়। সর্বোচ্চ থেকে সর্বনিম্ন (**Highest to Lowest**, অর্থাৎ অবরোহী ক্রম) সাজাতে সাথে **`DESC` (Descending)** লিখতে হয় (যেমন `SELECT * FROM students ORDER BY GPA DESC;`)। **উদাহরণ:** পরীক্ষার ফলাফলের তালিকায় প্রথম স্থান অর্জনকারী (সর্বোচ্চ GPA) থেকে শুরু করে ক্রমানুসারে নিচের দিকে তালিকা সাজাতে `ORDER BY GPA DESC` ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **GROUP BY GPA ASC:** একই মানের সারিগুলোকে গ্রুপ করে (`COUNT`, `AVG` ইত্যাদির জন্য), সর্টিংয়ের জন্য নয়; তাছাড়া `ASC` মানে ছোট থেকে বড়।
> * **SORT BY GPA:** এটি স্ট্যান্ডার্ড SQL (Structured Query Language)-এর বৈধ ক্লজ নয় (Apache Hive-এ লোকাল রিডিউসার সর্টিংয়ে ব্যবহৃত হয়)।
> * **HAVING GPA HIGHEST:** `HAVING` ক্লজ `GROUP BY`-এর পর গ্রুপ ফিল্টার করতে ব্যবহৃত হয় এবং SQL (Structured Query Language)-এ `HIGHEST` বলে কোনো কিওয়ার্ড নেই।

<span style="color: #1D4ED8;">**Q21. In an ER diagram, a rectangle represents:**</span>
* A. Relationship
* B. Attribute
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Entity**</span>
* D. Primary Key

> **ব্যাখ্যা:** ডেটাবেস ডিজাইনের **ER (Entity-Relationship) Diagram**-এ একটি **আয়তক্ষেত্র (Rectangle)** দিয়ে **Entity** (বাস্তব জগতের কোনো বস্তু, ব্যক্তি বা ধারণা, যা পরবর্তীতে ডেটাবেসের একটি **Table** হয়) প্রকাশ করা হয়। **উদাহরণ:** ব্যাংকের ER ডায়াগ্রামে `Customer` এবং `Account` দুটি আয়তক্ষেত্রের ভেতরে লেখা থাকবে, অর্থাৎ এরা দুটি Entity।

> **অন্যান্য অপশনের কাজ:**
> * **Relationship:** দুটি Entity-র মধ্যকার সম্পর্ক (যেমন Customer *owns* Account) প্রকাশ করা হয় **রম্বস বা হীরক আকৃতি (Diamond)** দিয়ে।
> * **Attribute:** Entity-র বৈশিষ্ট্য বা কলাম (যেমন `Name`, `Balance`) প্রকাশ করা হয় **উপবৃত্ত (Oval / Ellipse)** দিয়ে।
> * **Primary Key:** প্রতিটি সারি আলাদাভাবে চেনার বৈশিষ্ট্যটি উপবৃত্তের ভেতর **নিচে দাগ (Underline)** দিয়ে বোঝানো হয়।

### Operating Systems & System Administration (6)

<span style="color: #1D4ED8;">**Q22. Which of the following is the most secure practice for protecting a computer system?**</span>
* A. Share passwords with colleagues.
* B. Disable antivirus software.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Regularly update the operating system.**</span>
* D. Use the same password for every account.

> **ব্যাখ্যা:** কম্পিউটার সিস্টেমকে সাইবার আক্রমণ ও ম্যালওয়্যার থেকে সুরক্ষিত রাখার অন্যতম সেরা ও মৌলিক অভ্যাস হলো **অপারেটিং সিস্টেম নিয়মিত আপডেট (Update) করা**। কারণ OS আপডেটের মাধ্যমে নতুন Security Patches যুক্ত হয় এবং পূর্বের পরিচিত নিরাপত্তা ত্রুটি (Vulnerabilities) বন্ধ হয়ে যায়। **উদাহরণ:** WannaCry র‍্যানসমওয়্যার আক্রমণটি মূলত এমন কম্পিউটারগুলোতে হয়েছিল যেগুলোতে Microsoft-এর আগে থেকেই দেওয়া নিরাপত্তা আপডেট ইনস্টল করা ছিল না।

> **অন্যান্য অপশনের কাজ:**
> * **Share passwords / Disable antivirus / Same password:** পাসওয়ার্ড শেয়ার করা, অ্যান্টিভাইরাস বন্ধ রাখা বা সব অ্যাকাউন্টে একই পাসওয়ার্ড ব্যবহার করা চরম নিরাপত্তাহীন অভ্যাস—এতে সিস্টেম সহজেই হ্যাক হওয়ার ঝুঁকিতে পড়ে।

<span style="color: #1D4ED8;">**Q23. Which scheduling algorithm always executes a fixed time slice?**</span>
* A. FCFS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Round Robin**</span>
* C. SJF
* D. Priority Scheduling

> **ব্যাখ্যা:** **Round Robin** CPU শিডিউলিং অ্যালগরিদমে প্রতিটি রেডি প্রসেসকে পর্যায়ক্রমে একটি **নির্দিষ্ট সময়ের ভাগ (Fixed Time Slice বা Time Quantum)** দেওয়া হয়। সময় শেষ হলেই কাজ অসমাপ্ত থাকলেও প্রসেসটিকে থামিয়ে সারির পেছনে পাঠানো হয় এবং পরের প্রসেসকে সুযোগ দেওয়া হয়—ফলে কোনো প্রসেসই অপেক্ষা করতে করতে আটকে থাকে না (No Starvation)। **উদাহরণ:** ব্যাংকে ৫ জন গ্রাহকের সবার জন্য কাউন্টারে সর্বোচ্চ ২ মিনিট করে সময় বরাদ্দ থাকলে, ২ মিনিটে কাজ শেষ না হলে পরের জনের কাজ করে আবার বাকিটা করা—এটিই Round Robin।

> **অন্যান্য অপশনের কাজ:**
> * **FCFS (First-Come, First-Served):** যে প্রসেস আগে আসবে সে-ই আগে এবং সম্পূর্ণ শেষ না হওয়া পর্যন্ত CPU (Central Processing Unit) পাবে (কোনো ফিক্সড টাইম স্লাইস নেই)।
> * **SJF (Shortest Job First):** যে প্রসেসের কাজ শেষ হতে সবচেয়ে কম সময় লাগবে তাকে আগে চালায়।
> * **Priority Scheduling:** প্রতিটি প্রসেসের গুরুত্ব বা অগ্রাধিকার (Priority) অনুযায়ী CPU (Central Processing Unit) বরাদ্দ করে।

<span style="color: #1D4ED8;">**Q24. Virtual memory allows:**</span>
* A. Faster Internet access
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Execution of programs larger than physical RAM**</span>
* C. Permanent storage of files
* D. Elimination of secondary storage

> **ব্যাখ্যা:** **Virtual Memory** হলো অপারেটিং সিস্টেমের একটি স্মার্ট মেমোরি ব্যবস্থাপনা কৌশল, যা হার্ডডিস্ক বা SSD-এর একটি অংশকে (Page File/Swap) অস্থায়ীভাবে RAM-এর পরিপূরক হিসেবে ব্যবহার করে। এর ফলে আপনার কম্পিউটারের আসল **Physical RAM-এর আকারের চেয়েও বড় প্রোগ্রাম চালানো সম্ভব হয়**—কারণ প্রোগ্রামের শুধু বর্তমানে প্রয়োজনীয় অংশটুকুই (Active Pages) আসল RAM-এ থাকে, আর বাকিটা ডিস্কে থাকে। **উদাহরণ:** পিসিতে ৮ GB RAM থাকলেও Virtual Memory-র সাহায্যে আপনি একসাথে ব্রাউজার, বড় ডেটাবেস ও ভারী সফটওয়্যার মিলে ১২ GB মেমোরি চাহিদার কাজ চালাতে পারেন।

> **অন্যান্য অপশনের কাজ:**
> * **A, C, ও D:** Virtual Memory ইন্টারনেটের গতি বাড়ায় না, স্থায়ী ফাইল স্টোরেজ দেয় না (পাওয়ার গেলে র‍্যাম/ভার্চুয়াল মেমোরির কাজ শেষ হয়), এবং সেকেন্ডারি স্টোরেজ বাদ দেওয়ার বদলে উল্টো সেকেন্ডারি স্টোরেজের ওপরই নির্ভর করে।

<span style="color: #1D4ED8;">**Q25. What does the acronym "HTTP" stand for in computing and networking?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Hyper Text Transfer Protocol**</span>
* B. High Transfer Text Protocol
* C. Hyperlink Transfer Technology Protocol
* D. Hyper Text Transmission Process

> **ব্যাখ্যা:** **HTTP**-এর পূর্ণরূপ হলো **Hyper Text Transfer Protocol**। এটি ওয়েব ব্রাউজার (Client) এবং ওয়েব সার্ভারের (Server) মধ্যে ওয়েবপেজ, টেক্সট, ছবি ও ভিডিও আদান-প্রদানের মূল নিয়ম বা প্রোটোকল (Application Layer Protocol, ডিফল্ট পোর্ট `80`)। এর নিরাপদ ও এনক্রিপ্টেড সংস্করণ হলো **HTTPS** (পোর্ট `443`), যেখানে SSL/TLS ব্যবহার করে ডেটা সুরক্ষিত রাখা হয়। **উদাহরণ:** আপনি যখন ব্রাউজারে ব্যাংকের ওয়েবসাইটের ঠিকানা লিখে এন্টার দেন, তখন আপনার ব্রাউজার HTTP/HTTPS প্রোটোকলের মাধ্যমেই ব্যাংকের সার্ভার থেকে পেজটি নিয়ে আসে।

> **অন্যান্য অপশনের কাজ:**
> * **B, C, ও D:** এগুলো কোনো বাস্তব নেটওয়ার্কিং প্রোটোকল নয়; মূলত HTTP (HyperText Transfer Protocol)-এর সঠিক পূর্ণরূপ যাচাইয়ের জন্য বানানো ভুল অপশন।

<span style="color: #1D4ED8;">**Q26. Which Windows keyboard shortcut is used to switch between display modes (Duplicate, Extend, or Second screen only) when connecting a laptop to a projector?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Windows + P**</span>
* B. Windows + D
* C. Windows + L
* D. Windows + R

> **ব্যাখ্যা:** Windows অপারেটিং সিস্টেমে ল্যাপটপকে প্রজেক্টর বা দ্বিতীয় মনিটরের সাথে যুক্ত করলে **`Windows + P`** (**P** = Project) শর্টকাট চেপে ডিসপ্লে মোড—*PC screen only*, *Duplicate*, *Extend*, ও *Second screen only*—দ্রুত পরিবর্তন করা যায়। **উদাহরণ:** ব্যাংকের বোর্ড মিটিংয়ে প্রেজেন্টেশন দেওয়ার সময় নিজের স্ক্রিনের পাশাপাশি প্রজেক্টরে স্ক্রিন দেখাতে `Windows + P` চাপতে হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Windows + D:** খোলা থাকা সব উইন্ডো মিনিমাইজ করে সরাসরি **Desktop** দেখায় (আবার চাপলে আগের অবস্থায় ফিরে আসে)।
> * **Windows + L:** কম্পিউটার দ্রুত **Lock** করে দেয় (ডেস্ক ছেড়ে যাওয়ার সময় নিরাপত্তার জন্য জরুরি)।
> * **Windows + R:** **Run** ডায়ালগ বক্স খোলে, যেখান থেকে `cmd`, `ncpa.cpl` বা যেকোনো প্রোগ্রাম সরাসরি চালু করা যায়।

<span style="color: #1D4ED8;">**Q27. Which command is used to find the MAC (Physical) address of a computer in Windows?**</span>
* A. ping
* B. tracert
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. ipconfig /all**</span>
* D. nslookup

> **ব্যাখ্যা:** Windows Command Prompt-এ **`ipconfig /all`** কমান্ড চালালে নেটওয়ার্ক অ্যাডাপ্টারের বিস্তারিত তথ্য দেখা যায়, যার মধ্যে **Physical Address** (অর্থাৎ **MAC Address**) উল্লেখ থাকে। শুধু `ipconfig` লিখলে কেবল IPv4/IPv6, Subnet Mask ও Default Gateway দেখায়, কিন্তু MAC Address দেখায় না। **উদাহরণ:** অফিসের ওয়াই-ফাই বা রাউটারে MAC Filtering চালু করতে হলে পিসির `ipconfig /all` থেকে ১২ অক্ষরের MAC ঠিকানা বের করে নেওয়া হয়।

> **অন্যান্য অপশনের কাজ:**
> * **ping:** নির্দিষ্ট IP (Internet Protocol) বা ওয়েবসাইটের সাথে নেটওয়ার্ক সংযোগ (Reachability) ও রেসপন্স টাইম (Latency) পরীক্ষা করে।
> * **tracert:** আপনার পিসি থেকে গন্তব্য সার্ভার পর্যন্ত ডেটা প্যাকেট কোন কোন রাউটার (Hop) ঘুরে যাচ্ছে তার পথ দেখায়।
> * **nslookup:** ডোমেইন নেম (যেমন `google.com`) থেকে তার IP (Internet Protocol) ঠিকানা বা DNS (Domain Name System) রেকর্ড খুঁজে বের করে।

### Computer Architecture, Hardware, Digital Logic Design & EEE (17)

<span style="color: #1D4ED8;">**Q28. Which type of printer is most commonly used at bank cash counters to print multi-part deposit slips or carbon-copy receipts?**</span>
* A. Laser Printer
* B. Inkjet Printer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Dot Matrix Printer**</span>
* D. Thermal Printer

> **ব্যাখ্যা:** **Dot Matrix Printer** হলো এক ধরনের **Impact Printer**, যার প্রিন্ট হেডে থাকা ছোট ছোট পিন কালিমাখা রিবনে (Ribbon) আঘাত করে কাগজে ছাপ ফেলে। আঘাতের চাপ থাকায় এর মাধ্যমে একবারেই কার্বন কপি বা **Multi-part** ফর্মের ওপরের ও নিচের একাধিক পাতায় প্রিন্ট করা সম্ভব। **উদাহরণ:** ব্যাংকের ক্যাশ কাউন্টারে টাকা জমা দেওয়ার স্লিপ বা মানি রিসিট একসাথে গ্রাহক কপি ও ব্যাংক কপিতে প্রিন্ট করার জন্য Dot Matrix প্রিন্টার ব্যাপকভাবে ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Laser Printer:** লেজার ও টোনার দিয়ে দ্রুত এবং ঝকঝকে প্রিন্ট দেয় (Non-impact), তাই কার্বন কপিতে প্রিন্ট করতে পারে না।
> * **Inkjet Printer:** তরল কালি স্প্রে করে কাগজে প্রিন্ট করে (ছবি ও রঙিন প্রিন্টের জন্য ভালো), কিন্তু চাপ না থাকায় কার্বন কপি প্রিন্ট করতে পারে না।
> * **Thermal Printer:** তাপের মাধ্যমে বিশেষ থার্মাল কাগজে প্রিন্ট করে (যেমন এটিএম বা সুপারশপের রিসিট), এটিও কার্বন কপির জন্য নয়।

<span style="color: #1D4ED8;">**Q29. Which instrument is used to measure the insulation resistance of an electrical circuit?**</span>
* A. Fault Tester
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Megger**</span>
* C. Digital Multimeter
* D. Wattmeter

> **ব্যাখ্যা:** **Megger (Megohmmeter)** হলো একটি বিশেষায়িত বৈদ্যুতিক পরিমাপক যন্ত্র, যা উচ্চ ভোল্টেজ (সাধারণত ৫০০V–৫০০০V DC) প্রয়োগ করে তার, মোটর, ট্রান্সফরমার বা বৈদ্যুতিক সার্কিটের **Insulation Resistance** (অন্তরক রোধ, যা সাধারণত মেগাওহম বা $M\Omega$ এককে হয়) পরিমাপ করে। **উদাহরণ:** ব্যাংকের সার্ভার রুম বা ডেটা সেন্টারে নতুন পাওয়ার ক্যাবল বসানোর পর তারের ইনসুলেশন লিক করছে কি না তা Megger দিয়ে পরীক্ষা করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Fault Tester:** কেবল বা লাইনের ব্রেক বা শর্ট লোকেশন খুঁজতে ব্যবহৃত হয়, উচ্চ-ভোল্টেজ ইনসুলেশন রেজিস্ট্যান্স মাপার নির্দিষ্ট যন্ত্র নয়।
> * **Digital Multimeter:** সাধারণ ভোল্টেজ, কারেন্ট এবং ছোট রেজিস্ট্যান্স মাপতে ব্যবহৃত হয় (উচ্চ ইনসুলেশন রেজিস্ট্যান্স পরীক্ষার মতো হাই-ভোল্টেজ টেস্ট দেয় না)।
> * **Wattmeter:** বৈদ্যুতিক সার্কিট বা যন্ত্র কত ওয়াট (Power) বিদ্যুৎ খরচ করছে তা পরিমাপ করে।

<span style="color: #1D4ED8;">**Q30. Which semiconductor material is most commonly used in electronic devices?**</span>
* A. Copper
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Silicon**</span>
* C. Aluminum
* D. Iron

> **ব্যাখ্যা:** আধুনিক ইলেকট্রনিক্স, প্রসেসর, মাইক্রোচিপ ও আইসি (IC) তৈরিতে সবচেয়ে বেশি ব্যবহৃত সেমিকন্ডাক্টর (অর্ধপরিবাহী) পদার্থ হলো **Silicon (Si)**। প্রকৃতিতে বালি হিসেবে এটি প্রচুর পরিমাণে পাওয়া যায়, দামে সস্তা, এবং তাপমাত্রা সহনশীলতা ও স্থিতিশীলতা খুব ভালো। **উদাহরণ:** কম্পিউটারের CPU, মেমোরি চিপ এবং স্মার্টফোনের প্রসেসর সিলিকন ওয়েফার থেকেই তৈরি হয় (যে কারণে প্রযুক্তির কেন্দ্রকে 'Silicon Valley' বলা হয়)।

> **অন্যান্য অপশনের কাজ:**
> * **Copper (তামা):** এটি অত্যন্ত ভালো পরিবাহী (Conductor), সেমিকন্ডাক্টর নয়; বৈদ্যুতিক তার ও পিসিবি ট্রেসে ব্যবহৃত হয়।
> * **Aluminum (অ্যালুমিনিয়াম):** এটিও পরিবাহী ধাতু; পাওয়ার ট্রান্সমিশন লাইন ও হিটসিঙ্কে বেশি ব্যবহৃত হয়।
> * **Iron (লোহা):** এটি পরিবাহী ও চুম্বকীয় ধাতু; ট্রান্সফরমার কোর ও কাঠামোগত কাজে লাগে, ইলেকট্রনিক চিপে নয়।

<span style="color: #1D4ED8;">**Q31. What are the correct names of the three terminal connections over a Bipolar Junction Transistor?**</span>
* A. Anode, Cathode, Gate
* B. Source, Drain, Gate
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Emitter, Base, Collector**</span>
* D. Positive, Negative, Neutral

> **ব্যাখ্যা:** একটি **BJT (Bipolar Junction Transistor)**-এর তিনটি টার্মিনাল বা সংযোগ প্রান্ত হলো **Emitter (নিঃসারক)**, **Base (ভিত্তি)** এবং **Collector (সংগ্রাহক)**। Base-এ দেওয়া সামান্য কারেন্ট দিয়ে Emitter থেকে Collector-এর বড় কারেন্ট প্রবাহ নিয়ন্ত্রণ করা যায়, যা একে সুইচ বা অ্যামপ্লিফায়ার হিসেবে কাজ করায়। **উদাহরণ:** পানির ট্যাপের মতো—Base হলো হাতল (সামান্য ঘোরানো), যা দিয়ে Emitter থেকে আসা পানিকে Collector-এ নিয়ন্ত্রণ করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Anode, Cathode, Gate:** এগুলো Thyristor / SCR (Silicon Controlled Rectifier)-এর তিনটি টার্মিনাল।
> * **Source, Drain, Gate:** এগুলো FET / MOSFET (Field-Effect Transistor)-এর তিনটি টার্মিনাল।
> * **Positive, Negative, Neutral:** এগুলো সাধারণ ব্যাটারি বা বৈদ্যুতিক পাওয়ার সাপ্লাইয়ের মেরু বা তার বোঝাতে ব্যবহৃত হয়, ট্রানজিস্টর পিন নয়।

<span style="color: #1D4ED8;">**Q32. Which storage device generally provides the fastest data access?**</span>
* A. DVD
* B. HDD
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SSD**</span>
* D. USB Flash Drive

> **ব্যাখ্যা:** প্রদত্ত স্টোরেজ ডিভাইসগুলোর মধ্যে **SSD (Solid State Drive)** সবচেয়ে দ্রুতগতির ডেটা অ্যাক্সেস প্রদান করে। কারণ এতে HDD-এর মতো কোনো ঘূর্ণায়মান ম্যাগনেটিক ডিস্ক বা মেকানিক্যাল রিড/রাইট হেড থাকে না; এটি সরাসরি ইলেকট্রনিক NAND Flash মেমোরি ও উচ্চগতির ইন্টারফেস (SATA বা NVMe PCIe) ব্যবহার করে। **উদাহরণ:** পুরোনো HDD-র বদলে SSD লাগালে কম্পিউটার বুট হতে ১ মিনিটের জায়গায় মাত্র ১০–১৫ সেকেন্ড লাগে।

> **অন্যান্য অপশনের কাজ:**
> * **DVD:** অপটিক্যাল ডিস্ক, যা লেজার দিয়ে ধীরগতিতে ডেটা পড়ে (সর্বোচ্চ কয়েক MB/s)।
> * **HDD (Hard Disk Drive):** যান্ত্রিক মোটর ও ঘূর্ণায়মান প্ল্যাটার ব্যবহার করে, তাই Seek Time বেশি ও গতি SSD (Solid State Drive)-এর চেয়ে অনেক কম।
> * **USB (Universal Serial Bus) Flash Drive:** এটিও ফ্ল্যাশ মেমোরি ব্যবহার করে, তবে USB বাস ও সাধারণ কন্ট্রোলারের কারণে অভ্যন্তরীণ SSD (Solid State Drive)-এর মতো এত বেশি স্পিড ও IOPS পায় না।

<span style="color: #1D4ED8;">**Q33. Which of the following pairs of logic gates are widely classified as "Universal Gates" because they can replace any other logic gate?**</span>
* A. AND and OR
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. NAND and NOR**</span>
* C. XOR and XNOR
* D. NOT and NAND

> **ব্যাখ্যা:** ডিজিটাল লজিকে **NAND** এবং **NOR** গেটকে **Universal Gates (সর্বজনীন গেট)** বলা হয়। কারণ কেবল একাধিক NAND গেট ব্যবহার করে (অথবা কেবল একাধিক NOR গেট ব্যবহার করে) মৌলিক তিনটি গেট (**AND, OR, NOT**) সহ পৃথিবীর যেকোনো জটিল বুলিয়ান লজিক সার্কিট তৈরি করা সম্ভব। **উদাহরণ:** চিপ তৈরির কারখানায় অনেক সময় কেবল এক ধরনের (যেমন NAND) গেট দিয়েই পুরো প্রসেসরের লজিক বানানো হয়, এতে উৎপাদন খরচ কমে।

> **অন্যান্য অপশনের কাজ:**
> * **AND and OR:** এগুলো Basic Gates; এদের সাথে NOT গেট ছাড়া সব ফাংশন (যেমন ইনভার্সন) তৈরি করা যায় না।
> * **XOR and XNOR:** এগুলো বিশেষায়িত Derived/Arithmetic গেট (যথাক্রমে সমতা যাচাই ও যোগের কাজে লাগে), ইউনিভার্সাল গেট নয়।
> * **NOT and NAND:** এখানে NAND ইউনিভার্সাল হলেও NOT একা সব গেট বানাতে পারে না, তাই জোড়া হিসেবে এটি সঠিক নয়।

<span style="color: #1D4ED8;">**Q34. A Full Adder has:**</span>
* A. One input and one output
* B. Two inputs only
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Three inputs and two outputs**</span>
* D. Four inputs

> **ব্যাখ্যা:** **Full Adder** হলো একটি কম্বিনেশনাল লজিক সার্কিট যা তিনটি বাইনারি বিট একসাথে যোগ করতে পারে। তাই এর **৩টি Input** থাকে—দুটি মূল বিট ($A, B$) ও আগের ধাপ থেকে আসা একটি Carry-in ($C_{\text{in}}$)—এবং **২টি Output** থাকে—যোগফল **Sum ($S$)** ও পরবর্তী ধাপের **Carry-out ($C_{\text{out}}$)**। **উদাহরণ:** হাতে থাকা ১ সহ দুটি সংখ্যা যোগ করার সময় (যেমন `1 + 1 + 1 = 11`, অর্থাৎ Sum = 1, Carry = 1) Full Adder-এর প্রয়োজন হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Two inputs (Half Adder):** ২টি ইনপুট ও ২টি আউটপুট থাকে **Half Adder**-এ, যা আগের Carry-in যোগ করতে পারে না।
> * **One input / Four inputs:** এগুলো Full Adder-এর স্ট্যান্ডার্ড গঠন নয়।

<span style="color: #1D4ED8;">**Q35. Which sequential circuit stores one bit of information?**</span>
* A. Encoder
* B. Multiplexer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Flip-Flop**</span>
* D. Decoder

> **ব্যাখ্যা:** **Flip-Flop** হলো একটি মৌলিক **Sequential Logic Circuit** (ক্লক-নিয়ন্ত্রিত বাইস্টেবল সার্কিট), যা একটি সময়ে ঠিক **১ বিট (`0` অথবা `1`)** তথ্য স্থায়ীভাবে (পাওয়ার থাকা অবস্থায় বা নতুন সিগন্যাল না আসা পর্যন্ত) ধরে রাখতে পারে। একাধিক Flip-Flop যুক্ত করে CPU-এর **Register** ও **SRAM** তৈরি করা হয়। **উদাহরণ:** ঘরের লাইটের সুইচ অন বা অফ অবস্থায় যেমন নিজের অবস্থা ধরে রাখে, Flip-Flop-ও তেমনি `1` বা `0` অবস্থা মনে রাখে।

> **অন্যান্য অপশনের কাজ:**
> * **Encoder:** একাধিক ইনপুট লাইনকে সংক্ষিপ্ত বাইনারি কোডে রূপান্তর করে (Combinational circuit, কোনো মেমোরি নেই)।
> * **Multiplexer (MUX (Multiplexer)):** অনেকগুলো ইনপুট লাইন থেকে সিলেক্ট লাইনের সাহায্যে একটিমাত্র ইনপুট আউটপুটে পাঠায় (Data Selector)।
> * **Decoder:** বাইনারি কোডেড ইনপুটকে আবার আলাদা আউটপুট লাইনে রূপান্তর করে (যেমন মেমোরি অ্যাড্রেস নির্বাচন)।

<span style="color: #1D4ED8;">**Q36. An Encoder converts:**</span>
* A. Binary to Decimal
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Multiple input lines into a coded output**</span>
* C. Analog to Digital
* D. Serial to Parallel

> **ব্যাখ্যা:** **Encoder** হলো এমন একটি কম্বিনেশনাল ডিজিটাল সার্কিট, যা **$2^n$টি ইনপুট লাইনকে $n$টি কোডেড আউটপুট লাইনে** (অর্থাৎ একাধিক ইনপুটকে একটি সংক্ষিপ্ত বাইনারি কোডে) রূপান্তর করে। একসময়ে সাধারণত একটি ইনপুট লাইন সক্রিয় থাকে এবং আউটপুটে তার বাইনারি কোড তৈরি হয়। **উদাহরণ:** এটিএম মেশিনের কিপ্যাডে `0` থেকে `9` পর্যন্ত ১০টি বোতাম (১০টি ইনপুট লাইন) থেকে যেকোনো একটি চাপলে Encoder সেটিকে ৪-বিট বাইনারি কোডে (`0000`–`1001`) রূপান্তর করে প্রসেসরে পাঠায়।

> **অন্যান্য অপশনের কাজ:**
> * **Binary to Decimal:** এটি সাধারণত BCD (Binary-Coded Decimal)-to-Decimal **Decoder**-এর কাজ।
> * **Analog to Digital:** অ্যানালগ সিগন্যাল (যেমন ভয়েস) ডিজিটালে রূপান্তর করে **ADC (Analog-to-Digital Converter)**।
> * **Serial to Parallel:** ধারাবাহিক বিটকে সমান্তরাল বিটে রূপান্তর করে **SIPO Shift Register**।

<span style="color: #1D4ED8;">**Q37. Which printer technology produces high-quality prints using toner?**</span>
* A. Inkjet Printer
* B. Dot Matrix Printer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Laser Printer**</span>
* D. Thermal Printer

> **ব্যাখ্যা:** **Laser Printer** উচ্চমানের ও দ্রুতগতির প্রিন্ট তৈরি করতে **Toner** (সূক্ষ্ম শুকনো কালির গুঁড়া) ব্যবহার করে। এতে একটি লেজার রশ্মি ফটোসেন্সিটিভ ড্রামের ওপর অক্ষরের ছাপ ফেলে, যেখানে Toner লেগে কাগজে স্থানান্তরিত হয় এবং তাপের (Fuser) মাধ্যমে কাগজে স্থায়ীভাবে বসে যায়। **উদাহরণ:** ব্যাংকের অফিসে প্রচুর সংখ্যক চিঠি, ব্যাংক স্টেটমেন্ট ও রিপোর্ট দ্রুত ও নিখুঁতভাবে প্রিন্ট করতে Laser Printer ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Inkjet Printer:** টোনারের বদলে তরল কালির কার্টিজ (Liquid Ink) ব্যবহার করে ছোট ফোঁটা স্প্রে করে প্রিন্ট করে।
> * **Dot Matrix Printer:** পিন ও কালিমাখা কাপড়ের রিবন ব্যবহার করে প্রিন্ট করে।
> * **Thermal Printer:** কোনো কালি বা টোনার ছাড়াই তাপ সংবেদনশীল কাগজে (Thermal Paper) তাপ দিয়ে ছাপ তোলে।

<span style="color: #1D4ED8;">**Q38. Which interface is primarily used to connect an internal HDD or SSD to the motherboard?**</span>
* A. USB
* B. HDMI
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SATA**</span>
* D. VGA

> **ব্যাখ্যা:** ডেস্কটপ বা সার্ভারের মাদারবোর্ডের সাথে অভ্যন্তরীণ (Internal) হার্ডডিস্ক (HDD) বা 2.5-ইঞ্চি SSD যুক্ত করার প্রধান ও প্রচলিত ইন্টারফেস হলো **SATA (Serial Advanced Technology Attachment)**। (বর্তমানে উচ্চগতির M.2 SSD-এর ক্ষেত্রে PCIe/NVMe ইন্টারফেসও জনপ্রিয় হচ্ছে, তবে প্রচলিত অভ্যন্তরীণ ড্রাইভের স্ট্যান্ডার্ড উত্তর SATA)। **উদাহরণ:** কম্পিউটারের কেসিং খুললে মাদারবোর্ড থেকে একটি চিকন L-আকৃতির ডেটা কেবল গিয়ে হার্ডডিস্কে লাগে—সেটিই SATA কেবল।

> **অন্যান্য অপশনের কাজ:**
> * **USB (Universal Serial Bus):** পেনড্রাইভ, এক্সটার্নাল হার্ডডিস্ক, মাউস বা প্রিন্টারের মতো বাইরের (External) ডিভাইস যুক্ত করার পোর্ট।
> * **HDMI (High-Definition Multimedia Interface):** মনিটর বা টিভিতে উচ্চমানের ডিজিটাল ভিডিও ও অডিও সিগন্যাল পাঠানোর পোর্ট।
> * **VGA (Video Graphics Array):** পুরোনো মনিটর বা প্রজেক্টরে অ্যানালগ ভিডিও সিগন্যাল পাঠানোর ১৫-পিনের নীল পোর্ট।

<span style="color: #1D4ED8;">**Q39. Which of the following devices is NOT a computer peripheral?**</span>
* A. Keyboard
* B. Mouse
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. CPU**</span>
* D. Printer

> **ব্যাখ্যা:** **Computer Peripheral** বলতে বোঝায় কম্পিউটারের মূল প্রসেসিং ইউনিটের বাইরের (বা সহায়ক) যে ডিভাইসগুলো ইনপুট, আউটপুট বা স্টোরেজের কাজ করে। **CPU (Central Processing Unit)** হলো কম্পিউটারের মূল মস্তিষ্ক বা কেন্দ্র—এটি কোনো পেরিফেরাল ডিভাইস নয়। **উদাহরণ:** মানুষের শরীরের সাথে তুলনা করলে CPU হলো মস্তিষ্ক, আর Keyboard, Mouse, Printer হলো হাত-পা বা সহায়ক অঙ্গ (Peripherals)।

> **অন্যান্য অপশনের কাজ:**
> * **Keyboard ও Mouse:** এগুলো প্রধান **Input Peripheral** ডিভাইস।
> * **Printer:** এটি একটি **Output Peripheral** ডিভাইস।

<span style="color: #1D4ED8;">**Q40. During which specific CPU operational phase does the Program Counter (PC) copy its contents over to the Memory Address Register (MAR)?**</span>
* A. Execution Cycle
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Fetch Cycle**</span>
* C. Decode Cycle
* D. Reset Sequence

> **ব্যাখ্যা:** CPU-এর Instruction Cycle-এর তিনটি মূল ধাপ: Fetch $\to$ Decode $\to$ Execute। প্রথম ধাপ অর্থাৎ **Fetch Cycle**-এর শুরুতেই **Program Counter (PC)** (যার মধ্যে পরবর্তী নির্দেশের মেমোরি ঠিকানা থাকে) তার ঠিকানাটি **Memory Address Register (MAR)**-এ কপি করে, যাতে RAM থেকে সেই ঠিকানার নির্দেশনাটি (Instruction) আনা যায়। **উদাহরণ:** লাইব্রেরিয়ানকে কোন তাক থেকে বই আনতে হবে তা স্লিপে লিখে দেওয়ার মতো—PC ঠিকানাটি MAR-এ দেয় এবং এরপর RAM থেকে নির্দেশনা CPU-তে আসে।

> **অন্যান্য অপশনের কাজ:**
> * **Decode Cycle:** Fetch করে আনা নির্দেশনাটি Instruction Register (IR) থেকে নিয়ে Control Unit বুঝতে চেষ্টা করে কী কাজ করতে হবে।
> * **Execution Cycle:** ডিকোড করা নির্দেশনা অনুযায়ী ALU (Arithmetic Logic Unit) বা সংশ্লিষ্ট অংশ আসল কাজটি (যেমন যোগ, বিয়োগ, মেমোরিতে লেখা) সম্পন্ন করে।
> * **Reset Sequence:** কম্পিউটার চালু বা রিস্টার্ট হলে রেজিস্টারগুলোকে প্রাথমিক অবস্থায় নিয়ে আসার প্রক্রিয়া।

<span style="color: #1D4ED8;">**Q41. Which type of memory is commonly used to store firmware such as the BIOS?**</span>
* A. RAM
* B. Cache
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. ROM**</span>
* D. Register

> **ব্যাখ্যা:** কম্পিউটার চালু করার প্রাথমিক সফটওয়্যার বা ফার্মওয়্যার যেমন **BIOS (Basic Input/Output System)** বা UEFI সংরক্ষণ করা হয় **ROM (Read-Only Memory)** (আধুনিক পিসিতে Flash ROM/EEPROM)-এ। কারণ ROM হলো **Non-volatile Memory**, অর্থাৎ কম্পিউটারের বিদ্যুৎ বন্ধ থাকলেও এর ভেতরের তথ্য মুছে যায় না। **উদাহরণ:** পিসির পাওয়ার বাটন চাপার সাথে সাথেই মাদারবোর্ডের ROM চিপ থেকে BIOS চালু হয়ে হার্ডওয়্যার চেক (POST) করে এবং অপারেটিং সিস্টেম বুট করে।

> **অন্যান্য অপশনের কাজ:**
> * **RAM (Random Access Memory):** এটি Volatile মেমোরি (পাওয়ার গেলে ডেটা মুছে যায়); চলমান প্রোগ্রাম ও OS (Operating System) এখানে লোড হয়।
> * **Cache:** এটিও Volatile; CPU (Central Processing Unit) ও RAM (Random Access Memory)-এর মাঝামাঝি থেকে বারবার ব্যবহৃত ডেটা দ্রুত সরবরাহ করে।
> * **Register:** CPU (Central Processing Unit)-এর ভেতরের সবচেয়ে দ্রুতগতির কিন্তু অতিক্ষুদ্র Volatile মেমোরি।

<span style="color: #1D4ED8;">**Q42. The 8086 microprocessor is a:**</span>
* A. 4-bit processor
* B. 8-bit processor
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 16-bit processor**</span>
* D. 32-bit processor

> **ব্যাখ্যা:** Intel **8086** মাইক্রোপ্রসেসরটি (১৯৭৮ সালে প্রকাশিত) একটি **16-bit processor**। এর অর্থ হলো এর ALU, ইন্টারনাল রেজিস্টার ও ডেটা বাস **১৬-বিট** চওড়া, অর্থাৎ এটি একসাথে ১৬-বিট ডেটা প্রসেস করতে পারে (এবং এর ২০-বিট অ্যাড্রেস বাস থাকায় এটি ১ মেগাবাইট পর্যন্ত মেমোরি অ্যাক্সেস করতে পারত)। **উদাহরণ:** পূর্বসূরি Intel 8085 ছিল 8-bit প্রসেসর, যার উন্নত ১৬-বিট সংস্করণ হিসেবে 8086-কে আধুনিক x86 আর্কিটেকচারের জনক ধরা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **4-bit / 8-bit / 32-bit:** Intel 4004 ছিল 4-bit, 8080/8085 ছিল 8-bit এবং 80386 ছিল প্রথম 32-bit প্রসেসর।

<span style="color: #1D4ED8;">**Q43. Which of the following memories is the fastest?**</span>
* A. Hard Disk
* B. RAM
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Register**</span>
* D. Cache

> **ব্যাখ্যা:** কম্পিউটারের মেমোরি হায়ারার্কিতে (Memory Hierarchy) গতি অনুযায়ী ক্রম (দ্রুততম থেকে ধীরতম): **Register > Cache > RAM > Hard Disk/SSD**। এখানে **Register** সরাসরি **CPU-এর ভেতরেই** তৈরি থাকে বলে প্রসেসর কোনো বাস-বিলম্ব ছাড়াই ন্যানোসেকেন্ডের ভগ্নাংশে ডেটা পড়তে ও লিখতে পারে, তাই এটিই সবচেয়ে দ্রুতগতির মেমোরি। **উদাহরণ:** কাজের সময় পড়ার টেবিলের খোলা খাতা হলো RAM, হাতের মুঠোয় থাকা কলম/নোট হলো Register, আর আলমারিতে থাকা বই হলো Hard Disk।

> **অন্যান্য অপশনের কাজ:**
> * **Cache:** রেজিস্টারের ঠিক পরের দ্রুতগতির মেমোরি (SRAM (Static RAM)), যা RAM (Random Access Memory) থেকে আনা ঘন ঘন ব্যবহৃত ডেটা রাখে।
> * **RAM (Random Access Memory):** মেইন মেমোরি (DRAM (Dynamic RAM)), যা Cache-এর চেয়ে বড় কিন্তু ধীরগতির।
> * **Hard Disk:** বিশাল ধারণক্ষমতার স্থায়ী স্টোরেজ, তবে অপশনগুলোর মধ্যে সবচেয়ে ধীরগতির।

<span style="color: #1D4ED8;">**Q44. Which of the following is NOT a feature of modern microprocessors?**</span>
* A. Multi-core architecture
* B. Cache memory support
* C. Parallel processing capability
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Mechanical storage of instructions**</span>

> **ব্যাখ্যা:** আধুনিক মাইক্রোপ্রসেসরের মূল বৈশিষ্ট্য হলো সিলিকন চিপে ইলেকট্রনিক পদ্ধতিতে দ্রুত প্রসেসিং করা—এখানে কোনো যান্ত্রিক বা **Mechanical** অংশ থাকে না। তাই **"Mechanical storage of instructions"** আধুনিক প্রসেসরের বৈশিষ্ট্য নয়; নির্দেশনাগুলো ইলেকট্রনিকভাবে RAM, Cache ও Register-এ সংরক্ষিত থাকে। **উদাহরণ:** পুরোনো ক্যালকুলেটিং মেশিন বা পাঞ্চ কার্ডে যান্ত্রিক গিয়ার/কাগজ থাকত, কিন্তু আজকের Intel/AMD বা ARM প্রসেসর সম্পূর্ণ সলিড-স্টেট ইলেকট্রনিক।

> **অন্যান্য অপশনের কাজ:**
> * **Multi-core architecture:** একটি চিপের ভেতর একাধিক প্রসেসিং কোর (যেমন Quad-core, Octa-core) থাকা—আধুনিক CPU (Central Processing Unit)-এর বৈশিষ্ট্য।
> * **Cache memory support:** প্রসেসরের গতি বাড়াতে চিপের ভেতরেই L1/L2/L3 ক্যাশ মেমোরি থাকা—আধুনিক CPU (Central Processing Unit)-এর বৈশিষ্ট্য।
> * **Parallel processing capability:** একসাথে একাধিক নির্দেশ বা কাজ সমান্তরালভাবে সম্পন্ন করার ক্ষমতা—আধুনিক CPU (Central Processing Unit)-এর বৈশিষ্ট্য।

### Cyber Security, Cryptography & Software Security (8)

<span style="color: #1D4ED8;">**Q45. A bank manager wants to send a security circular via email to 50 branch managers without revealing the email addresses of the recipients to each other. Which email field should the manager use to input the email addresses?**</span>
* A. To
* B. CC (Carbon Copy)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. BCC**</span>
* D. Subject

> **ব্যাখ্যা:** ইমেইল পাঠানোর সময় **BCC (Blind Carbon Copy)** ফিল্ডে প্রাপকদের ঠিকানা রাখলে কেউ দেখতে পায় না যে ইমেইলটি আর কাকে কাকে পাঠানো হয়েছে—প্রত্যেকে মনে করে ইমেইলটি শুধু তাকেই পাঠানো হয়েছে। **উদাহরণ:** ব্যাংকের হেড অফিস থেকে ৫০টি শাখার ম্যানেজারকে গোপনীয় সার্কুলার পাঠানোর সময় প্রাপকদের ইমেইল ঠিকানা গোপন রাখতে BCC ব্যবহার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **To:** মূল প্রাপকের ঠিকানা লেখার ঘর; এখানে থাকা সবার ইমেইল অ্যাড্রেস সবাই দেখতে পায়।
> * **CC (Carbon Copy):** যাকে কপি করে তথ্য জানিয়ে রাখতে চান তার ঠিকানা লেখার ঘর; তবে CC-তে থাকা সব ঠিকানাও সবাই দেখতে পায়।
> * **Subject:** ইমেইলের মূল বিষয়বস্তু বা শিরোনাম লেখার জায়গা, ইমেইল ঠিকানা দেওয়ার জায়গা নয়।

<span style="color: #1D4ED8;">**Q46. Which of the following is the best practice before installing new software on a bank computer?**</span>
* A. Disable the firewall permanently.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Verify that the software is from a trusted source.**</span>
* C. Turn off the antivirus permanently.
* D. Remove all existing software.

> **ব্যাখ্যা:** ব্যাংকের মতো সংবেদনশীল কম্পিউটারে নতুন কোনো সফটওয়্যার ইনস্টল করার আগে সর্বপ্রথম নিশ্চিত হতে হয় যে সফটওয়্যারটি কোনো **বিশ্বস্ত উৎস (Trusted Source)**—যেমন অফিসিয়াল ভেন্ডরের ওয়েবসাইট বা ব্যাংকের অনুমোদিত আইটি রিপোজিটরি—থেকে এসেছে কি না। এতে ভুয়া বা ট্রোজান-যুক্ত সফটওয়্যার থেকে সিস্টেম নিরাপদ থাকে। **উদাহরণ:** অপরিচিত পেনড্রাইভ বা ফ্রি ক্র্যাক সাইট থেকে সফটওয়্যার নামালে তার সাথে Ransomware বা Keylogger ঢুকে গ্রাহকের ডেটা চুরি হতে পারে।

> **অন্যান্য অপশনের কাজ:**
> * **Disable firewall / Turn off antivirus / Remove all software:** স্থায়ীভাবে ফায়ারওয়াল বা অ্যান্টিভাইরাস বন্ধ করলে কম্পিউটার সম্পূর্ণ অরক্ষিত হয়ে পড়বে, আর সব সফটওয়্যার মুছে ফেলার কোনো যৌক্তিকতা নেই।

<span style="color: #1D4ED8;">**Q47. Which phase of Incident Response removes malware from infected systems?**</span>
* A. Preparation
* B. Containment
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Eradication**</span>
* D. Recovery

> **ব্যাখ্যা:** NIST Incident Response লাইফসাইকেলের **Eradication (নির্মূলকরণ)** ধাপে আক্রান্ত সিস্টেম থেকে ম্যালওয়্যার, ভাইরাস, ব্যাকডোর বা আক্রমণকারীর রেখে যাওয়া সব ক্ষতিকর উপাদান সম্পূর্ণরূপে মুছে ফেলা হয় এবং নিরাপত্তার দুর্বলতা ঠিক করা হয়। **উদাহরণ:** ব্যাংকের কোনো কম্পিউটারে র‍্যানসমওয়্যার পাওয়া গেলে প্রথমে তা নেটওয়ার্ক থেকে বিচ্ছিন্ন করা হয় (Containment), এরপর অ্যান্টিভাইরাস/ফরেনসিক টুল দিয়ে ম্যালওয়্যার পুরোপুরি পরিষ্কার করা হয়—এই পরিষ্কারের ধাপই Eradication।

> **অন্যান্য অপশনের কাজ:**
> * **Preparation:** আক্রমণ হওয়ার আগেই নীতিমালা, ব্যাকআপ, টুলস ও টিম প্রস্তুত রাখা।
> * **Containment:** আক্রমণটি যেন অন্য কম্পিউটার বা সার্ভারে ছড়িয়ে না পড়ে সেজন্য দ্রুত আক্রান্ত মেশিন আলাদা (Isolate) করে ফেলা।
> * **Recovery:** ম্যালওয়্যার দূর করার পর ক্লিন ব্যাকআপ থেকে ডেটা ফিরিয়ে এনে সিস্টেমকে আবার স্বাভাবিক সেবায় চালু করা।

<span style="color: #1D4ED8;">**Q48. Blockchain is best described as:**</span>
* A. A centralized database controlled by one organization
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. A distributed and tamper-resistant digital ledger**</span>
* C. A computer virus
* D. A web browser technology

> **ব্যাখ্যা:** **Blockchain** হলো একটি **বিকেন্দ্রীকৃত (Distributed) এবং পরিবর্তন-প্রতিরোধী (Tamper-resistant) ডিজিটাল লেজার বা খতিয়ান**। এখানে লেনদেনের তথ্যগুলো একের পর এক 'ব্লক' আকারে ক্রিপ্টোগ্রাফিক হ্যাশ দিয়ে শিকলের মতো জোড়া লাগানো থাকে এবং একটি কেন্দ্রীয় সার্ভারের বদলে নেটওয়ার্কের অনেকগুলো কম্পিউটারে এর কপি থাকে—ফলে কোনো একক ব্যক্তি চাইলেই আগের তথ্য গোপনে বদলাতে পারে না। **উদাহরণ:** আন্তর্জাতিক বাণিজ্যে ব্যাংকের LC (Letter of Credit) বা ক্রিপ্টোকারেন্সি লেনদেনের রেকর্ড কোনো মধ্যস্থতাকারীর ওপর অন্ধ বিশ্বাস ছাড়াই নিরাপদে রাখতে Blockchain ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **A, C, ও D:** Blockchain কোনো কেন্দ্রীয় (Centralized) ডেটাবেস নয়, ভাইরাস নয়, কিংবা ব্রাউজার প্রযুক্তিও নয়।

<span style="color: #1D4ED8;">**Q49. Which of the following is an example of "something you are" in authentication?**</span>
* A. Password
* B. Smart Card
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Fingerprint**</span>
* D. PIN

> **ব্যাখ্যা:** Authentication (পরিচয় যাচাই)-এর তিনটি প্রধান ফ্যাক্টর রয়েছে: ১) *Something you know* (আপনি যা জানেন), ২) *Something you have* (আপনার কাছে যা আছে), এবং ৩) *Something you are* (আপনি নিজে যা, অর্থাৎ **Biometrics**)। এখানে **Fingerprint** ব্যক্তির নিজস্ব শারীরিক বৈশিষ্ট্য বলে এটি **"Something you are"**-এর উদাহরণ। **উদাহরণ:** ব্যাংকের ভল্টে ঢোকা বা মোবাইল ব্যাংকিং অ্যাপ আনলক করতে আঙুলের ছাপ বা Face ID দেওয়া।

> **অন্যান্য অপশনের কাজ:**
> * **Password ও PIN:** এগুলো ব্যবহারকারীর মুখস্থ বা জানা তথ্য, তাই **Something you know** ফ্যাক্টরের উদাহরণ।
> * **Smart Card:** এটি ব্যবহারকারীর হাতে থাকা একটি ফিজিক্যাল ডিভাইস বা টোকেন, তাই **Something you have** ফ্যাক্টরের উদাহরণ।

<span style="color: #1D4ED8;">**Q50. Which of the following best describes the CIA Triad in information security?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Confidentiality, Integrity, Availability**</span>
* B. Confidentiality, Internet, Authentication
* C. Communication, Integrity, Access
* D. Cryptography, Identification, Authorization

> **ব্যাখ্যা:** তথ্য নিরাপত্তার (Information Security) মূল তিনটি ভিত্তি বা স্তম্ভকে একত্রে **CIA Triad** বলা হয়:
> * **Confidentiality (গোপনীয়তা):** অনুমোদিত ব্যক্তি ছাড়া অন্য কেউ যেন তথ্য দেখতে না পারে (যেমন Encryption ব্যবহার করা)।
> * **Integrity (নির্ভুলতা/অখণ্ডতা):** তথ্য যেন যাত্রাপথে বা স্টোরেজে অননুমোদিতভাবে বদলে না যায় (যেমন Hashing ও Digital Signature)।
> * **Availability (প্রাপ্যতা):** বৈধ ব্যবহারকারী যখন চাইবে তখনই যেন সিস্টেম ও তথ্য সচল পায় (যেমন DDoS প্রতিরোধ ও ব্যাকআপ)।
> **উদাহরণ:** ব্যাংকের হিসাব অন্য কেউ দেখতে না পারা (Confidentiality), ব্যালেন্স হ্যাক করে বদলাতে না পারা (Integrity) এবং এটিএম/অ্যাপ ২৪ ঘণ্টা সচল থাকা (Availability)।

<span style="color: #1D4ED8;">**Q51. Defining multiple methods within the same class containing identical names but different parameter structures is a validation of:**</span>
* A. Method Overriding
* B. Dynamic Binding / Polymorphism
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Method Overloading**</span>
* D. Encapsulation Hiding

> **ব্যাখ্যা:** একই ক্লাসের ভেতরে **একই নামে** একাধিক মেথড তৈরি করা, কিন্তু প্রতিটির **প্যারামিটারের সংখ্যা বা ডেটা টাইপ ভিন্ন** রাখাকে **Method Overloading** বলে। এটি **Compile-time Polymorphism**-এর উদাহরণ। **উদাহরণ:** একটি ব্যাংকিং ক্লাসে `transfer(String toAcc, double amount)` এবং `transfer(String toAcc, double amount, String remark)`—দুটি মেথডের নাম একই `transfer`, কিন্তু প্যারামিটার আলাদা।

> **অন্যান্য অপশনের কাজ:**
> * **Method Overriding:** প্যারেন্ট (Super) ক্লাসের মেথডকে চাইল্ড (Sub) ক্লাসে হুবহু একই নাম ও প্যারামিটারসহ নতুন করে লেখা (**Runtime Polymorphism**)।
> * **Dynamic Binding / Polymorphism:** প্রোগ্রাম চলার সময় (Runtime) অবজেক্টের ধরন অনুযায়ী কোন ওভাররাইড করা মেথড চলবে তা নির্ধারণ করার প্রক্রিয়া।
> * **Encapsulation:** ডেটা (`private` ভেরিয়েবল) ও মেথডকে এক ইউনিটে বেঁধে রেখে সরাসরি অ্যাক্সেস লুকিয়ে রাখার OOP (Object-Oriented Programming) নীতি।

<span style="color: #1D4ED8;">**Q52. Which authorization framework is most commonly used in the hidden layers of decentralized networks?**</span>
* A. Sigmoid
* B. Tech
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. ReLU**</span>
* D. Softmax

> **ব্যাখ্যা:** (নোট: প্রশ্নপত্রে সম্ভবত টাইপো হয়ে *activation function* ও *neural networks*-এর বদলে *authorization framework* ও *decentralized networks* লেখা হয়েছে)। Deep Learning বা Artificial Neural Network-এর Hidden Layer-এ সবচেয়ে বেশি ব্যবহৃত **Activation Function** হলো **ReLU (Rectified Linear Unit)**, যার সূত্র $f(x) = \max(0, x)$—অর্থাৎ মান ধনাত্মক হলে সেটিই রাখে এবং ঋণাত্মক হলে $0$ করে দেয়। এটি হিসাব করতে খুব দ্রুত এবং গভীর নেটওয়ার্কে Vanishing Gradient সমস্যা কমায়। **উদাহরণ:** ব্যাংকের ফ্রড ডিটেকশন AI মডেলের ভেতরের স্তরগুলোতে দ্রুত ফিচার শেখার জন্য ReLU ব্যবহার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Sigmoid:** ইনপুটকে $0$ থেকে $1$-এর মধ্যে মান দেয়; সাধারণত Binary Classification-এর Output Layer-এ ব্যবহৃত হয়।
> * **Tech (মূলত Tanh):** Hyperbolic Tangent ফাংশন, যা আউটপুটকে $-1$ থেকে $+1$-এর মধ্যে রাখে।
> * **Softmax:** Multi-class Classification-এর Output Layer-এ ব্যবহার করা হয়, যা প্রতিটি ক্লাসের সম্ভাব্যতা (Probability) বের করে (যোগফল $1$)।

### Software Engineering & System Design (SDLC) (5)

<span style="color: #1D4ED8;">**Q53. In Microsoft Excel, every formula must begin with which of the following symbols?**</span>
* A. #
* B. @
* C. +
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. \=**</span>

> **ব্যাখ্যা:** Microsoft Excel-এ যেকোনো ফর্মুলা বা হিসাব-নিকাশ শুরু করার জন্য সেলের ভেতর প্রথমেই সমান চিহ্ন (`=`) দিতে হয়—এটি Excel-কে বোঝায় যে আপনি সাধারণ টেক্সট নয়, বরং একটি গাণিতিক সূত্র বা ফাংশন লিখছেন। **উদাহরণ:** ব্যাংকের মাসিক খরচের যোগফল বের করতে সেলে `=SUM(B2:B10)` লিখতে হয়।

> **অন্যান্য অপশনের কাজ:**
> * **# (Hash):** Excel-এ সাধারণত ফর্মুলার ত্রুটি বা Error বোঝাতে ব্যবহৃত হয় (যেমন `#DIV/0!`, `#VALUE!`, `#REF!`) অথবা ডায়নামিক অ্যারে/টেবিল রেফারেন্সে কাজে লাগে।
> * **@ (At):** Excel-এ Implicit Intersection Operator (একটি রেঞ্জ থেকে একক মান নেওয়া) হিসেবে বা পুরোনো Lotus 1-2-3 ফর্মুলায় ব্যবহৃত হতো।
> * **+ (Plus):** যোগ চিহ্ন দিয়ে কোনো সংখ্যাভিত্তিক হিসাব শুরু করলে Excel নিজে থেকেই সামনে `=` বসিয়ে নেয়, তবে অফিসিয়াল ও সর্বজনীন ফর্মুলা শুরুর চিহ্ন হলো `=`।

<span style="color: #1D4ED8;">**Q54. Which chart is most suitable for showing the percentage distribution of data?**</span>
* A. Line Chart
* B. Bar Chart
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Pie Chart**</span>
* D. Scatter Chart

> **ব্যাখ্যা:** কোনো সম্পূর্ণ ডেটাসেট (১০০%)-এর ভেতর কোন অংশের ভাগ বা শতকরা পরিমাণ (**Percentage Distribution**) কত, তা সবচেয়ে সহজে ও চোখে পড়ার মতো করে দেখায় **Pie Chart** (বৃত্তাকার চার্ট)। **উদাহরণ:** ব্যাংকের মোট ঋণের কত শতাংশ কৃষি, কত শতাংশ শিল্প এবং কত শতাংশ গৃহঋণ—তা একটি বৃত্তের বিভিন্ন স্লাইসের মাধ্যমে Pie Chart-এ দারুণভাবে বোঝানো যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Line Chart:** সময়ের সাথে কোনো মানের পরিবর্তন বা ট্রেন্ড (যেমন মাসের পর মাস শেয়ার দর বা ব্যাংকের মুনাফা) দেখাতে ব্যবহৃত হয়।
> * **Bar Chart:** বিভিন্ন ক্যাটাগরির মান পাশাপাশি রেখে তুলনা করার জন্য সবচেয়ে ভালো (যেমন ৫টি শাখার আমানতের পরিমাণ তুলনা)।
> * **Scatter Chart:** দুটি সংখ্যাসূচক ভেরিয়েবলের মধ্যে সম্পর্ক বা Correlation (যেমন বয়স ও আয়ের সম্পর্ক) দেখাতে ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q55. UX stands for:**</span>
* A. User Execution
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. User Experience**</span>
* C. Universal Extension
* D. Unified Exchange

> **ব্যাখ্যা:** **UX**-এর পূর্ণরূপ হলো **User Experience**। কোনো সফটওয়্যার, ওয়েবসাইট বা মোবাইল অ্যাপ ব্যবহার করার সময় একজন ব্যবহারকারীর সামগ্রিক অভিজ্ঞতা কেমন—তা কতটা সহজ, দ্রুত ও আরামদায়ক—সেটিই UX। **উদাহরণ:** একটি ব্যাংকের অ্যাপ দেখতে সুন্দর হওয়া হলো **UI (User Interface)**, কিন্তু মাত্র ৩ ক্লিকে ঝামেলা ছাড়াই ফান্ড ট্রান্সফার করতে পারা ও সহজ নেভিগেশন হলো ভালো **UX**।

> **অন্যান্য অপশনের কাজ:**
> * **A, C, ও D:** এগুলো UX-এর প্রকৃত কোনো পূর্ণরূপ নয়, বিভ্রান্ত করার জন্য তৈরি ভুল অপশন।

<span style="color: #1D4ED8;">**Q56. Which design principle helps you make an important object standout on the screen by making it much darker or a completely different color than the background?**</span>
* A. Balance
* B. Alignment
* C. Rhythm
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Contrast**</span>

> **ব্যাখ্যা:** UI/UX বা গ্রাফিক ডিজাইনে **Contrast (বৈসাদৃশ্য)** নীতি ব্যবহার করে কোনো গুরুত্বপূর্ণ উপাদানকে (যেমন বাটন, হেডিং বা সতর্কবার্তা) ব্যাকগ্রাউন্ডের তুলনায় সম্পূর্ণ ভিন্ন বা অনেক গাঢ়/উজ্জ্বল রঙে দেখানো হয়, যাতে ব্যবহারকারীর চোখ সাথে সাথে সেখানে যায়। **উদাহরণ:** সাদা ব্যাকগ্রাউন্ডের ব্যাংকিং অ্যাপে "Confirm Transfer" বাটনটি গাঢ় নীল বা সবুজ রঙে দেওয়া হলে তা সহজেই চোখে পড়ে—এটি Contrast-এর প্রয়োগ।

> **অন্যান্য অপশনের কাজ:**
> * **Balance:** স্ক্রিনের বাম-ডান বা চারপাশের উপাদানগুলোর ভিজ্যুয়াল ওজন সমান ও সুষম রাখা।
> * **Alignment:** লেখা, ছবি ও বাটনগুলোকে একটি সোজা কাল্পনিক লাইনের সাথে সারিবদ্ধ করে গোছানো দেখানো।
> * **Rhythm:** রঙ, ফন্ট বা স্পেসিংয়ের পুনরাবৃত্তির মাধ্যমে ডিজাইনে একটি স্বাভাবিক ছন্দ ও ধারাবাহিকতা তৈরি করা।

<span style="color: #1D4ED8;">**Q57. Which UML diagram is primarily used to represent the interactions between users and a software system?**</span>
* A. Class Diagram
* B. Sequence Diagram
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Use Case Diagram**</span>
* D. Activity Diagram

> **ব্যাখ্যা:** UML (Unified Modeling Language)-এ **Use Case Diagram** ব্যবহার করে দেখানো হয় একজন ব্যবহারকারী (Actor—যেমন গ্রাহক বা অ্যাডমিন) সফটওয়্যার সিস্টেমের সাথে কী কী কাজ বা মিথস্ক্রিয়া (Interactions—যেমন লগইন করা, টাকা তোলা, ব্যালেন্স দেখা) করতে পারবেন। এটি সফটওয়্যারের Functional Requirements সহজে বোঝার জন্য তৈরি করা হয়। **উদাহরণ:** একটি ATM সিস্টেমের Use Case Diagram-এ Customer (Actor) এবং Withdraw Cash, Check Balance (Use Cases) দেখানো হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Class Diagram:** সফটওয়্যারের ক্লাসগুলোর গঠন, অ্যাট্রিবিউট, মেথড এবং তাদের মধ্যকার সম্পর্ক (Inheritance ইত্যাদি) দেখায়।
> * **Sequence Diagram:** সময়ের ক্রম অনুযায়ী একটি অবজেক্ট থেকে আরেকটি অবজেক্টে কীভাবে মেসেজ আদান-প্রদান হয় তা দেখায়।
> * **Activity Diagram:** কাজের ধাপগুলোর প্রবাহ বা ফ্লোচার্টের মতো বিজনেস প্রসেস ও সিদ্ধান্তের ধাপগুলো দেখায়।

### Cloud Computing, AI/ML & Emerging Tech (5)

<span style="color: #1D4ED8;">**Q58. Which component processes sensor data and controls IoT devices?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Microcontroller**</span>
* B. Scanner
* C. Printer
* D. Monitor

> **ব্যাখ্যা:** **Microcontroller (MCU)** হলো একটি ছোট একক চিপ, যার ভেতরেই একটি ছোট CPU, RAM, ফ্ল্যাশ মেমোরি ও Input/Output (GPIO/ADC) পোর্ট একসাথে বসানো থাকে। IoT ডিভাইসে এটি সেন্সর থেকে তথ্য (যেমন তাপমাত্রা, আর্দ্রতা, মোশন) পড়ে, তা প্রসেস করে এবং অ্যাকচুয়েটর/মোটর বা লাইট নিয়ন্ত্রণ করে। **উদাহরণ:** ব্যাংকের এটিএম বুথে তাপমাত্রা সেন্সর ডেটা পড়ে নির্দিষ্ট তাপমাত্রার বেশি হলে স্বয়ংক্রিয়ভাবে এসি বা সতর্কবার্তা চালু করতে Arduino বা ESP32-এর মতো Microcontroller কাজ করে।

> **অন্যান্য অপশনের কাজ:**
> * **Scanner, Printer, ও Monitor:** এগুলো সাধারণ ডেস্কটপ কম্পিউটারের পেরিফেরাল ইনপুট/আউটপুট ডিভাইস, IoT (Internet of Things) সেন্সর প্রসেস করার কন্ট্রোলার চিপ নয়।

<span style="color: #1D4ED8;">**Q59. Raspberry Pi is best described as a:**</span>
* A. Microprocessor only
* B. Network Switch
* C. Sensor Module
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Single-Board Computer**</span>

> **ব্যাখ্যা:** **Raspberry Pi** হলো একটি ক্রেডিট-কার্ড আকারের **Single-Board Computer (SBC)**। অর্থাৎ একটিমাত্র সার্কিট বোর্ডের ওপরই একটি পূর্ণাঙ্গ কম্পিউটারের সব অংশ—প্রসেসর (SoC), RAM, USB পোর্ট, HDMI পোর্ট, ইথারনেট/ওয়াই-ফাই এবং GPIO পিন—বসানো থাকে এবং এতে Linux (যেমন Raspberry Pi OS)-এর মতো পূর্ণাঙ্গ অপারেটিং সিস্টেম চালানো যায়। **উদাহরণ:** ছোটখাটো অফিস সার্ভার, ডিজিটাল সাইনবোর্ড বা জটিল IoT গেটওয়ে তৈরি করতে আলাদা বড় সিপিইউ না কিনে স্বল্প খরচে Raspberry Pi ব্যবহার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Microprocessor only:** শুধু প্রসেসর চিপ একাই চলতে পারে না, কিন্তু Raspberry Pi বোর্ডে প্রসেসরের সাথে RAM (Random Access Memory) ও সব পোর্ট রয়েছে।
> * **Network Switch:** শুধু LAN (Local Area Network)-এ ডিভাইস যুক্ত করার নেটওয়ার্ক হার্ডওয়্যার।
> * **Sensor Module:** কেবল পরিবেশ থেকে ডেটা (যেমন তাপ বা শব্দ) সংগ্রহ করার ছোট সেন্সর সার্কিট।

<span style="color: #1D4ED8;">**Q60. Which cloud service model provides virtual machines, storage, and networking resources to users?**</span>
* A. Software as a Service (SaaS)
* B. Platform as a Service (PaaS)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Infrastructure as a Service (IaaS)**</span>
* D. Database as a Service (DBaaS)

> **ব্যাখ্যা:** **IaaS (Infrastructure as a Service)** ক্লাউড মডেলে ক্লাউড প্রোভাইডার ইন্টারনেটের মাধ্যমে মূল হার্ডওয়্যার অবকাঠামো—যেমন ভার্চুয়াল মেশিন (VM), স্টোরেজ ডিস্ক ও নেটওয়ার্কিং—ভাড়া দেয়। ব্যবহারকারী নিজের মতো অপারেটিং সিস্টেম ও সফটওয়্যার ইনস্টল করে চালাতে পারেন। **উদাহরণ:** ব্যাংকের আইটি টিম নিজেরা ফিজিক্যাল সার্ভার না কিনে AWS EC2 বা Microsoft Azure VM থেকে সার্ভার ভাড়া নিয়ে কোর সফটওয়্যার হোস্ট করলে সেটি IaaS।

> **অন্যান্য অপশনের কাজ:**
> * **SaaS (Software as a Service):** সরাসরি তৈরি সফটওয়্যার ব্রাউজার বা অ্যাপ দিয়ে ব্যবহার করা (যেমন Gmail, Microsoft 365, Google Drive)।
> * **PaaS (Platform as a Service):** ডেভেলপারদের কোড চালানো ও ডেপ্লয় করার রেডিমেড প্ল্যাটফর্ম দেয়, সার্ভার/OS ম্যানেজ করতে হয় না (যেমন Heroku, Google App Engine)।
> * **DBaaS (Database as a Service):** ম্যানেজড ডেটাবেস সার্ভিস দেয়, যেখানে ব্যাকআপ ও আপডেট প্রোভাইডার সামলায় (যেমন Amazon RDS (Relational Database Service), MongoDB Atlas)।

<span style="color: #1D4ED8;">**Q61. Which of the following tools is primarily used for version control?**</span>
* A. Docker
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Git**</span>
* C. Jenkins
* D. Eclipse

> **ব্যাখ্যা:** **Git** হলো একটি জনপ্রিয় **Distributed Version Control System (DVCS)**, যা সফটওয়্যার ডেভেলপারদের সোর্স কোডের প্রতিটি পরিবর্তন ট্র্যাক করতে, পুরোনো ভার্সনে ফিরে যেতে এবং একাধিক ডেভেলপারের কোড একসাথে মার্জ (Merge) করতে সাহায্য করে। **উদাহরণ:** ব্যাংকের সফটওয়্যার টিমে ১০ জন প্রোগ্রামার মিলে কাজ করার সময় কে কবে কোন লাইনে কোড বদলাল তা Git দিয়ে সংরক্ষণ করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Docker:** অ্যাপ্লিকেশনকে সব ডিপেন্ডেন্সিসহ আলাদা **Container**-এ প্যাকেজ করে চালানোর প্ল্যাটফর্ম।
> * **Jenkins:** অটোমেটিক কোড বিল্ড, টেস্ট ও ডেপ্লয়মেন্ট করার **CI/CD** অটোমেশন সার্ভার।
> * **Eclipse:** কোড লেখা ও ডিবাগ করার একটি **IDE (Integrated Development Environment)**, ভার্সন কন্ট্রোল টুল নয়।

<span style="color: #1D4ED8;">**Q62. Which device is used to protect an electrical circuit from excessive current?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Circuit Breaker**</span>
* B. Fuse
* C. Transformer
* D. Resistor

> **ব্যাখ্যা:** **Circuit Breaker** হলো এমন একটি স্বয়ংক্রিয় বৈদ্যুতিক সুইচ, যা সার্কিটে অতিরিক্ত কারেন্ট (Overload) বা শর্ট সার্কিট হলে নিজে থেকেই সংযোগ বিচ্ছিন্ন (Trip) করে যন্ত্রপাতি ও তারকে পুড়ে যাওয়ার হাত থেকে রক্ষা করে। সমস্যার সমাধান হলে একে আবার সহজেই অন (Reset) করা যায়। **উদাহরণ:** ডেটা সেন্টার বা বাসার ডিস্ট্রিবিউশন বোর্ডে থাকা MCB (Miniature Circuit Breaker) শর্ট সার্কিট হলেই ট্রিপ করে সার্ভার ও ওয়্যারিং বাঁচায়।

> **অন্যান্য অপশনের কাজ:**
> * **Fuse:** ফিউজও অতিরিক্ত কারেন্ট থেকে সার্কিট বাঁচায়, তবে এটি ভেতরের তার গলে গিয়ে একবারই কাজ করে (পুনরায় ব্যবহার করা যায় না, বদলাতে হয়); আধুনিক সিস্টেমে পুনঃব্যবহারযোগ্য সুরক্ষা হিসেবে Circuit Breaker-ই প্রধান।
> * **Transformer:** এসি (AC) ভোল্টেজ কমাতে (Step-down) বা বাড়াতে (Step-up) ব্যবহৃত হয়।
> * **Resistor:** সার্কিটে কারেন্টের প্রবাহ নিয়ন্ত্রণ বা সীমিত করে ভোল্টেজ ড্রপ তৈরি করে, ওভারলোড সুরক্ষা সুইচ নয়।

### Mathematics & Analytical Ability (10)

<span style="color: #1D4ED8;">**Q63. What is 20% of 30% of 500?**</span>
* A. 20
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 30**</span>
* C. 40
* D. 50

> **ব্যাখ্যা:** ধাপে ধাপে শতকরা হিসাব করে মান নির্ণয় করা যাক:
> * **ধাপ ১:** প্রথমে $500$-এর $30\%$ বের করি: $500 \times \frac{30}{100} = 150$।
> * **ধাপ ২:** এবার প্রাপ্ত $150$-এর $20\%$ বের করি: $150 \times \frac{20}{100} = 30$।
> * **বিকল্প (এক ধাপে):** $500 \times \frac{30}{100} \times \frac{20}{100} = 500 \times 0.30 \times 0.20 = 30$।
> 
> **উত্তর:** সঠিক উত্তর **30**। **উদাহরণ:** ৫০০ টাকার পণ্যের ওপর ৩০% দাম ধরে তার ২০% কমিশন হিসাব করলে ৩০ টাকা হয়।

<span style="color: #1D4ED8;">**Q64. If x + y \= 5 and x - y \= 3, what is the value of xy?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 4**</span>
* B. 3
* C. 15
* D. 16

> **ব্যাখ্যা:** দুটি রৈখিক সমীকরণ সমাধান করে $x$ ও $y$-এর মান বের করা যাক:
> * **ধাপ ১:** দেওয়া আছে, $x + y = 5$ ... (i) এবং $x - y = 3$ ... (ii)।
> * **ধাপ ২:** সমীকরণ (i) ও (ii) যোগ করে পাই: $(x + y) + (x - y) = 5 + 3 \implies 2x = 8 \implies x = 4$।
> * **ধাপ ৩:** $x = 4$ মানটি সমীকরণ (i)-এ বসিয়ে পাই: $4 + y = 5 \implies y = 5 - 4 = 1$।
> * **ধাপ ৪:** অতএব, $xy = 4 \times 1 = 4$।
> * **বিকল্প সূত্র:** $xy = \left(\frac{x+y}{2}\right)^2 - \left(\frac{x-y}{2}\right)^2 = \left(\frac{5}{2}\right)^2 - \left(\frac{3}{2}\right)^2 = \frac{25}{4} - \frac{9}{4} = \frac{16}{4} = 4$।
> 
> **উত্তর:** সঠিক উত্তর **4**।

<span style="color: #1D4ED8;">**Q65. Two fair coins are tossed simultaneously. What is the probability of getting exactly one head?**</span>
* A. 1/4
* B. 1/3
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 1/2**</span>
* D. 3/4

> **ব্যাখ্যা:** দুটি নিরপেক্ষ মুদ্রা (Fair Coins) একসাথে নিক্ষেপ করলে সম্ভাব্য ফলাফল নিম্নরূপ:
> * **ধাপ ১:** মোট সম্ভাব্য ফলাফল (Sample Space) = $\{\text{HH, HT, TH, TT}\}$, অর্থাৎ মোট ফলাফল $= 4$টি (এখানে $\text{H}$ = Head, $\text{T}$ = Tail)।
> * **ধাপ ২:** ঠিক একটি Head (Exactly one head) পাওয়ার অনুকূল ফলাফল = $\{\text{HT, TH}\}$, অর্থাৎ অনুকূল ফলাফল $= 2$টি।
> * **ধাপ ৩:** নির্ণেয় সম্ভাবনা (Probability) $= \frac{\text{অনুকূল ফলাফল}}{\text{মোট ফলাফল}} = \frac{2}{4} = \frac{1}{2}$।
> 
> **উত্তর:** সঠিক উত্তর **1/2**।

<span style="color: #1D4ED8;">**Q66. The present ages of a father and son are in the ratio of 4:1. After 5 years, their ages will be in the ratio of 3:1. What is the present age of the son?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 10 years**</span>
* B. 12 years
* C. 15 years
* D. 20 years

> **ব্যাখ্যা:** বয়সের অনুপাত থেকে সমীকরণ গঠন করে সমাধান করা যাক:
> * **ধাপ ১:** ধরি, পুত্রের বর্তমান বয়স $= x$ বছর এবং পিতার বর্তমান বয়স $= 4x$ বছর (যেহেতু অনুপাত $4:1$)।
> * **ধাপ ২:** $5$ বছর পর পিতার বয়স হবে $(4x + 5)$ বছর এবং পুত্রের বয়স হবে $(x + 5)$ বছর।
> * **ধাপ ৩:** প্রশ্নমতে, $\frac{4x + 5}{x + 5} = \frac{3}{1}$।
> * **ধাপ ৪:** আড়াআড়ি গুণ করে পাই: $4x + 5 = 3(x + 5) \implies 4x + 5 = 3x + 15 \implies 4x - 3x = 15 - 5 \implies x = 10$।
> 
> **উত্তর:** পুত্রের বর্তমান বয়স **10 years** (এবং পিতার বর্তমান বয়স $4 \times 10 = 40$ বছর; $5$ বছর পর হবে $45:15 = 3:1$)।

<span style="color: #1D4ED8;">**Q67. A man walking at a speed of 5 km/hr crosses a bridge in 15 minutes. What is the length of the bridge?**</span>
* A. 1000 meters
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 1250 meters**</span>
* C. 1500 meters
* D. 1750 meters

> **ব্যাখ্যা:** দূরত্ব = গতিবেগ × সময় সূত্র ব্যবহার করে সেতুর দৈর্ঘ্য বের করা যাক:
> * **ধাপ ১:** গতিবেগ $= 5\text{ km/hr} = 5 \times 1000 = 5000\text{ meters/hour}$।
> * **ধাপ ২:** সময় $= 15\text{ minutes} = \frac{15}{60}\text{ hour} = \frac{1}{4}\text{ hour}$।
> * **ধাপ ৩:** অতিক্রান্ত দূরত্ব (সেতুর দৈর্ঘ্য) $= \text{গতিবেগ} \times \text{সময়} = 5000 \times \frac{1}{4} = 1250\text{ meters}$।
> * **বিকল্প পদ্ধতি:** $60$ মিনিটে যায় $5000$ মিটার, অতএব $15$ মিনিটে যায় $\frac{5000}{60} \times 15 = 1250$ মিটার।
> 
> **উত্তর:** সেতুটির দৈর্ঘ্য **1250 meters**।

<span style="color: #1D4ED8;">**Q68. What is the sum of the interior angles of a hexagon?**</span>
* A. 360°
* B. 540°
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 720°**</span>
* D. 900°

> **ব্যাখ্যা:** যেকোনো বহুভুজের অন্তঃকোণগুলোর সমষ্টি নির্ণয়ের সূত্র হলো $(n - 2) \times 180^\circ$, যেখানে $n$ হলো বাহুর সংখ্যা:
> * **ধাপ ১:** একটি ষড়ভুজ (Hexagon)-এর বাহু সংখ্যা $n = 6$।
> * **ধাপ ২:** সূত্রে মান বসিয়ে পাই: $(6 - 2) \times 180^\circ = 4 \times 180^\circ = 720^\circ$।
> * **তুলনা:** ত্রিভুজ ($n=3$) = $180^\circ$, চতুর্ভুজ ($n=4$) = $360^\circ$, পঞ্চভুজ ($n=5$) = $540^\circ$, ষড়ভুজ ($n=6$) = $720^\circ$।
> 
> **উত্তর:** সঠিক উত্তর **720°**।

<span style="color: #1D4ED8;">**Q69. If ${2}^{(x+3)}=32$, what is the value of x?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 2**</span>
* B. 3
* C. 4
* D. 5

> **ব্যাখ্যা:** সূচক সমীকরণ সমাধান করে $x$-এর মান নির্ণয় করা যাক:
> * **ধাপ ১:** দেওয়া আছে, $2^{(x+3)} = 32$।
> * **ধাপ ২:** ডানপক্ষের $32$-কে $2$-এর ঘাত হিসেবে লিখি: $32 = 2 \times 2 \times 2 \times 2 \times 2 = 2^5$।
> * **ধাপ ৩:** সুতরাং, $2^{(x+3)} = 2^5$। যেহেতু উভয় পক্ষের ভিত্তি (Base) $2$ সমান, তাই ঘাতগুলোও (Exponents) সমান হবে: $x + 3 = 5$।
> * **ধাপ ৪:** অতএব, $x = 5 - 3 = 2$।
> 
> **উত্তর:** সঠিক উত্তর **2**।

<span style="color: #1D4ED8;">**Q70. What is the Least Common Multiple (LCM) of 12, 15, and 20?**</span>
* A. 30
* B. 45
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 60**</span>
* D. 120

> **ব্যাখ্যা:** $12, 15$ এবং $20$-এর লঘিষ্ঠ সাধারণ গুণিতক (LCM) বের করা যাক:
> * **ধাপ ১:** সংখ্যাগুলোকে মৌলিক উৎপাদকে (Prime Factors) বিশ্লেষণ করি:
>   $12 = 2^2 \times 3$
>   $15 = 3 \times 5$
>   $20 = 2^2 \times 5$
> * **ধাপ ২:** LCM বের করতে প্রতিটি মৌলিক উৎপাদকের সর্বোচ্চ ঘাত নিয়ে গুণ করি: $2^2 \times 3 \times 5 = 4 \times 3 \times 5 = 60$।
> * **ধাপ ৩ (যাচাই):** $60$-কে $12, 15$ ও $20$ তিনটি দিয়েই নিঃশেষে ভাগ করা যায় এবং এর চেয়ে ছোট কোনো সাধারণ গুণিতক নেই।
> 
> **উত্তর:** সঠিক উত্তর **60**।

<span style="color: #1D4ED8;">**Q71. A pipe can fill a water tank in 20 minutes, and a second pipe can fill the tank in 30 minutes. If both pipes are opened together, how long will it take to fill the tank?**</span>
* A. 10 minutes
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 12 minutes**</span>
* C. 15 minutes
* D. 25 minutes

> **ব্যাখ্যা:** দুটি নল একত্রে কাজ করলে প্রতি মিনিটের কাজের অংশ যোগ করে মোট সময় বের করা যাক:
> * **ধাপ ১:** প্রথম নলটি $20$ মিনিটে পূর্ণ করে, তাই $1$ মিনিটে পূর্ণ করে $= \frac{1}{20}$ অংশ।
> * **ধাপ ২:** দ্বিতীয় নলটি $30$ মিনিটে পূর্ণ করে, তাই $1$ মিনিটে পূর্ণ করে $= \frac{1}{30}$ অংশ।
> * **ধাপ ৩:** দুটি নল একসাথে খোলা থাকলে $1$ মিনিটে পূর্ণ হবে $= \frac{1}{20} + \frac{1}{30} = \frac{3 + 2}{60} = \frac{5}{60} = \frac{1}{12}$ অংশ।
> * **ধাপ ৪:** যেহেতু $1$ মিনিটে $\frac{1}{12}$ অংশ পূর্ণ হয়, তাই সম্পূর্ণ ট্যাঙ্ক ($1$ অংশ) পূর্ণ হতে সময় লাগবে $= 12$ মিনিট।
> * **শর্টকাট সূত্র:** $\frac{a \times b}{a + b} = \frac{20 \times 30}{20 + 30} = \frac{600}{50} = 12$ মিনিট।
> 
> **উত্তর:** সঠিক উত্তর **12 minutes**।

<span style="color: #1D4ED8;">**Q72. Which of the following is the largest?**</span>
* A. 1/2
* B. 2/3
* C. 3/4
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 4/5**</span>

> **ব্যাখ্যা:** প্রদত্ত ভগ্নাংশগুলোর মধ্যে বৃহত্তমটি বের করতে প্রতিটি ভগ্নাংশকে দশমিকে রূপান্তর করি:
> * **ধাপ ১:** $\frac{1}{2} = 0.50$
> * **ধাপ ২:** $\frac{2}{3} \approx 0.67$
> * **ধাপ ৩:** $\frac{3}{4} = 0.75$
> * **ধাপ ৪:** $\frac{4}{5} = 0.80$
> * **তুলনা:** যেহেতু $0.80 > 0.75 > 0.67 > 0.50$, তাই সবচেয়ে বড় ভগ্নাংশ হলো $\frac{4}{5}$।
> * **শর্টকাট:** প্রকৃত ভগ্নাংশগুলোর লব ও হরের পার্থক্য সমান (এখানে প্রতিটিতেই পার্থক্য $1$) হলে, যে ভগ্নাংশের লব ও হর সবচেয়ে বড়, সেটিই বৃহত্তম।
> 
> **উত্তর:** সঠিক উত্তর **4/5**।

### General Knowledge — Bangladesh Affairs (5)

<span style="color: #1D4ED8;">**Q73. During the Liberation War of 1971, the city of Dhaka was under which sector?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Sector 2**</span>
* B. Sector 4
* C. Sector 7
* D. Sector 11

<span style="color: #1D4ED8;">**Q74. Which is the first private commercial bank established in Bangladesh?**</span>
* A. National Bank Limited
* B. The City Bank Limited
* C. Islami Bank Bangladesh Limited
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. AB Bank Limited**</span>

<span style="color: #1D4ED8;">**Q75. What is the official fiscal year (financial year) of Bangladesh?**</span>
* A. January to December
* B. April to March
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. July to June**</span>
* D. October to September

<span style="color: #1D4ED8;">**Q76. Which institution acts as the "Clearing House" for all scheduled banks in Bangladesh?**</span>
* A. Sonali Bank
* B. Ministry of Finance
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Bangladesh Bank**</span>
* D. Agrani Bank

<span style="color: #1D4ED8;">**Q77. Which is the only coral island in Bangladesh?**</span>
* A. Maheshkhali
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Saint Martin's**</span>
* C. Kutubdia
* D. Nijhum Dwip

### General Knowledge — International Affairs & Current Affairs (3)

<span style="color: #1D4ED8;">**Q78. Where is the headquarters of SAARC (South Asian Association for Regional Cooperation) located?**</span>
* A. Dhaka
* B. New Delhi
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Kathmandu**</span>
* D. Colombo

<span style="color: #1D4ED8;">**Q79. Which vitamin is naturally produced in the human body when exposed to sunlight?**</span>
* A. Vitamin A
* B. Vitamin B
* C. Vitamin C
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Vitamin D**</span>

<span style="color: #1D4ED8;">**Q80. What is the capital city of Australia?**</span>
* A. Sydney
* B. Melbourne
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Canberra**</span>
* D. Perth

### English (10)

<span style="color: #1D4ED8;">**Q81. Fill in the blank with the correct pronoun: Between you and ___, I don't think he is the right person for the job.**</span>
* A. I
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. me**</span>
* C. mine
* D. myself

<span style="color: #1D4ED8;">**Q82. Complete the conditional sentence: If I had known you were in the hospital, I ___ to visit you.**</span>
* A. would go
* B. will go
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. would have gone**</span>
* D. had gone

<span style="color: #1D4ED8;">**Q83. Choose the correct question tag: Let's go for a walk by the river, ___?**</span>
* A. will you
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. shall we**</span>
* C. don't we
* D. do us

<span style="color: #1D4ED8;">**Q84. Identify the correct spelling:**</span>
* A. Comittee
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Committee**</span>
* C. Committeee
* D. Comitee

<span style="color: #1D4ED8;">**Q85. Bread and butter ___ my favorite breakfast.**</span>
* A. are
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. is**</span>
* C. were
* D. have been

<span style="color: #1D4ED8;">**Q86. Identify the correct sentence:**</span>
* A. He is senior than me.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. He is senior to me.**</span>
* C. He is more senior than me.
* D. He is senior from me.

<span style="color: #1D4ED8;">**Q87. One-word substitution: A person who writes or compiles a dictionary is called a ___.**</span>
* A. Calligrapher
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Lexicographer**</span>
* C. Cartographer
* D. Choreographer

<span style="color: #1D4ED8;">**Q88. Choose the correct question tag: He hardly ever speaks to anyone, ___?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. does he**</span>
* B. doesn't he
* C. did he
* D. didn't he

<span style="color: #1D4ED8;">**Q89. Right form of verbs: By the time you arrive, we ___ the work.**</span>
* A. will finish
* B. finished
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. will have finished**</span>
* D. finish

<span style="color: #1D4ED8;">**Q90. Change the voice: "Open the window."**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Let the window be opened.**</span>
* B. Let the window open.
* C. The window should be opened.
* D. Let the window opened.

### Bangla (10)

<span style="color: #1D4ED8;">**Q91. 'পরীক্ষা' শব্দের সঠিক সন্ধি বিচ্ছেদ কোনটি?**</span>
* A. পরি + ইক্ষা
* B. পরী + ঈক্ষা
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. পরি + ঈক্ষা**</span>
* D. পর + ঈক্ষা

<span style="color: #1D4ED8;">**Q92. 'নীলপদ্ম' কোন সমাসের উদাহরণ?**</span>
* A. দ্বন্দ্ব সমাস
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. কর্মধারয় সমাস**</span>
* C. তৎপুরুষ সমাস
* D. বহুব্রীহি সমাস

<span style="color: #1D4ED8;">**Q93. যা দমন করা কষ্টকর, তাকে এক কথায় কী বলে?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. দুর্দমনীয়**</span>
* B. দুর্লভ
* C. দুর্গম
* D. দুর্ধর্ষ

<span style="color: #1D4ED8;">**Q94. নিচের কোন বানানটি শুদ্ধ?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. মুমূর্ষু**</span>
* B. মুমুর্ষু
* C. মূমূর্ষু
* D. মুমূর্ষ

<span style="color: #1D4ED8;">**Q95. 'অরণ্যে রোদন' বাগধারাটির অর্থ কী?**</span>
* A. বনে কান্না করা
* B. বৃথা চেষ্টা
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. নিষ্ফল আবেদন**</span>
* D. ভীষণ দুঃখ

<span style="color: #1D4ED8;">**Q96. 'কবর' কবিতাটি কে লিখেছেন?**</span>
* A. কাজী নজরুল ইসলাম
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. জসীমউদ্‌দীন**</span>
* C. রবীন্দ্রনাথ ঠাকুর
* D. জীবনানন্দ দাশ

<span style="color: #1D4ED8;">**Q97. 'অগ্নি' শব্দের সমার্থক শব্দ কোনটি নয়?**</span>
* A. পাবক
* B. হুতাশন
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. প্রসূন**</span>
* D. অনল

<span style="color: #1D4ED8;">**Q98. বাক্য প্রয়োগের ক্ষেত্রে নিচের কোনটি অশুদ্ধ?**</span>
* A. সকল সদস্য সভায় উপস্থিত ছিলেন।
* B. সদস্যগণ সভায় উপস্থিত ছিলেন।
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. সকল সদস্যগণ সভায় উপস্থিত ছিলেন।**</span>
* D. প্রত্যেক সদস্য সভায় উপস্থিত ছিলেন।

<span style="color: #1D4ED8;">**Q99. 'লাল মেঘ' — এখানে 'লাল' কোন পদ?**</span>
* A. বিশেষ্য
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. বিশেষণ**</span>
* C. সর্বনাম
* D. অব্যয়

<span style="color: #1D4ED8;">**Q100. 'গীতাঞ্জলি' কাব্যের জন্য রবীন্দ্রনাথ ঠাকুর কত সালে নোবেল পুরস্কার পান?**</span>
* A. ১৯১১
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. ১৯১৩**</span>
* C. ১৯১৫
* D. ১৯১৪

---

## 4. Senior Officer (IT) - 25.07.2026 — 49 Questions

### Data Structures, Algorithms & Theory of Computation (1)

<span style="color: #1D4ED8;">**Q1. Which scheduling algorithm may cause starvation?**</span>
* A. Round Robin
* B. FCFS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Priority**</span>
* D. Multilevel Queue

> **ব্যাখ্যা:** **Priority Scheduling**-এ উচ্চ অগ্রাধিকারের (High Priority) কাজগুলো আগে CPU পায়। ফলে নতুন নতুন উচ্চ অগ্রাধিকারের কাজ ক্রমাগত আসতে থাকলে কম অগ্রাধিকারের (Low Priority) প্রসেসটি কখনোই CPU না পেয়ে অনন্তকাল অপেক্ষায় থাকতে পারে—একেই **Starvation** বলে (যা সমাধানের উপায় হলো **Aging**)। **উদাহরণ:** ব্যাংকের কাউন্টারে বারবার ভিআইপি গ্রাহক আসতে থাকলে সাধারণ লাইনের গ্রাহক ঘণ্টার পর ঘণ্টা দাঁড়িয়ে থাকলেও সেবা পাবেন না।

> **অন্যান্য অপশনের কাজ:**
> * **Round Robin:** প্রতিটি প্রসেসকে সমান নির্দিষ্ট সময় (**Time Quantum**) দেয়, তাই কোনো প্রসেস Starvation-এ পড়ে না।
> * **FCFS (First-Come, First-Served):** যে আগে আসে সে আগে সেবা পায়, তাই এখানেও Starvation হয় না।
> * **Multilevel Queue:** প্রসেসগুলোকে বিভিন্ন কিউতে ভাগ করে চালায় (তবে স্ট্যান্ডার্ড পাঠ্যবইয়ে Starvation-এর প্রধান উদাহরণ হলো Priority Scheduling)।

### Web Technologies & APIs (1)

<span style="color: #1D4ED8;">**Q2. What is the use of Client-side scripting?**</span>
* A. PHP
* B. Java Servlet
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. JavaScript**</span>
* D. ASP.NET

> **ব্যাখ্যা:** **Client-side Scripting** বলতে এমন প্রোগ্রামিং কোডকে বোঝায় যা ওয়েব সার্ভারের বদলে সরাসরি ব্যবহারকারীর ওয়েব ব্রাউজারে (Client Machine) রান করে। ওয়েবপেজকে জীবন্ত ও ইন্টারঅ্যাক্টিভ করতে প্রধানত **JavaScript** ব্যবহৃত হয়। **উদাহরণ:** ব্যাংকের ওয়েবসাইটে ভুল মোবাইল নম্বর দিলে ফর্ম সাবমিট করার আগেই যে লাল সতর্কবার্তা দেখায়, তা ব্রাউজারে JavaScript-ই করে।

> **অন্যান্য অপশনের কাজ:**
> * **PHP (Hypertext Preprocessor), Java Servlet, ASP.NET:** এগুলো সবই **Server-side** প্রযুক্তি, যেগুলো মূল ওয়েব সার্ভারে রান হয়ে ডেটাবেজের কাজ সম্পন্ন করে।

### Computer Networks & Data Communication (1)

<span style="color: #1D4ED8;">**Q3. Whis is the Port number of HTTPS?**</span>
* A. 21
* B. 25
* C. 80
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 443**</span>

> **ব্যাখ্যা:** **HTTPS (Hypertext Transfer Protocol Secure)** নিরাপদ ও এনক্রিপ্টেড (TLS/SSL) ওয়েব যোগাযোগের জন্য ডিফল্টভাবে **TCP Port 443** ব্যবহার করে। **উদাহরণ:** আপনি যখন কোনো ব্যাংকের ওয়েবসাইটে (`https://...`) লগইন করেন, তখন আপনার ব্রাউজার পোর্ট `443` দিয়ে সার্ভারের সাথে তালাবদ্ধ বা এনক্রিপ্টেড সংযোগ তৈরি করে।

> **অন্যান্য অপশনের কাজ:**
> * **Port 21:** **FTP (File Transfer Protocol)**-এর কন্ট্রোল পোর্ট (ফাইল আদান-প্রদান)।
> * **Port 25:** **SMTP (Simple Mail Transfer Protocol)**-এর পোর্ট (ইমেইল পাঠানো)।
> * **Port 80:** সাধারণ অনিরাপদ **HTTP (HyperText Transfer Protocol)**-এর পোর্ট (এনক্রিপশন ছাড়া ওয়েব ট্রাফিক)।

### Operating Systems & System Administration (1)

<span style="color: #1D4ED8;">**Q4. A deadlock avoidance algorithm dynamically examines ___ to ensure that a circular wait condition can never exist.**</span>
* A. Operating system
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Resource allocation**</span>
* C. System storage state
* D. CPU resources

> **ব্যাখ্যা:** **Deadlock Avoidance** অ্যালগরিদম (যেমন **Banker's Algorithm**) সিস্টেমের **Resource Allocation State** (কোন প্রসেসকে কতটুকু রিসোর্স দেওয়া হয়েছে এবং ভবিষ্যতে কতটুকু লাগতে পারে) সার্বক্ষণিক পরীক্ষা করে। এটি নিশ্চিত করে যে সিস্টেম সবসময় **Safe State**-এ থাকে, ফলে কখনোই **Circular Wait** তৈরি হয়ে ডেডলক হতে পারে না। **উদাহরণ:** ব্যাংকের লোন ম্যানেজার নতুন লোন দেওয়ার আগে হিসাব করে নেন হাতে পর্যাপ্ত রিজার্ভ আছে কি না, যাতে সব গ্রাহকের টাকা আটকে গিয়ে ব্যাংক অচল না হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Operating system:** পুরো কম্পিউটার সিস্টেম পরিচালনাকারী মূল সফটওয়্যার।
> * **System storage state:** হার্ডডিস্ক বা SSD (Solid State Drive)-তে কতটুকু খালি জায়গা আছে তা নির্দেশ করে।
> * **CPU (Central Processing Unit) resources:** কেবল প্রসেসরের কোর বা সময়কে বোঝায়; ডেডলক এড়াতে সব ধরনের রিসোর্স বণ্টন অবস্থা দেখতে হয়।

### Computer Architecture, Hardware, Digital Logic Design & EEE (4)

<span style="color: #1D4ED8;">**Q5. In J-K Flip Flop, when J \= 1 K \= 1 which mode is used?**</span>
* A. Set Mode
* B. Reset Mode
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Toggle Mode**</span>
* D. No Change Mode

> **ব্যাখ্যা:** ডিজিটাল লজিকে **J-K Flip-Flop**-এর চারটি ইনপুট অবস্থার মধ্যে যখন **$J = 1$ এবং $K = 1$** হয়, তখন আউটপুট **Toggle Mode**-এ কাজ করে—অর্থাৎ প্রতি ক্লক পালসে পূর্বের আউটপুট উল্টে যায় (`0` থাকলে `1` এবং `1` থাকলে `0` হয়, $Q_{next} = \overline{Q}$)। **উদাহরণ:** সিঁড়ির বা ঘরের এক-বোতামের পুশ সুইচের মতো—লাইট জ্বললে চাপ দিলে নিভে যায়, নিভলে চাপ দিলে জ্বলে ওঠে (ডিজিটাল কাউন্টার তৈরিতে এটি বহুল ব্যবহৃত)।

> **অন্যান্য অপশনের কাজ:**
> * **Set Mode ($J=1, K=0$):** আউটপুটকে `1` করে।
> * **Reset Mode ($J=0, K=1$):** আউটপুটকে `0` করে।
> * **No Change Mode ($J=0, K=0$):** পূর্বের মান অপরিবর্তিত থাকে।

<span style="color: #1D4ED8;">**Q6. Convert: (1E.53)₁₆ \= (?)₈**</span>
* A. (35.246)₈
* B. (46.246)₈
* C. (26.246)₈
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. (36.246)₈**</span>

> **ব্যাখ্যা:** Hexadecimal থেকে সরাসরি Octal-এ নিতে হলে প্রথমে প্রতিটি অঙ্ককে ৪-বিট Binary-তে নিয়ে তারপর ৩-বিট করে গ্রুপ করতে হয়:
> * **ধাপ ১ (Hexadecimal $\to$ ৪-বিট Binary):**
>   * $1 = 0001$, $E (14) = 1110$, $5 = 0101$, $3 = 0011$
>   * সুতরাং $(1E.53)_{16} = (00011110.01010011)_2$
> * **ধাপ ২ (Binary $\to$ ৩-বিট Octal গ্রুপ):** দশমিক বিন্দুর বাম দিকে ডান-থেকে-বামে এবং ডান দিকে বাম-থেকে-ডানে ৩টি করে বিট সাজাই (ডানে কম পড়লে `0` যোগ করি):
>   * পূর্ণাংশ: `000` `011` `110` $\to 0\; 3\; 6 = 36$
>   * ভগ্নাংশ: `010` `100` `110` $\to 2\; 4\; 6 = .246$
> * **চূড়ান্ত উত্তর:** $(36.246)_8$

<span style="color: #1D4ED8;">**Q7. A + AB \= A; What type of theorem is this?**</span>
* A. Associative Theorem
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Absorption Theorem**</span>
* C. Distributive Theorem
* D. Complement Theorem

> **ব্যাখ্যা:** বুলিয়ান অ্যালজেব্রায় $A + AB = A$ সূত্রটিকে **Absorption Theorem (শোষণ উপপাদ্য)** বলে, কারণ এখানে দ্বিতীয় পদটি প্রথম পদের মধ্যে শোষিত হয়ে যায়। প্রমাণ: $A + AB = A(1 + B) = A \cdot 1 = A$ (যেহেতু বুলিয়ান লজিকে $1 + B = 1$)। **উদাহরণ:** ডিজিটাল সার্কিট ডিজাইনে অপ্রয়োজনীয় লজিক গেট কমিয়ে সার্কিট সহজ ও সাশ্রয়ী করতে এটি ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Associative Theorem:** $(A + B) + C = A + (B + C)$ বা $(A \cdot B) \cdot C = A \cdot (B \cdot C)$।
> * **Distributive Theorem:** $A(B + C) = AB + AC$ বা $A + BC = (A+B)(A+C)$।
> * **Complement Theorem:** $A + \overline{A} = 1$ এবং $A \cdot \overline{A} = 0$।

<span style="color: #1D4ED8;">**Q8. Which are not performance characteristics of hard disk?**</span>
* A. data transfer time
* B. response time
* C. power consumption
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. shelf life**</span>

> **ব্যাখ্যা:** একটি হার্ডডিস্ক কাজ করার সময় কতটা ভালো বা দ্রুত চলছে তা বিচার করা হয় **Data transfer time** (ডেটা পড়ার/লেখার গতি), **Response time** (রিকোয়েস্টের সাড়া দিতে সময়) এবং **Power consumption** (বিদ্যুৎ খরচ) দিয়ে। কিন্তু **Shelf life** (ব্যবহার না করে স্টোরে ফেলে রাখলে কতদিন টিকে থাকে) কোনো অপারেশনাল বা পারফরম্যান্স বৈশিষ্ট্য নয়।

> **অন্যান্য অপশনের কাজ:**
> * **Data transfer time:** সেকেন্ডে কত মেগাবাইট ডেটা স্থানান্তর হয় (Throughput)।
> * **Response time:** Seek time ও Rotational latency মিলিয়ে ডেটা পেতে মোট বিলম্ব।
> * **Power consumption:** ডেটা সেন্টারে শত শত ডিস্ক চালানোর বিদ্যুৎ ও কুলিং খরচের গুরুত্বপূর্ণ মাপকাঠি।

### Cyber Security, Cryptography & Software Security (4)

<span style="color: #1D4ED8;">**Q9. What are the physical security measures in a data center to prevent data hacking?**</span>
* A. Encryption and Firewall
* B. Data backup and RAID configuration
* C. Antivirus and Password policy
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Fingerprint-based access control and CCTV surveillance**</span>

> **ব্যাখ্যা:** **Physical Security** বলতে সার্ভার রুম বা ডেটা সেন্টারে সরাসরি মানুষ ঢুকে যেন সার্ভারের ক্ষতি করতে বা পেনড্রাইভ দিয়ে ডেটা চুরি করতে না পারে, তার বাস্তব নিরাপত্তা ব্যবস্থাকে বোঝায়—যেমন **Fingerprint/Biometric Access Control**, **CCTV Surveillance**, **Smart Card Door Lock** এবং **Security Guard**। **উদাহরণ:** ব্যাংকের ডেটা সেন্টারের মূল সার্ভার রুমে কেবল অনুমোদিত ইঞ্জিনিয়ারের আঙুলের ছাপ মিললে তবেই দরজা খোলে এবং পুরো সময় ক্যামেরায় রেকর্ড থাকে।

> **অন্যান্য অপশনের কাজ:**
> * **Encryption and Firewall:** এগুলো **Logical/Network Security** ব্যবস্থা (অর্থাৎ ইন্টারনেট বা নেটওয়ার্ক দিয়ে আক্রমণ ঠেকায়)।
> * **Data backup and RAID (Redundant Array of Independent Disks) configuration:** এগুলো ডেটা হারানো ঠেকাতে ও **Availability** নিশ্চিত করতে ব্যবহৃত হয়।
> * **Antivirus and Password policy:** এগুলো **Endpoint/Software Security**-র অংশ।

<span style="color: #1D4ED8;">**Q10. If data is stored in a SQL database, which attack is possible to hack the data?**</span>
* A. Phishing Attack
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SQL Injection Attack**</span>
* C. DDoS Attack
* D. Man-in-the-Middle Attack

> **ব্যাখ্যা:** **SQL Injection (SQLi)** হলো এমন একটি সাইবার আক্রমণ যেখানে হ্যাকার ওয়েবসাইটের ইনপুট বক্সে (যেমন লগইন ফর্ম বা সার্চ বক্স) সাধারণ লেখার বদলে ক্ষতিকর **SQL কোড** (যেমন `' OR '1'='1`) বসিয়ে সরাসরি ডেটাবেজে প্রবেশ করে এবং গ্রাহকের তথ্য চুরি বা নষ্ট করে। **উদাহরণ:** ইন্টারনেট ব্যাংকিংয়ের লগইন বক্সে পাসওয়ার্ড যাচাই এড়িয়ে পুরো কাস্টমার টেবিল ডাম্প করে নেওয়া (এটি ঠেকাতে **Prepared Statements / Parameterized Queries** ব্যবহৃত হয়)।

> **অন্যান্য অপশনের কাজ:**
> * **Phishing Attack:** ভুয়া ইমেইল বা নকল ওয়েবসাইটের মাধ্যমে ইউজারকে ফাঁদে ফেলে পাসওয়ার্ড/OTP চুরি করা।
> * **DDoS (Distributed Denial of Service) Attack:** অসংখ্য ভুয়া রিকোয়েস্ট পাঠিয়ে সার্ভারকে অচল (Down) করে দেওয়া।
> * **Man-in-the-Middle (MitM (Man-in-the-Middle)) Attack:** ইউজার ও সার্ভারের মাঝখানে গোপনে নেটওয়ার্ক ট্রাফিকে আড়ি পাতা বা ডেটা পরিবর্তন করা।

<span style="color: #1D4ED8;">**Q11. What is the useful technique of Password security?**</span>
* A. Storing passwords in a text file
* B. Encryption
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Salted Hash**</span>
* D. Plain text storage

> **ব্যাখ্যা:** ডেটাবেজে পাসওয়ার্ড নিরাপদ রাখার সবচেয়ে কার্যকর ও স্ট্যান্ডার্ড পদ্ধতি হলো **Salted Hash**। এতে ব্যবহারকারীর পাসওয়ার্ডের সাথে একটি অনন্য র‍্যান্ডম স্ট্রিং (**Salt**) যোগ করে একমুখী **Hash Function** (যেমন `bcrypt`, `Argon2`) দিয়ে রূপান্তর করে রাখা হয়। ফলে হ্যাকার ডেটাবেজ চুরি করলেও আসল পাসওয়ার্ড বের করতে পারে না এবং **Rainbow Table** অ্যাটাকও ব্যর্থ হয়। **উদাহরণ:** দুই গ্রাহক একই পাসওয়ার্ড (`bank123`) দিলেও আলাদা Salt থাকার কারণে ডেটাবেজে দুজনের হ্যাশ কোড সম্পূর্ণ ভিন্ন দেখাবে।

> **অন্যান্য অপশনের কাজ:**
> * **Plain text / Text file:** পাসওয়ার্ড সরাসরি পড়া যায় বলে চরম অনিরাপদ।
> * **Encryption:** এটি দুইমুখী প্রক্রিয়া—একটি Key দিয়ে লক করা হয় ও সেই Key দিয়ে আবার খোলা যায়; তাই Key চুরি হলে সব পাসওয়ার্ড ফাঁস হয়ে যাবে।

<span style="color: #1D4ED8;">**Q12. What is Firewall?**</span>
* A. A device used for printing documents
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. A network security system that filters network traffic**</span>
* C. A software used for creating presentations
* D. A device used for storing data

> **ব্যাখ্যা:** **Firewall** হলো একটি নেটওয়ার্ক নিরাপত্তা ব্যবস্থা (হার্ডওয়্যার বা সফটওয়্যার), যা পূর্বনির্ধারিত নিরাপত্তা নিয়ম (Security Rules) অনুযায়ী নেটওয়ার্কে আসা এবং নেটওয়ার্ক থেকে যাওয়া ট্রাফিক ফিল্টার করে অননুমোদিত প্রবেশ বা সাইবার আক্রমণ আটকায়। **উদাহরণ:** ব্যাংকের প্রধান গেটের নিরাপত্তারক্ষীর মতো—পরিচয়পত্র দেখে বৈধ লোককে ঢুকতে দেয়, আর সন্দেহজনক বা অননুমোদিত ব্যক্তিকে গেটেই আটকে দেয়।

> **অন্যান্য অপশনের কাজ:**
> * **Printing documents:** এটি **Printer**-এর কাজ।
> * **Creating presentations:** এটি **Microsoft PowerPoint** বা Google Slides-এর কাজ।
> * **Storing data:** এটি **Hard Disk / SSD (Solid State Drive)**-এর কাজ।

### Software Engineering & System Design (SDLC) (1)

<span style="color: #1D4ED8;">**Q13. Which Git command is used in file local repository?**</span>
* A. git clone
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. git init**</span>
* C. git push
* D. git pull

> **ব্যাখ্যা:** কম্পিউটারের একটি সাধারণ ফোল্ডারকে নতুন **Local Git Repository** হিসেবে তৈরি ও ট্র্যাকিং শুরু করতে `git init` কমান্ড ব্যবহার করা হয় (এটি ফোল্ডারের ভেতরে একটি লুকানো `.git` ডিরেক্টরি তৈরি করে)। **উদাহরণ:** নতুন কোনো ব্যাংকিং সফটওয়্যার প্রজেক্ট শুরু করার সময় ডেভেলপার প্রথম দিনই কোড পরিবর্তনের ইতিহাস সংরক্ষণ করতে `git init` চালান।

> **অন্যান্য অপশনের কাজ:**
> * **git clone:** GitHub বা GitLab-এর মতো রিমোট সার্ভার থেকে বিদ্যমান প্রজেক্টের কপি নিজের পিসিতে নামিয়ে আনে।
> * **git push:** লোকাল রিপোজিটরির নতুন কমিটগুলো রিমোট সার্ভারে পাঠায়।
> * **git pull:** রিমোট সার্ভার থেকে দলের অন্যদের করা নতুন পরিবর্তনগুলো নিজের লোকালে নিয়ে আসে।

### Cloud Computing, AI/ML & Emerging Tech (1)

<span style="color: #1D4ED8;">**Q14. Which Algorithm used in Artificial neural network?**</span>
* A. Dijkstra Algorithm
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Backpropagation Algorithm**</span>
* C. Kruskal Algorithm
* D. Prim's Algorithm

> **ব্যাখ্যা:** **Artificial Neural Network (ANN)**-কে প্রশিক্ষণ (Train) দেওয়ার মূল অ্যালগরিদম হলো **Backpropagation Algorithm**। এতে প্রথমে সামনের দিকে হিসাব করে আউটপুট বের করা হয়; তারপর আসল উত্তরের সাথে কতটুকু ভুল (Error) হলো তা হিসাব করে পেছনের দিকে (Output থেকে Input-এ) গিয়ে প্রতিটি সংযোগের ওজন (**Weights**) সংশোধন করা হয়। **উদাহরণ:** মক টেস্টে ভুল করার পর শিক্ষক ভুল ধরিয়ে দিলে আপনি যেমন পরের পরীক্ষার জন্য পড়া শুধরে নেন, Backpropagation-ও ঠিক সেভাবেই AI মডেলকে নিখুঁত করে।

> **অন্যান্য অপশনের কাজ:**
> * **Dijkstra Algorithm:** গ্রাফে একটি উৎস থেকে অন্য নোডে যাওয়ার সবচেয়ে ছোট পথ (Shortest Path) বের করে।
> * **Kruskal Algorithm ও Prim's Algorithm:** উভয়ই ওয়েটেড গ্রাফ থেকে **Minimum Spanning Tree (MST (Minimum Spanning Tree))** বের করার গ্রিডি অ্যালগরিদম।

### Mathematics & Analytical Ability (4)

<span style="color: #1D4ED8;">**Q15. If a sum of money doubles itself in 8 years at simple interest, what is the rate of interest?**</span>
* A. 10%
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 12.5%**</span>
* C. 15%
* D. 20%

> **ব্যাখ্যা:** সরল সুদের ক্ষেত্রে আসল ($P$) ৮ বছরে দ্বিগুণ ($2P$) হলে মোট সুদ ($I$) হবে $2P - P = P$।
> * **ধাপ ১ (সূত্র):** $I = \frac{P \times r \times t}{100}$
> * **ধাপ ২ (মান বসানো):** $P = \frac{P \times r \times 8}{100}$
> * **ধাপ ৩ (সমাধান):** উভয় পাশ থেকে $P$ বাদ দিলে পাই, $1 = \frac{8r}{100} \implies r = \frac{100}{8} = \mathbf{12.5\%}$
>
> **উদাহরণ:** ব্যাংকে ৮ বছরে ১ লক্ষ টাকা দ্বিগুণ হয়ে ২ লক্ষ টাকা হতে হলে বার্ষিক সরল সুদের হার **১২.৫%** হতে হবে।

<span style="color: #1D4ED8;">**Q16. If x + y \= 12 and xy \= 32, what is the value of ${x}^{2}+{y}^{2}$?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 80**</span>
* B. 100
* C. 144
* D. 64

> **ব্যাখ্যা:** বীজগণিতের সূত্র ব্যবহার করে ধাপে ধাপে সমাধান:
> * **দেওয়া আছে:** $x + y = 12$ এবং $xy = 32$
> * **ধাপ ১ (সূত্র):** $x^2 + y^2 = (x + y)^2 - 2xy$
> * **ধাপ ২ (মান বসানো):** $= (12)^2 - 2(32)$
> * **ধাপ ৩ (হিসাব):** $= 144 - 64 = \mathbf{80}$
>
> **যাচাই:** এখানে $x=8$ ও $y=4$ ধরলে $8+4=12$ এবং $8 \times 4=32$ হয়; সুতরাং $8^2 + 4^2 = 64 + 16 = \mathbf{80}$।

<span style="color: #1D4ED8;">**Q17. A boat goes 24 km upstream and 28 km downstream in 6 hours. It goes 30 km upstream and 21 km downstream in 6 hours. What is the speed of the boat in still water?**</span>
* A. 5 km/h
* B. 4 km/h
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 8 km/h**</span>
* D. 6 km/h

> **ব্যাখ্যা:** ধরি, স্রোতের প্রতিকূলে (Upstream) নৌকার বেগ $= u$ km/h এবং অনুকূলে (Downstream) বেগ $= v$ km/h। ধরি $a = \frac{1}{u}$ এবং $b = \frac{1}{v}$।
> * **ধাপ ১ (সমীকরণ গঠন):**
>   1. $24a + 28b = 6$
>   2. $30a + 21b = 6$
> * **ধাপ ২ ($b$ অপসারণ):** সমীকরণ (১)-কে $3$ দিয়ে এবং সমীকরণ (২)-কে $4$ দিয়ে গুণ করে বিয়োগ করি:
>   * $72a + 84b = 18$
>   * $120a + 84b = 24$
>   * বিয়োগফল: $48a = 6 \implies a = \frac{1}{8} \implies u = \mathbf{8\text{ km/h}}$
> * **ধাপ ৩ ($v$ ও স্থির পানিতে বেগ):** $24\left(\frac{1}{8}\right) + 28b = 6 \implies 3 + 28b = 6 \implies b = \frac{3}{28} \implies v = \frac{28}{3} \approx 9.33\text{ km/h}$।
>   সুতরাং স্থির পানিতে নৌকার বেগ $= \frac{u + v}{2} = \frac{8 + 9.33}{2} \approx \mathbf{8.67\text{ km/h}}$।
>
> **নোট:** প্রশ্নপত্রে দ্বিতীয় অংশের সময়ের সংখ্যায় (যেমন $6$ ঘণ্টার বদলে ভিন্ন মান) টাইপিং ত্রুটি থাকায় সরাসরি হিসাবে $8.67\text{ km/h}$ আসে; তবে প্রদত্ত উত্তরপত্র ও নিকটতম পূর্ণসংখ্যা/প্রতিকূল বেগ ($u=8$) অনুযায়ী অপশন **C (8 km/h)** সঠিক ধরা হয়েছে।

<span style="color: #1D4ED8;">**Q18. The perimeter of a rectangle is 40 cm and its length is 12 cm. What is its area?**</span>
* A. 120 sq cm
* B. 144 sq cm
* C. 100 sq cm
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 96 sq cm**</span>

> **ব্যাখ্যা:** আয়তক্ষেত্রের পরিসীমা (Perimeter) ও দৈর্ঘ্য (Length) থেকে প্রস্থ (Width) বের করে ক্ষেত্রফল (Area) নির্ণয়:
> * **দেওয়া আছে:** পরিসীমা $= 40\text{ cm}$, দৈর্ঘ্য ($l$) $= 12\text{ cm}$
> * **ধাপ ১ (সূত্র):** পরিসীমা $= 2(l + w) = 40 \implies l + w = 20$
> * **ধাপ ২ (প্রস্থ নির্ণয়):** প্রস্থ ($w$) $= 20 - 12 = 8\text{ cm}$
> * **ধাপ ৩ (ক্ষেত্রফল নির্ণয়):** ক্ষেত্রফল $= l \times w = 12 \times 8 = \mathbf{96\text{ sq cm}}$

### General Knowledge — Bangladesh Affairs (10)

<span style="color: #1D4ED8;">**Q19. Which country is the largest trading partner of Bangladesh?**</span>
* A. India
* B. USA
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. China**</span>
* D. Japan

<span style="color: #1D4ED8;">**Q20. Which year did Bangladesh become a member of the United Nations?**</span>
* A. 1972
* B. 1973
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 1974**</span>
* D. 1975

<span style="color: #1D4ED8;">**Q21. Which of the following countries is NOT a neighbor of Bangladesh?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Afghanistan**</span>
* B. Nepal
* C. Myanmar
* D. Bhutan

<span style="color: #1D4ED8;">**Q22. What does RTGS stand for in banking?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Real-Time Gross Settlement**</span>
* B. Ready Transaction Gross System
* C. Reserve Transfer Gross System
* D. Real-Time General Settlement

<span style="color: #1D4ED8;">**Q23. Which river separates Bangladesh from Myanmar?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Naf**</span>
* B. Karnaphuli
* C. Teesta
* D. Halda

<span style="color: #1D4ED8;">**Q24. Which index is primarily used to measure the inflation rate in a country?**</span>
* A. GDP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. CPI**</span>
* C. FDI
* D. HDI

<span style="color: #1D4ED8;">**Q25. Which organization regulates the stock market in Bangladesh?**</span>
* A. Bangladesh Bank
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. BSEC**</span>
* C. NBR
* D. DSE

<span style="color: #1D4ED8;">**Q26. The Padma Multipurpose Bridge is how many kilometers long?**</span>
* A. 4.8 km
* B. 5.8 km
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 6.15 km**</span>
* D. 7.15 km

<span style="color: #1D4ED8;">**Q27. CBS full form**</span>
* A. Central Banking System
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Core Banking Solution**</span>
* C. Computer Banking Service
* D. Central Bank Software

> **ব্যাখ্যা:** ব্যাংকিং খাতে **CBS**-এর পূর্ণরূপ হলো **Core Banking Solution**। এটি একটি কেন্দ্রীয় সফটওয়্যার ব্যবস্থা, যার মাধ্যমে একটি ব্যাংকের সকল শাখা, ATM, মোবাইল অ্যাপ ও ইন্টারনেট ব্যাংকিং রিয়েল-টাইমে কেন্দ্রীয় সার্ভারের সাথে যুক্ত থাকে। **উদাহরণ:** ঢাকায় খোলা ব্যাংক অ্যাকাউন্টে সিলেটের শাখা বা যেকোনো ATM থেকে তাৎক্ষণিক টাকা জমা-উত্তোলন (**Anywhere, Anytime Banking**) সম্ভব হয় CBS-এর মাধ্যমেই।

> **অন্যান্য অপশনের কাজ:**
> * **Central Banking System / Computer Banking Service / Central Bank Software:** এগুলো প্রচলিত ব্যাংকিং আইটি পরিভাষায় CBS-এর সঠিক পূর্ণরূপ নয়।

<span style="color: #1D4ED8;">**Q28. What is the full meaning of RTGS?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Real Time Gross Settlement**</span>
* B. Real Transfer Global System
* C. Rapid Transaction Guarantee Service
* D. Real Time Gateway System

> **ব্যাখ্যা:** ব্যাংকিং লেনদেনে **RTGS**-এর পূর্ণরূপ হলো **Real Time Gross Settlement**। এর মাধ্যমে একটি ব্যাংক থেকে অন্য ব্যাংকে বড় অঙ্কের টাকা কোনো ব্যাচ বা অপেক্ষা ছাড়াই **তাৎক্ষণিকভাবে (Real-Time)** এবং **একটি লেনদেন হিসেবে আলাদাভাবে (Gross Settlement)** নিষ্পত্তি হয়। **উদাহরণ:** বাংলাদেশে সাধারণত ১ লক্ষ টাকা বা তার বেশি অঙ্কের জরুরি তহবিল এক ব্যাংক থেকে অন্য ব্যাংকে কয়েক সেকেন্ডেই পাঠাতে বাংলাদেশ ব্যাংকের RTGS সিস্টেম ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Real Transfer Global System / Rapid Transaction Guarantee Service / Real Time Gateway System:** এগুলো ভুল বিকল্প; আন্তর্জাতিক ওয়্যার ট্রান্সফারের জন্য **SWIFT** এবং ছোট/সাধারণ ইলেকট্রনিক ফান্ড ট্রান্সফারের জন্য **BEFTN / NPSB** ব্যবহৃত হয়।

### General Knowledge — International Affairs & Current Affairs (1)

<span style="color: #1D4ED8;">**Q29. Where is the headquarters of the World Bank located?**</span>
* A. New York
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Washington D.C.**</span>
* C. Geneva
* D. London

### English (10)

<span style="color: #1D4ED8;">**Q30. Identify the correct synonym for "Resilient."**</span>
* A. Vulnerable
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Elastic**</span>
* C. Rigid
* D. Lazy

> **ব্যাখ্যা:** Resilient \= সহনশীল, দ্রুত স্বাভাবিক অবস্থায় ফিরে আসতে সক্ষম।

<span style="color: #1D4ED8;">**Q31. Fill in the blank: "Fifty miles ___ a long distance."**</span>
* A. are
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. is**</span>
* C. has
* D. have

> **ব্যাখ্যা:** যখন দূরত্ব, সময় বা অর্থের পরিমাণকে একটি একক হিসেবে বিবেচনা করা হয়, তখন Singular Verb ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q32. Choose the correctly spelled word.**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Bureaucracy**</span>
* B. Bureaucracy
* C. Bureaucracy
* D. Bureaucracy

> <span style="color: #DC2626;">**নোট:**</span> সবগুলো অপশনেই সঠিক বানান `Bureaucracy` ছাপা হয়েছে।
> **ব্যাখ্যা:** Bureaucracy \= আমলাতন্ত্র।

<span style="color: #1D4ED8;">**Q33. Choose the appropriate preposition: "He parted ___ his friends in tears."**</span>
* A. with
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. from**</span>
* C. by
* D. of

> **ব্যাখ্যা:** : সে চোখের জলে তার বন্ধুদের কাছ থেকে বিদায় নিল। **Exam Tip:** Part from someone \= বিদায় নেওয়া। Part with something \= কোনো কিছু ত্যাগ করা।

<span style="color: #1D4ED8;">**Q34. Change the voice: "Shut the door."**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Let the door be shut.**</span>
* B. The door should be shut.
* C. Let the door shut.
* D. Shut the door.

> **ব্যাখ্যা:** Imperative sentence-এর Passive Voice করার নিয়ম: **Let + Object + be + V3** Active: Shut the door. Passive: Let the door be shut.

<span style="color: #1D4ED8;">**Q35. "A piece of cake" means—**</span>
* A. A difficult task
* B. A sweet dessert
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. An easy task**</span>
* D. A small portion

> **ব্যাখ্যা:** "A piece of cake" is an idiom that means something very easy to do. বাংলা অর্থ: খুব সহজ কাজ। Example: The exam was a piece of cake.

<span style="color: #1D4ED8;">**Q36. Which one is the correct sentence?**</span>
* A. One of my friend is going.
* B. One of my friends are going.
* C. One of my friend are going.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. One of my friends is going.**</span>

> **ব্যাখ্যা:** One of + Possessive Adjective + Plural Noun + Singular Verb. এখানে "friends" Plural হলেও মূল Subject হলো "One", তাই Singular Verb "is" ব্যবহৃত হয়েছে। বাংলা অর্থ: আমার বন্ধুদের মধ্যে একজন যাচ্ছে।

<span style="color: #1D4ED8;">**Q37. The adjective form of "Sun" is:**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Sunny**</span>
* B. Solat
* C. Sol
* D. Sunday

> **ব্যাখ্যা:** Sunny is an adjective meaning full of sunshine or having a lot of sunlight. Sun \= Noun Sunny \= Adjective বাংলা অর্থ: Sunny \= রৌদ্রোজ্জ্বল।

<span style="color: #1D4ED8;">**Q38. Fill in the blank: "I prefer tea ___ coffee."**</span>
* A. than
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. to**</span>
* C. over
* D. for

> **ব্যাখ্যা:** Prefer-এর ক্ষেত্রে দুটি বিষয়ের মধ্যে তুলনা করতে সাধারণত নিচের structure ব্যবহৃত হয়: **Prefer + A + to + B** বাংলা অর্থ: আমি কফির চেয়ে চা বেশি পছন্দ করি।

<span style="color: #1D4ED8;">**Q39. What is the plural form of "Datum"?**</span>
* A. Datums
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Data**</span>
* C. Datae
* D. Dati

> **ব্যাখ্যা:** Datum-এর traditional plural form হলো Data. | Singular | Plural | | ----- | ----- | | Datum | Data | | Medium | Media | | Bacterium | Bacteria | | Criterion | Criteria | | Phenomenon | Phenomena | **Exam Tip:** Traditionally, Datum is singular and Data is plural. তবে আধুনিক ইংরেজিতে Data-কে Singular Noun হিসেবেও ব্যবহার করা হয়।

### Bangla (10)

<span style="color: #1D4ED8;">**Q40. সংশয় এর বিপরীত শব্দ কী?**</span>
* A. সন্দেহ
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. প্রত্যয়**</span>
* C. দ্বিধা
* D. ভয়

<span style="color: #1D4ED8;">**Q41. কাজী নজরুল ইসলাম এর প্রথম কাব্যগ্রন্থ কোনটি?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. অগ্নিবীণা**</span>
* B. বিষের বাঁশী
* C. ভাঙার গান
* D. দোলনচাঁপা

<span style="color: #1D4ED8;">**Q42. কবর কবিতাটির রচয়িতা কে?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. জসীমউদ্‌দীন**</span>
* B. কাজী নজরুল ইসলাম
* C. রবীন্দ্রনাথ ঠাকুর
* D. জীবনানন্দ দাশ

<span style="color: #1D4ED8;">**Q43. ভাষায় মূল উপাদান কোনটি?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. ধ্বনি**</span>
* B. শব্দ
* C. বাক্য
* D. বর্ণ

<span style="color: #1D4ED8;">**Q44. রত্নাকর শব্দের সন্ধি বিচ্ছেদ কোনটি?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. রত্ন + আকর**</span>
* B. রত্ন নাকর
* C. রত্ন + কর
* D. রত্ন আকার

<span style="color: #1D4ED8;">**Q45. যার ক্লান্তি নেই, এক কথায় কি বলে?**</span>
* A. কর্মঠ
* B. পরিশ্রমী
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. অক্লান্ত**</span>
* D. উদ্যমী

<span style="color: #1D4ED8;">**Q46. সমাস শব্দের অর্থ নিচের কোনটি?**</span>
* A. মিলন
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. সংক্ষেপণ**</span>
* C. পদের মিলন
* D. বিস্তৃতি

<span style="color: #1D4ED8;">**Q47. নিচের কোন বানানটি শুদ্ধ?**</span>
* A. মুমূর্ষু
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. মুমুর্ষু**</span>
* C. মূমূর্ষু
* D. মুমুর মুহ

<span style="color: #1D4ED8;">**Q48. নদী শব্দের বিপরীত শব্দ কি?**</span>
* A. খাল
* B. সাগর
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. পাহাড়**</span>
* D. হ্রদ

<span style="color: #1D4ED8;">**Q49. অর্ধচন্দ্র বাগধারা মানে কি?**</span>
* A. অল্প চাঁদ
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. গলাধাক্কা দিয়ে বের করে দেয়া**</span>
* C. অর্ধেক কাজ করা
* D. চাঁদের মতো সুন্দর

---

## 5. Senior Officer (IT) - 22.05.2026 — 46 Questions

### Programming Languages & OOP (5)

<span style="color: #1D4ED8;">**Q1. Which statement always executes at least one block?**</span>
* A. if
* B. switch
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. if-else**</span>
* D. none

> **ব্যাখ্যা:** প্রোগ্রামিংয়ে **`if-else`** স্টেটমেন্টে দুটি বিকল্প পথ থাকে—শর্ত (**Condition**) সত্য (True) হলে `if` ব্লক রান হয়, আর মিথ্যা (False) হলে অবশ্যই `else` ব্লক রান হয়। তাই পরিস্থিতি যাই হোক না কেন, `if-else` কাঠামোয় **অন্তত একটি ব্লক অবশ্যই এক্সিকিউট হয়**। **উদাহরণ:** গ্রাহকের অ্যাকাউন্টে পর্যাপ্ত টাকা থাকলে টাকা তোলা সফল হবে (`if`), না থাকলে "Insufficient Balance" দেখাবে (`else`)—কোনো না কোনো একটি মেসেজ অবশ্যই আসবে।

> **অন্যান্য অপশনের কাজ:**
> * **if:** শর্ত মিথ্যা হলে ভেতরের ব্লক একবারও রান করে না।
> * **switch:** যদি `default` কেস না থাকে এবং কোনো `case` না মেলে, তবে কোনো ব্লকই রান করে না।

<span style="color: #1D4ED8;">**Q2. What is the output for the following C code segment?**</span>

```c
int i;
if ( printf ("0") ) i = 5;
else i = 3;
printf("%d", i);
```
* A. 3
* B. 5
* C. 03
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 05**</span>

> **ব্যাখ্যা:** C প্রোগ্রামিংয়ে `printf()` ফাংশন শুধু স্ক্রিনে টেক্সট প্রিন্টই করে না, বরং **মোট কয়টি ক্যারেক্টার প্রিন্ট করেছে** তার সংখ্যা (Integer) রিটার্ন করে। ধাপে ধাপে নির্বাহ:
> * **ধাপ ১:** `if ( printf("0") )` লাইনে ভেতরের `printf("0")` প্রথমে স্ক্রিনে **`0`** প্রিন্ট করে।
> * **ধাপ ২:** যেহেতু `"0"`-তে **১টি** ক্যারেক্টার আছে, তাই এটি `1` রিটার্ন করে। ফলে শর্ত দাঁড়ায় `if (1)`।
> * **ধাপ ৩:** C-তে `0` ছাড়া যেকোনো সংখ্যা (যেমন `1`) মানেই **True**। তাই `i = 5;` কার্যকর হয় (`else` অংশ বাদ পড়ে)।
> * **ধাপ ৪:** শেষের `printf("%d", i);` প্রিন্ট করে **`5`**।
> * **চূড়ান্ত আউটপুট:** পাশাপাশি `0` এবং `5` প্রিন্ট হয়ে **`05`** দেখায়।

<span style="color: #1D4ED8;">**Q3. What is the output for the following C code segment?**</span>

```c
int i;
if ( printf ("0") ) i = 5;
else i = 3;
printf("%d", i);
```
* A. 3
* B. 5
* C. 03
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 05**</span>

> **ব্যাখ্যা:** *(লক্ষ্য করুন: প্রশ্নপত্রে Q19 ও Q20 একই C কোড দিয়ে দেওয়া হয়েছে।)*
> C প্রোগ্রামিংয়ে `printf()` ফাংশন স্ক্রিনে প্রিন্ট করার পর সফলভাবে প্রিন্ট হওয়া মোট ক্যারেক্টারের সংখ্যা রিটার্ন করে:
> * **ধাপ ১:** `if ( printf("0") )` প্রথমে স্ক্রিনে **`0`** প্রিন্ট করে এবং ১টি ক্যারেক্টার প্রিন্ট করায় `1` রিটার্ন করে।
> * **ধাপ ২:** `if (1)` সত্য (True) হওয়ায় `i = 5;` সেট হয় (`else` ব্লকে যায় না)।
> * **ধাপ ৩:** পরের `printf("%d", i);` স্ক্রিনে **`5`** প্রিন্ট করে, ফলে মোট আউটপুট হয় **`05`**।

<span style="color: #1D4ED8;">**Q4. What is the full form of IDE in programming?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Integrated Development Environment**</span>
* B. Internet Development Environment
* C. Internal Design Engine
* D. Integrated Data Execution

> **ব্যাখ্যা:** সফটওয়্যার ডেভেলপমেন্টে **IDE**-এর পূর্ণরূপ হলো **Integrated Development Environment**। এটি এমন একটি সফটওয়্যার যাতে প্রোগ্রামারের কাজের জন্য কোড এডিটর, কম্পাইলার/ইন্টারপ্রেটার এবং ভুল ধরার ডিবাগার—সব টুল এক ছাতার নিচে সমন্বিত (Integrated) থাকে। **উদাহরণ:** VS Code, IntelliJ IDEA, Eclipse বা PyCharm।

> **অন্যান্য অপশনের কাজ:**
> * **Internet Development Environment / Internal Design Engine / Integrated Data Execution:** এগুলো সব ভুল বিকল্প।

<span style="color: #1D4ED8;">**Q5. Which command is used for a single-line comment in Java?**</span>
* A. / Comment \*/
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. // Comment**</span>
* C. <\!-- Comment -->
* D. # Comment

> **ব্যাখ্যা:** Java প্রোগ্রামিং ভাষায় এক লাইনের মন্তব্য বা **Single-line Comment** লেখার জন্য লাইনের শুরুতে **`//`** (Double Slash) ব্যবহার করা হয়। কম্পাইলার `//`-এর পরের লেখাগুলোকে প্রোগ্রাম হিসেবে রান করে না, কেবল কোড বোঝার নোট হিসেবে রেখে দেয়।

> **অন্যান্য অপশনের কাজ:**
> * **`/* Comment */`:** একাধিক লাইনের (**Multi-line**) কমেন্ট লেখার জন্য Java/C-তে ব্যবহৃত হয় (অপশন A-তে শুরুর `*` চিহ্ন বাদ পড়েছে)।
> * **`<!-- Comment -->`:** **HTML (HyperText Markup Language) এবং XML (eXtensible Markup Language)** ডকুমেন্টে কমেন্ট লেখার নিয়ম।
> * **`# Comment`:** **Python, Bash বা Shell Script**-এ এক লাইনের কমেন্ট লেখার নিয়ম।

### Data Structures, Algorithms & Theory of Computation (2)

<span style="color: #1D4ED8;">**Q6. Which of the following is a Tautology?**</span>
* A. P → ¬P
* B. P → P
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. P ∨ ¬P**</span>
* D. ¬P

> **ব্যাখ্যা:** **Tautology** হলো এমন একটি যৌগিক যুক্তি বা স্টেটমেন্ট যা তার ইনপুটের **সব সম্ভাব্য সত্য-মিথ্যা (True/False) মানের জন্যই সর্বদা সত্য (True)** হয়। এখানে **$P \lor \neg P$** (Law of Excluded Middle) সবসময় সত্য:
> * যদি $P = \text{True}$ হয়, তবে $\text{True} \lor \text{False} = \mathbf{\text{True}}$
> * যদি $P = \text{False}$ হয়, তবে $\text{False} \lor \text{True} = \mathbf{\text{True}}$
> **উদাহরণ:** "হয় বৃষ্টি হবে, অথবা বৃষ্টি হবে না" — এই কথাটি আবহাওয়া যাই হোক না কেন সবসময়ই সত্য।

> **অন্যান্য অপশনের কাজ:**
> * **$P \to \neg P$:** $P$ সত্য হলে ফলাফল মিথ্যা হয়, তাই Tautology নয়।
> * **$\neg P$:** $P$ সত্য হলে এটি মিথ্যা হয়, তাই Tautology নয়।
> * **$P \to P$:** *(নোট: যুক্তিবিজ্ঞানে $P \to P$-ও সব মানের জন্য True হওয়ায় Tautology, তবে প্রচলিত পরীক্ষার উত্তরপত্র অনুযায়ী এখানে মানসম্মত উদাহরণ হিসেবে **$P \lor \neg P$** সঠিক ধরা হয়েছে।)*

<span style="color: #1D4ED8;">**Q7. Which traversal method is used to visit nodes in a tree?**</span>
* A. Deque
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. BFS**</span>
* C. Queue
* D. Stack

> **ব্যাখ্যা:** Tree বা Graph ডেটা স্ট্রাকচারের প্রতিটি নোড একবার করে পরিদর্শন করার একটি স্ট্যান্ডার্ড অ্যালগরিদম বা পদ্ধতি হলো **BFS (Breadth-First Search)**, যা ট্রি-র লেভেল অনুযায়ী (Level-by-level) উপরের স্তর থেকে নিচের স্তরের নোডগুলো ভিজিট করে। **উদাহরণ:** প্রতিষ্ঠানের অর্গানাইজেশন চার্টে প্রথমে CEO, তারপর সব GM, এরপর সব Manager—এভাবে ধাপে ধাপে সবার তথ্য দেখা।

> **অন্যান্য অপশনের কাজ:**
> * **Deque, Queue, Stack:** এগুলো সরাসরি ট্রাভার্সাল মেথড নয়, বরং ডেটা রাখার **Data Structure** (যেমন BFS (Breadth-First Search) চালাতে Queue এবং DFS (Depth-First Search) চালাতে Stack ব্যবহৃত হয়)।

### Computer Networks & Data Communication (10)

<span style="color: #1D4ED8;">**Q8. Which is a Class A IP Address?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 10.25.16.5**</span>
* B. 172.16.10.1
* C. 192.168.1.10
* D. 224.0.0.5

> **ব্যাখ্যা:** IPv4 ঠিকানার প্রথম অংশ (First Octet)-এর মান অনুযায়ী ক্লাস নির্ধারণ করা হয়। **Class A**-এর রেঞ্জ হলো **`1` থেকে `126`** পর্যন্ত। যেহেতু `10.25.16.5`-এর প্রথম অক্টেট `10` (`1–126`-এর মধ্যে), তাই এটি একটি **Class A** IP Address। **উদাহরণ:** বড় কর্পোরেট ব্যাংক বা টেক কোম্পানির বিশাল অভ্যন্তরীণ নেটওয়ার্কে `10.x.x.x` সিরিজের Class A IP বেশি ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **172.16.10.1:** প্রথম অক্টেট `172` (`128–191`-এর মধ্যে), তাই এটি **Class B** IP (Internet Protocol)।
> * **192.168.1.10:** প্রথম অক্টেট `192` (`192–223`-এর মধ্যে), তাই এটি **Class C** IP (Internet Protocol)।
> * **224.0.0.5:** প্রথম অক্টেট `224` (`224–239`-এর মধ্যে), যা **Class D** (Multicast-এর জন্য সংরক্ষিত; যেমন OSPF (Open Shortest Path First) রাউটিং)।

<span style="color: #1D4ED8;">**Q9. Routing is performed at which layer of the OSI model?**</span>
* A. Physical Layer
* B. Data Link Layer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Network Layer**</span>
* D. Transport Layer

> **ব্যাখ্যা:** OSI মডেলের Layer 3 অর্থাৎ **Network Layer**-এ **Routing** সম্পন্ন হয়। এই লেয়ারটি IP Address ব্যবহার করে এক নেটওয়ার্ক থেকে অন্য নেটওয়ার্কে ডেটা প্যাকেট পৌঁছানোর সেরা পথ (Best Path) নির্ধারণ করে। **উদাহরণ:** ঢাকার একটি শাখার কম্পিউটার থেকে চট্টগ্রামের শাখার সার্ভারে টাকা ট্রান্সফারের ডেটা কোন কোন **Router** হয়ে দ্রুত পৌঁছাবে, তা Network Layer ঠিক করে দেয়।

> **অন্যান্য অপশনের কাজ:**
> * **Physical Layer (Layer 1):** তার বা ওয়াই-ফাইয়ের মাধ্যমে ডেটাকে `0` ও `1` বিট/ইলেকট্রিক সিগন্যাল হিসেবে পাঠায় (যেমন Hub, Repeater)।
> * **Data Link Layer (Layer 2):** একই নেটওয়ার্কের ভেতরে **MAC (Media Access Control) Address** ব্যবহার করে ফ্রেম আদান-প্রদান করে (যেমন Switch)।
> * **Transport Layer (Layer 4):** **TCP/UDP (Transmission Control Protocol / User Datagram Protocol)** পোর্ট ব্যবহার করে প্রান্ত-থেকে-প্রান্তে (End-to-End) নির্ভরযোগ্য ডেটা ডেলিভারি নিশ্চিত করে।

<span style="color: #1D4ED8;">**Q10. Which is a Private IP Address?**</span>
* A. 8.8.8.8
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 172.16.5.10**</span>
* C. 200.1.1.1
* D. 150.10.10.5

> **ব্যাখ্যা:** **Private IP Address** কেবল অফিস বা বাসার অভ্যন্তরীণ নেটওয়ার্কে (LAN) ব্যবহৃত হয় এবং সরাসরি পাবলিক ইন্টারনেটে রাউট করা যায় না। RFC 1918 অনুযায়ী Private IP-এর ৩টি রেঞ্জ রয়েছে:
> * Class A: `10.0.0.0 – 10.255.255.255`
> * Class B: `172.16.0.0 – 172.31.255.255`
> * Class C: `192.168.0.0 – 192.168.255.255`
> এখানে **`172.16.5.10`** ঠিকানাটি Class B-এর Private IP রেঞ্জের ভেতরে পড়ে। **উদাহরণ:** ব্যাংকের অভ্যন্তরীণ পিসিগুলো `172.16.x.x` Private IP দিয়ে নিজেদের মধ্যে কথা বলে এবং NAT-এর মাধ্যমে ইন্টারনেটে যুক্ত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **8.8.8.8:** এটি Google-এর অত্যন্ত পরিচিত **Public DNS (Domain Name System) Server** IP (Internet Protocol)।
> * **200.1.1.1 ও 150.10.10.5:** এগুলো RFC 1918 প্রাইভেট রেঞ্জের বাইরে অবস্থিত **Public IP (Internet Protocol) Address**।

<span style="color: #1D4ED8;">**Q11. What is Single Center Cable?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Single-mode Fiber Optic Cable**</span>
* B. Coaxial Cable
* C. Twisted Pair Cable
* D. Multi-mode Fiber Cable

> **ব্যাখ্যা:** **Single-mode Fiber Optic Cable**-এর ভেতরের কেন্দ্রে (Core) মাত্র একটি সরু কাঁচের পাথ বা সেন্টার থাকে (প্রায় ৮–১০ মাইক্রোমিটার), যার ভেতর দিয়ে লেজার রশ্মির একটি মাত্র আলোক তরঙ্গ (Single Mode) বহু কিলোমিটার দূর পর্যন্ত প্রায় কোনো সিগন্যাল ক্ষয় ছাড়াই দ্রুতগতিতে যেতে পারে—এটিই এখানে "Single Center Cable" হিসেবে বোঝানো হয়েছে। **উদাহরণ:** ব্যাংকের হেড অফিস থেকে দূরবর্তী ব্রাঞ্চ বা ডেটা সেন্টারের মধ্যে উচ্চগতির লিজড লাইন সংযোগে এটি ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Coaxial Cable:** ভেতরে একটি তামার তার ও চারপাশে জালের মতো শিল্ডিং থাকে (ডিশ টিভি বা কেবল ইন্টারনেটে ব্যবহৃত)।
> * **Twisted Pair Cable:** জোড়ায় জোড়ায় পেঁচানো তামার তার (যেমন অফিসের LAN (Local Area Network)-এ Cat5e/Cat6 কেবল)।
> * **Multi-mode Fiber Cable:** এর কোর তুলনামূলক মোটা এবং একাধিক আলোক পথ একই সাথে চলে; স্বল্প দূরত্বের (যেমন একই ভবনের ভেতর) নেটওয়ার্কে ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q12. What is the broadcast address of 192.168.10.1/26?**</span>
* A. 192.168.10.0
* B. 192.168.10.62
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 192.168.10.63**</span>
* D. 192.168.10.255

> **ব্যাখ্যা:** `192.168.10.1/26`-এর Broadcast Address বের করার ধাপসমূহ:
> * **ধাপ ১ (Network ও Host বিট):** `/26` মানে ৩২ বিটের মধ্যে ২৬টি Network bit এবং বাকি $32 - 26 = 6$ টি Host bit।
> * **ধাপ ২ (Block Size নির্ণয়):** একটি `/26` সাবনেটে মোট IP সংখ্যা $= 2^6 = \mathbf{64}$ (অথবা Subnet Mask `255.255.255.192` থেকে $256 - 192 = 64$)।
> * **ধাপ ৩ (সাবনেট রেঞ্জ):** ৬৪ করে ভাগ করলে সাবনেটগুলো হয়: `0–63`, `64–127`, `128–191`, `192–255`।
> * **ধাপ ৪ (ঠিকানা নির্ণয়):** যেহেতু `192.168.10.1` প্রথম রেঞ্জে (`0–63`) অবস্থিত, তাই এই রেঞ্জের শেষ ঠিকানা অর্থাৎ **`192.168.10.63`** হলো Broadcast Address।

> **অন্যান্য অপশনের কাজ:**
> * **192.168.10.0:** এটি এই `/26` সাবনেটের **Network Address** (প্রথম ঠিকানা)।
> * **192.168.10.62:** এটি শেষ ব্যবহারযোগ্য **Usable Host IP (Internet Protocol)**।
> * **192.168.10.255:** এটি সাবনেটিং না করলে (`/24` হলে) Broadcast Address হতো।

<span style="color: #1D4ED8;">**Q13. Which command is used to test connectivity between devices?**</span>
* A. ipconfig
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. ping**</span>
* C. tracert
* D. nslookup

> **ব্যাখ্যা:** নেটওয়ার্কে এক ডিভাইস থেকে আরেক ডিভাইস বা সার্ভার পর্যন্ত সংযোগ ঠিক আছে কি না তা পরীক্ষা করতে **`ping`** কমান্ড ব্যবহার করা হয়। এটি ICMP Echo Request পাঠিয়ে উত্তর ফিরে আসতে কত মিলিসেকেন্ড (Latency) লাগে তা দেখায়। **উদাহরণ:** ব্রাঞ্চ থেকে হেড অফিসের কোর ব্যাংকিং সার্ভারে কানেকশন পাওয়া না গেলে টেকনিশিয়ান প্রথমেই কমান্ড প্রম্পটে `ping <server-ip>` দিয়ে সংযোগ যাচাই করেন।

> **অন্যান্য অপশনের কাজ:**
> * **ipconfig:** নিজের কম্পিউটারের বর্তমান IP (Internet Protocol) Address, Subnet Mask ও Default Gateway দেখায়।
> * **tracert:** আপনার পিসি থেকে গন্তব্য সার্ভার পর্যন্ত ডেটা কোন কোন রাউটার (Hop) ঘুরে যাচ্ছে তার পথ দেখায়।
> * **nslookup:** কোনো ডোমেইন নামের (যেমন `google.com`) বিপরীতে DNS (Domain Name System) সার্ভার থেকে তার IP (Internet Protocol) Address খুঁজে বের করে।

<span style="color: #1D4ED8;">**Q14. What is the HTTPs Port Number?**</span>
* A. 21
* B. 80
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 443**</span>
* D. 2

> **ব্যাখ্যা:** **HTTPS (Hypertext Transfer Protocol Secure)** নিরাপদ ও এনক্রিপ্টেড (TLS/SSL) ওয়েব যোগাযোগের জন্য স্ট্যান্ডার্ড **TCP Port 443** ব্যবহার করে। **উদাহরণ:** অনলাইন ব্যাংকিং বা ই-কমার্স ওয়েবসাইটে তালা (Padlock) চিহ্নসহ সংযোগ তৈরি হয় পোর্ট `443`-এর মাধ্যমে।

> **অন্যান্য অপশনের কাজ:**
> * **Port 21:** **FTP** (ফাইল ট্রান্সফার) প্রোটোকলের কন্ট্রোল পোর্ট।
> * **Port 80:** এনক্রিপশন ছাড়া সাধারণ **HTTP (HyperText Transfer Protocol)** ওয়েব ট্রাফিকের পোর্ট।
> * **Port 2:** এটি কোনো স্ট্যান্ডার্ড ওয়েব প্রোটোকলের পোর্ট নয়।

<span style="color: #1D4ED8;">**Q15. Which is a Layer 2 Device?**</span>
* A. Router
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Switch**</span>
* C. Gateway
* D. Repeater

> **ব্যাখ্যা:** OSI মডেলের **Layer 2 (Data Link Layer)** ডিভাইস হলো **Switch**। এটি একই নেটওয়ার্কের (LAN) ভেতরে প্রতিটি ডিভাইসের ফিজিক্যাল **MAC Address** চিনে রাখে এবং কেবল নির্দিষ্ট গন্তব্য পোর্টে ডেটা ফ্রেম পৌঁছে দেয়। **উদাহরণ:** ব্যাংকের একটি ফ্লোরের সব কম্পিউটার, প্রিন্টার ও বায়োমেট্রিক মেশিন একটি Network Switch-এর সাথে তার দিয়ে যুক্ত থাকে।

> **অন্যান্য অপশনের কাজ:**
> * **Router:** **Layer 3 (Network Layer)** ডিভাইস, যা IP (Internet Protocol) Address দেখে ভিন্ন ভিন্ন নেটওয়ার্কের মধ্যে ডেটা পাঠায়।
> * **Gateway:** সাধারণত **Layer 7** বা একাধিক লেয়ারে কাজ করে দুটি ভিন্ন প্রোটোকল বা নেটওয়ার্ককে যুক্ত করে।
> * **Repeater:** **Layer 1 (Physical Layer)** ডিভাইস, যা কেবল দুর্বল হয়ে যাওয়া সিগন্যালকে শক্তিশালী করে।

<span style="color: #1D4ED8;">**Q16. Which Routing Protocol Uses Hop Count as a Metric?**</span>
* A. OSPF
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. RIP**</span>
* C. BGP
* D. EIGRP

> **ব্যাখ্যা:** **RIP (Routing Information Protocol)** হলো একটি Distance-Vector রাউটিং প্রোটোকল, যা গন্তব্যে পৌঁছানোর সেরা পথ নির্বাচনের মাপকাঠি (Metric) হিসেবে কেবল **Hop Count** (মাঝখানে কয়টি রাউটার পার হতে হচ্ছে) ব্যবহার করে। RIP-এ সর্বোচ্চ **১৫টি Hop** অনুমোদিত (১৬ মানে Unreachable)। **উদাহরণ:** ছোট অফিসে ৩টি রাউটারের মধ্যে যে পথে কম সংখ্যক রাউটার আছে, লিংকের গতি যাই হোক না কেন RIP সেই পথই বেছে নেবে।

> **অন্যান্য অপশনের কাজ:**
> * **OSPF (Open Shortest Path First):** Link-State প্রোটোকল, যা মেট্রিক হিসেবে লিংকের গতি বা Bandwidth-ভিত্তিক **Cost** ব্যবহার করে।
> * **BGP (Border Gateway Protocol):** ইন্টারনেটের বৃহৎ নেটওয়ার্কগুলোর (Autonomous Systems) মধ্যে ব্যবহৃত Path-Vector প্রোটোকল (AS-Path ও পলিসি দেখে)।
> * **EIGRP (Enhanced Interior Gateway Routing Protocol):** Cisco-র উন্নত প্রোটোকল, যা Bandwidth এবং Delay-সহ একাধিক মেট্রিক ব্যবহার করে।

<span style="color: #1D4ED8;">**Q17. What is DHCP?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Dynamic Host Configuration Protocol**</span>
* B. Data Host Control Protocol
* C. Digital Hypertext Configuration Protocol
* D. Dynamic Hardware Communication Protocol

> **ব্যাখ্যা:** নেটওয়ার্কে **DHCP**-এর পূর্ণরূপ হলো **Dynamic Host Configuration Protocol**। নেটওয়ার্কে কোনো নতুন কম্পিউটার, ল্যাপটপ বা মোবাইল যুক্ত হলেই DHCP সার্ভার স্বয়ংক্রিয়ভাবে সেটিকে একটি খালি **IP Address**, Subnet Mask, Default Gateway ও DNS তথ্য বরাদ্দ দেয় (UDP Port 67 ও 68 ব্যবহার করে)। **উদাহরণ:** ব্যাংকের অফিসে বা বাসার Wi-Fi-এ যুক্ত হলেই হাতে লিখে IP না বসিয়ে যে সাথে সাথে ইন্টারনেট পাওয়া যায়, তা DHCP-র কারণেই।

> **অন্যান্য অপশনের কাজ:**
> * **Data Host Control / Digital Hypertext / Dynamic Hardware Communication Protocol:** এগুলো সব ভুল পূর্ণরূপ।

### Database Management Systems (DBMS & SQL) (6)

<span style="color: #1D4ED8;">**Q18. Which SQL command is used to retrieve data from a database?**</span>
* A. INSERT
* B. UPDATE
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SELECT**</span>
* D. DELETE

> **ব্যাখ্যা:** SQL-এ ডেটাবেজের টেবিল থেকে নির্দিষ্ট বা সব তথ্য খুঁজে বের করে দেখার জন্য **`SELECT`** কমান্ড (Data Query Language) ব্যবহৃত হয়। **উদাহরণ:** `SELECT name, balance FROM accounts WHERE branch = 'Motijheel';` — এই কোড দিয়ে ব্যাংকের মতিঝিল শাখার গ্রাহকদের তথ্য দেখা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **INSERT:** টেবিলে নতুন সারি (Record) বা ডেটা যোগ করে।
> * **UPDATE:** টেবিলে আগে থেকে থাকা ডেটা পরিবর্তন বা সংশোধন করে।
> * **DELETE:** টেবিল থেকে নির্দিষ্ট সারি মুছে ফেলে।

<span style="color: #1D4ED8;">**Q19. Which SQL clause is used to filter rows (records) in a query?**</span>
* A. SELECT
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. WHERE**</span>
* C. ORDER BY
* D. GROUP BY

> **ব্যাখ্যা:** SQL কুয়েরিতে নির্দিষ্ট শর্তের ভিত্তিতে টেবিলের সারি (Rows/Records) ছেঁকে বা ফিল্টার করে আনার জন্য **`WHERE`** ক্লজ ব্যবহৃত হয়। **উদাহরণ:** `SELECT * FROM customers WHERE balance > 100000;` — এখানে `WHERE` শুধু যাদের ব্যালেন্স ১ লক্ষ টাকার বেশি সেই গ্রাহকদের সারি দেখাবে।

> **অন্যান্য অপশনের কাজ:**
> * **SELECT:** ফলাফলে কোন কোন **কলাম** দেখাবে তা নির্ধারণ করে।
> * **ORDER BY:** ফলাফলকে ছোট-থেকে-বড় (`ASC`) বা বড়-থেকে-ছোট (`DESC`) ক্রমে সাজায়।
> * **GROUP BY:** একই মানের সারিগুলোকে একসাথে গ্রুপ করে হিসাব (যেমন `SUM`, `COUNT`) করতে ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q20. Which normal form is used to remove partial dependency?**</span>
* A. First Normal Form (1NF)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Second Normal Form (2NF)**</span>
* C. Third Normal Form (3NF)
* D. Boyce-Codd Normal Form (BCNF)

> **ব্যাখ্যা:** ডেটাবেজ নরমালাইজেশনে **Second Normal Form (2NF)** মূলত **Partial Dependency** দূর করে। কোনো টেবিলে যদি একাধিক কলাম মিলে Primary Key (Composite Key) তৈরি হয় এবং কোনো non-key কলাম পুরো Key-টির ওপর নির্ভর না করে কেবল তার একটি অংশের ওপর নির্ভর করে, তবে তাকে Partial Dependency বলে; 2NF টেবিলকে ভেঙে এই সমস্যা দূর করে। **উদাহরণ:** `(Student_ID, Course_ID)` টেবিলে `Student_Name` শুধু `Student_ID`-এর ওপর নির্ভর করে—তাই 2NF-এ `Student_Name`-কে আলাদা Student টেবিলে নেওয়া হয়।

> **অন্যান্য অপশনের কাজ:**
> * **1NF:** প্রতিটি সেলে একক (Atomic) মান নিশ্চিত করে ও Repeating Group দূর করে।
> * **3NF:** **Transitive Dependency** দূর করে (একটি non-key কলাম যেন আরেকটি non-key কলামের ওপর নির্ভর না করে)।
> * **BCNF (Boyce-Codd Normal Form):** এটি 3NF-এর আরও কঠোর সংস্করণ (প্রতিটি Determinant-কে Candidate Key হতে হয়)।

<span style="color: #1D4ED8;">**Q21. Which symbol is used as a wildcard in SQL LIKE operator?**</span>
* A. #
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. %**</span>
* C. &
* D. @

> **ব্যাখ্যা:** SQL-এ `LIKE` অপারেটরের সাথে প্যাটার্ন ম্যাচিং করার জন্য **`%`** (Percent sign) ওয়াইল্ডকার্ড হিসেবে ব্যবহৃত হয়, যা শূন্য বা যেকোনো সংখ্যক অক্ষর (Characters) বোঝায়। **উদাহরণ:** `WHERE name LIKE 'Kar%'` লিখলে `Karim`, `Kartik`, `Kar` সবই খুঁজে পাওয়া যাবে। (আর ঠিক ১টি অক্ষর বোঝাতে `_` আন্ডারস্কোর ব্যবহৃত হয়।)

> **অন্যান্য অপশনের কাজ:**
> * **#, &, @:** এগুলো স্ট্যান্ডার্ড SQL (Structured Query Language)-এ `LIKE` অপারেটরের ওয়াইল্ডকার্ড নয়।

<span style="color: #1D4ED8;">**Q22. Which SQL command is used to give user permission to access a table?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. GRANT**</span>
* B. REVOKE
* C. COMMIT
* D. CREATE

> **ব্যাখ্যা:** SQL-এর **DCL (Data Control Language)**-এর অন্তর্ভুক্ত **`GRANT`** কমান্ড ব্যবহার করে কোনো ইউজার বা রোলকে ডেটাবেজের টেবিলে কাজের (যেমন `SELECT`, `INSERT`, `UPDATE`) অনুমতি দেওয়া হয়। **উদাহরণ:** ব্যাংকের নতুন একজন ক্যাশিয়ারকে কেবল `transactions` টেবিল দেখার ও যোগ করার অনুমতি দিতে `GRANT SELECT, INSERT ON transactions TO cashier_user;` চালানো হয়।

> **অন্যান্য অপশনের কাজ:**
> * **REVOKE:** ইউজারের কাছ থেকে পূর্বে দেওয়া অনুমতি ফিরিয়ে নেয়।
> * **COMMIT:** Transaction Control (TCL (Transaction Control Language)) কমান্ড, যা সম্পন্ন করা পরিবর্তনগুলো ডেটাবেজে স্থায়ীভাবে সেভ করে।
> * **CREATE:** DDL (Data Definition Language) কমান্ড, যা নতুন টেবিল, ভিউ বা ডেটাবেজ তৈরি করে।

<span style="color: #1D4ED8;">**Q23. Which one is used to uniquely identify a record in a database table?**</span>
* A. Foreign Key
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Primary Key**</span>
* C. Candidate Key
* D. Composite Key

> **ব্যাখ্যা:** ডেটাবেজ টেবিলের প্রতিটি সারি বা রেকর্ডকে এককভাবে (Uniquely) শনাক্ত করার জন্য **Primary Key** ব্যবহৃত হয়। একটি টেবিলে কেবল একটি Primary Key থাকে এবং এর মান কখনো ফাঁকা (`NULL`) বা ডুপ্লিকেট হতে পারে না। **উদাহরণ:** ব্যাংকের গ্রাহক টেবিলে `Account_Number` বা `NID` হলো Primary Key—দুজন মানুষের নাম এক হলেও অ্যাকাউন্ট নম্বর কখনো এক হয় না।

> **অন্যান্য অপশনের কাজ:**
> * **Foreign Key:** এক টেবিলের সাথে অন্য টেবিলের সম্পর্ক তৈরি করতে অন্য টেবিলের Primary Key-কে রেফার করে।
> * **Candidate Key:** টেবিলের যে যে কলাম (বা কলামের সেট) Primary Key হওয়ার যোগ্যতা রাখে, তার সবগুলোই Candidate Key।
> * **Composite Key:** যখন একক কোনো কলাম দিয়ে সারি আলাদা করা যায় না, তখন একাধিক কলাম মিলিয়ে যে Primary Key তৈরি করা হয়।

### Operating Systems & System Administration (2)

<span style="color: #1D4ED8;">**Q24. Which of the following is an example of an Operating System (OS)?**</span>
* A. Microsoft Word
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Windows**</span>
* C. Google Chrome
* D. MySQL

> **ব্যাখ্যা:** **Operating System (OS)** হলো এমন একটি সিস্টেম সফটওয়্যার যা কম্পিউটারের হার্ডওয়্যার (CPU, RAM, ডিস্ক) পরিচালনা করে এবং অন্য অ্যাপ্লিকেশনগুলো চলার পরিবেশ তৈরি করে—**Windows** হলো বিশ্বের অন্যতম জনপ্রিয় একটি OS (যেমন Linux, macOS)।

> **অন্যান্য অপশনের কাজ:**
> * **Microsoft Word:** ডকুমেন্ট লেখার অ্যাপ্লিকেশন সফটওয়্যার।
> * **Google Chrome:** ইন্টারনেট ব্রাউজ করার ওয়েব ব্রাউজার।
> * **MySQL:** একটি রিলেশনাল ডেটাবেজ ম্যানেজমেন্ট সিস্টেম (RDBMS (Relational Database Management System))।

<span style="color: #1D4ED8;">**Q25. HTTP stands for___**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Hyper Text Transfer Protocol**</span>
* B. HighText Transfer Program
* C. Hyper Transfer Text Process
* D. Hyper Tool Transfer Protocol

> **ব্যাখ্যা:** ইন্টারনেটে ওয়েব ব্রাউজার (Client) ও ওয়েব সার্ভারের মধ্যে ওয়েবপেজ, ছবি ও ডেটা আদান-প্রদানের মূল নিয়মাবলি হলো **HTTP — Hyper Text Transfer Protocol**। **উদাহরণ:** আপনি ব্রাউজারে কোনো ওয়েবসাইটের ঠিকানা লিখে এন্টার চাপলেই HTTP-র `GET` রিকোয়েস্ট সার্ভারে গিয়ে ওয়েবপেজটি নিয়ে আসে।

> **অন্যান্য অপশনের কাজ:**
> * **HighText Transfer Program / Hyper Transfer Text Process / Hyper Tool Transfer Protocol:** এগুলো বিভ্রান্তি তৈরি করার জন্য দেওয়া ভুল পূর্ণরূপ।

### Computer Architecture, Hardware, Digital Logic Design & EEE (3)

<span style="color: #1D4ED8;">**Q26. Convert: $1{5}_{10}=(?{)}_{2}$**</span>
* A. 1010
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 1111**</span>
* C. 1101
* D. 1001

> **ব্যাখ্যা:** দশমিক সংখ্যা $(15)_{10}$-কে বাইনারিতে রূপান্তর করতে ২ দিয়ে ক্রমাগত ভাগ করে ভাগশেষ সংগ্রহ করতে হয়:
> * $15 \div 2 = 7$, ভাগশেষ $= \mathbf{1}$
> * $7 \div 2 = 3$, ভাগশেষ $= \mathbf{1}$
> * $3 \div 2 = 1$, ভাগশেষ $= \mathbf{1}$
> * $1 \div 2 = 0$, ভাগশেষ $= \mathbf{1}$
> নিচ থেকে ওপরে ভাগশেষগুলো সাজালে পাওয়া যায়: **`1111`**।
> **যাচাই:** $(1 \times 2^3) + (1 \times 2^2) + (1 \times 2^1) + (1 \times 2^0) = 8 + 4 + 2 + 1 = 15$।

<span style="color: #1D4ED8;">**Q27. Calculate: $101{0}_{2}-1{0}_{2}=(?{)}_{2}$**</span>
* A. $111{0}_{2}$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. $100{0}_{2}$**</span>
* C. $011{0}_{2}$
* D. $101{0}_{2}$

> **ব্যাখ্যা:** বাইনারি বিয়োগ (ডান দিক থেকে বামে ধাপে ধাপে):
> * ডান থেকে ১ম কলাম: $0 - 0 = 0$
> * ২য় কলাম: $1 - 1 = 0$
> * ৩য় কলাম: $0 - 0 = 0$
> * ৪র্থ কলাম: $1 - 0 = 1$
> সুতরাং $1010_2 - 10_2 = \mathbf{1000_2}$। (**যাচাই:** দশমিকে $10_{10} - 2_{10} = 8_{10} = 1000_2$)

<span style="color: #1D4ED8;">**Q28. What is RAID 10?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. A combination of RAID 0 and RAID 1 (Striping + Mirroring)**</span>
* B. A combination of RAID 1 and RAID 5
* C. A single disk storage technology
* D. A backup software system

> **ব্যাখ্যা:** **RAID 10 (RAID 1+0)** হলো **RAID 1 (Mirroring)** এবং **RAID 0 (Striping)**-এর সমন্বয় (ন্যূনতম ৪টি ডিস্ক লাগে)। এতে প্রথমে জোড়ায় জোড়ায় ডিস্কের হুবহু কপি রাখা হয় (নিরাপত্তার জন্য), তারপর সেই জোড়াগুলোর ওপর সমান্তরালভাবে ডেটা ভাগ করে লেখা হয় (সর্বোচ্চ গতির জন্য)। **উদাহরণ:** ব্যাংকের কোর ডেটাবেজ সার্ভারে যেখানে গতি ও ডিস্ক ব্যর্থতায় নিরাপত্তা দুটোই জরুরি, সেখানে RAID 10 ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **RAID (Redundant Array of Independent Disks) 1 and RAID 5:** এমন কোনো RAID 10 নেই (RAID 5 + RAID 0-কে বলে RAID 50)।
> * **Single disk / Backup software:** RAID (Redundant Array of Independent Disks) সবসময় একাধিক ডিস্কের অ্যারে নিয়ে কাজ করে।

### Cyber Security, Cryptography & Software Security (8)

<span style="color: #1D4ED8;">**Q29. What is the purpose of a Firewall?**</span>
* A. To increase internet speed
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. To protect a network from unauthorized access**</span>
* C. To store data permanently
* D. To create computer programs

> **ব্যাখ্যা:** **Firewall**-এর মূল কাজ হলো অভ্যন্তরীণ নেটওয়ার্ক ও বাইরের ইন্টারনেটের মাঝে নিরাপত্তাপ্রাচীর হিসেবে দাঁড়িয়ে পূর্বনির্ধারিত নিয়ম (Rules) অনুযায়ী ট্রাফিক পরীক্ষা করা এবং **অননুমোদিত প্রবেশ (Unauthorized Access)** আটকে নেটওয়ার্ককে সুরক্ষিত রাখা। **উদাহরণ:** ব্যাংকের সার্ভারে কেবল নির্দিষ্ট পোর্ট (যেমন HTTPS `443`) খোলা রেখে বাকি সব সন্দেহজনক সংযোগ ব্লক করে দেওয়া।

> **অন্যান্য অপশনের কাজ:**
> * **Increase internet speed:** এটি ISP (Internet Service Provider) প্ল্যান বা ব্যান্ডউইথ বাড়ালে হয়, ফায়ারওয়ালের কাজ নয়।
> * **Store data permanently:** এটি হার্ডডিস্ক/SSD বা ডেটাবেজের কাজ।
> * **Create computer programs:** এটি IDE (Integrated Drive Electronics) ও প্রোগ্রামিং ভাষার কাজ।

<span style="color: #1D4ED8;">**Q30. What is the best method to protect passwords when storing them in a database?**</span>
* A. Store passwords as plain text
* B. Store passwords using encryption only
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Store passwords using salted hashing**</span>
* D. Store passwords in a text file

> **ব্যাখ্যা:** ডেটাবেজে পাসওয়ার্ড সংরক্ষণের সবচেয়ে নিরাপদ পদ্ধতি হলো **Salted Hashing**। এতে পাসওয়ার্ডের সাথে প্রতিটি ইউজারের জন্য আলাদা র‍্যান্ডম স্ট্রিং (**Salt**) মিশিয়ে একমুখী **Hash** (`bcrypt`, `Argon2`) তৈরি করে রাখা হয়—ফলে হ্যাকার ডেটাবেজ পেলেও আসল পাসওয়ার্ড বের করতে পারে না এবং **Rainbow Table** অ্যাটাকও অকার্যকর হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Plain text / Text file:** ডেটাবেজ চুরি হলে হ্যাকার সরাসরি সবার পাসওয়ার্ড পড়ে ফেলতে পারবে।
> * **Encryption only:** এনক্রিপশন দুইমুখী হওয়ায় Decryption Key হ্যাকারের হাতে গেলে সব পাসওয়ার্ড ডিক্রিপ্ট হয়ে যাবে।

<span style="color: #1D4ED8;">**Q31. What is a Bug?**</span>
* A. A type of computer hardware
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. An error or defect in a software program**</span>
* C. A computer virus only
* D. A programming language

> **ব্যাখ্যা:** সফটওয়্যার বা কম্পিউটার প্রোগ্রামের কোডে থাকা এমন কোনো **ত্রুটি বা ভুল (Error/Defect)** যার কারণে প্রোগ্রামটি অপ্রত্যাশিত আচরণ করে, ভুল ফলাফল দেয় বা ক্র্যাশ করে, তাকে **Bug** বলে। আর এই ভুল খুঁজে বের করে ঠিক করার প্রক্রিয়াকে **Debugging** বলে। **উদাহরণ:** ব্যাংকের অ্যাপে ১,০০০ টাকা পাঠালে অ্যাকাউন্ট থেকে ১,০০০ টাকা কাটার বদলে যোগ হয়ে যাওয়া একটি মারাত্মক সফটওয়্যার Bug।

> **অন্যান্য অপশনের কাজ:**
> * **Computer virus only:** ভাইরাস হলো ইচ্ছাকৃতভাবে তৈরি ক্ষতিকর প্রোগ্রাম (Malware), কিন্তু Bug হলো ডেভেলপারের অনিচ্ছাকৃত কোডিং ভুল।
> * **Computer hardware / Programming language:** এগুলো যথাক্রমে যন্ত্রাংশ এবং কোড লেখার মাধ্যম।

<span style="color: #1D4ED8;">**Q32. What is Two-Factor Authentication?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. A security process that requires two different methods of verification**</span>
* B. A method of creating two user accounts
* C. A technique used to store two copies of data
* D. A process of using two passwords only

> **ব্যাখ্যা:** **Two-Factor Authentication (2FA)** হলো লগইনের সময় পরিচয় নিশ্চিত করার জন্য **দুটি ভিন্ন ধরনের (ভিন্ন ক্যাটাগরির) যাচাই পদ্ধতি** ব্যবহার করা—যেমন আপনি যা জানেন (Password/PIN) + আপনার কাছে যা আছে (মোবাইলে আসা OTP বা হার্ডওয়্যার টোকেন) অথবা আপনার বায়োমেট্রিক্স (Fingerprint)। **উদাহরণ:** অনলাইন ব্যাংকিংয়ে পাসওয়ার্ড দিয়ে ঢোকার পর মোবাইলে ৬ ডিজিটের SMS OTP দিলে তবেই টাকা ট্রান্সফার সম্পন্ন হওয়া।

> **অন্যান্য অপশনের কাজ:**
> * **Using two passwords only:** দুটোই Password হলে তা একই ফ্যাক্টরের (Something you know) অন্তর্ভুক্ত, তাই প্রকৃত 2FA (Two-Factor Authentication) হয় না।
> * **Two user accounts / Two copies of data:** এগুলো আলাদা অ্যাকাউন্ট বা ডেটা ব্যাকআপের কথা বলছে, অথেনটিকেশন নয়।

<span style="color: #1D4ED8;">**Q33. In the CIA Triad, what does "A" stand for?**</span>
* A. Authentication
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Availability**</span>
* C. Authorization
* D. Access Control

> **ব্যাখ্যা:** তথ্য নিরাপত্তার মূল ৩টি স্তম্ভ বা **CIA Triad**-এ **`A`** দিয়ে **Availability** বোঝায়—যার অর্থ হলো অনুমোদিত ব্যবহারকারীরা যখনই চাইবেন তখনই যেন সিস্টেম, সার্ভার ও ডেটা সচল ও ব্যবহারযোগ্য পান। **উদাহরণ:** ২৪/৭ ATM বুথ, মোবাইল ব্যাংকিং এবং ব্যাংকের কোর সার্ভার কোনো ডাউনটাইম ছাড়া চালু থাকাটাই Availability।

> **অন্যান্য অপশনের কাজ:**
> * **Authentication:** ব্যবহারকারী আসল কি না তা পরিচয় যাচাই করা (যেমন পাসওয়ার্ড/বায়োমেট্রিক্স)।
> * **Authorization:** ব্যবহারকারীর কোন ডেটা দেখার বা পরিবর্তনের অনুমতি আছে তা নির্ধারণ করা।
> * **Access Control:** সিস্টেমে প্রবেশ নিয়ন্ত্রণের সামগ্রিক নীতি ও প্রক্রিয়া (CIA-এর `C`=Confidentiality, `I`=Integrity, `A`=Availability)।

<span style="color: #1D4ED8;">**Q34. What is a 404 Error?**</span>
* A. Server is not found
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Requested web page or resource is not found on the server**</span>
* C. Internet connection is disconnected
* D. A security attack on a website

> **ব্যাখ্যা:** ইন্টারনেট ব্রাউজ করার সময় **HTTP 404 Error (Not Found)** দেখানোর অর্থ হলো আপনার ব্রাউজার ওয়েব সার্ভারের সাথে ঠিকই যোগাযোগ করতে পেরেছে, কিন্তু আপনি যে নির্দিষ্ট **ওয়েবপেজ বা রিসোর্সটি (URL)** চেয়েছেন তা সার্ভারে খুঁজে পাওয়া যায়নি (যেমন ঠিকানা ভুল টাইপ করলে বা পেজটি মুছে ফেলা হলে)।

> **অন্যান্য অপশনের কাজ:**
> * **Server is not found:** এটি সাধারণত DNS (Domain Name System) ব্যর্থতা বা নেটওয়ার্ক সমস্যার কারণে হয় (সার্ভারের ঠিকানাই না মিললে), 404-এ সার্ভার পাওয়া যায় কিন্তু পেজ মেলে না।
> * **Internet disconnected / Security attack:** এগুলো 404 এররের সংজ্ঞা নয় (সার্ভার অভ্যন্তরীণ ত্রুটির জন্য `500`, আর অনুমতি না থাকলে `403` দেখায়)।

<span style="color: #1D4ED8;">**Q35. A computer operator in an organization has accidentally deleted an important document. How can the document be recovered?**</span>
* A. By formatting the hard disk
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. By restoring from the Recycle Bin or backup copy**</span>
* C. By installing a new operating system
* D. By deleting temporary files

> **ব্যাখ্যা:** কম্পিউটার থেকে কোনো জরুরি ফাইল সাধারণভাবে মুছে ফেললে (`Delete`) তা সাথে সাথে হার্ডডিস্ক থেকে পুরোপুরি মুছে না গিয়ে Windows-এর **Recycle Bin**-এ (বা Mac-এ Trash-এ) জমা থাকে, যেখান থেকে সহজেই **Restore** করে ফেরত আনা যায়। আর যদি `Shift + Delete` দিয়ে স্থায়ীভাবে মুছে ফেলা হয়, তবে সংরক্ষিত **Backup Copy** থেকে ফাইলটি পুনরুদ্ধার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Formatting hard disk / Installing new OS (Operating System):** এগুলো করলে ড্রাইভের বাকি সব ডেটাও মুছে যায় এবং হারানো ফাইল উদ্ধারের সম্ভাবনা প্রায় নষ্ট হয়ে যায়।
> * **Deleting temporary files:** এতে ডিস্ক পরিষ্কার হয়, মুছে ফেলা জরুরি ডকুমেন্ট ফেরত আসে না।

<span style="color: #1D4ED8;">**Q36. What are computer crimes that are organized around the Internet called?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Cyber Crimes**</span>
* B. Computer Hardware Crimes
* C. Software Errors
* D. Network Maintenance

> **ব্যাখ্যা:** কম্পিউটার, স্মার্টফোন ও ইন্টারনেট নেটওয়ার্ক ব্যবহার করে যেকোনো বেআইনি বা অপরাধমূলক কাজ (যেমন—Hacking, Phishing, Ransomware, অনলাইন ব্যাংকিং থেকে অর্থ চুরি বা পরিচয় জালিয়াতি) সংঘটিত হলে তাকে **Cyber Crimes** বলে।

> **অন্যান্য অপশনের কাজ:**
> * **Computer Hardware Crimes:** সরাসরি যন্ত্রাংশ চুরি বা ভাঙচুর (এটি প্রচলিত পরিভাষা নয়)।
> * **Software Errors:** প্রোগ্রামের অনিচ্ছাকৃত ভুল (Bug), অপরাধ নয়।
> * **Network Maintenance:** নেটওয়ার্ক সচল রাখার নিয়মিত কারিগরি কাজ।

### Software Engineering & System Design (SDLC) (1)

<span style="color: #1D4ED8;">**Q37. Which one is not a web browser?**</span>
* A. Google Chrome
* B. Mozilla Firefox
* C. Microsoft Edge
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Microsoft Excel**</span>

> **ব্যাখ্যা:** **Microsoft Excel** হলো হিসাব-নিকাশ, ডেটা বিশ্লেষণ এবং চার্ট তৈরির একটি **Spreadsheet Application**, এটি কোনো ওয়েব ব্রাউজার নয়। **উদাহরণ:** ব্যাংকের কর্মীরা Excel-এ গ্রাহকের ঋণের কিস্তি ও বেতনের শিট তৈরি করেন, আর ইন্টারনেট বা ওয়েবসাইট ভিজিট করার জন্য ব্রাউজার ব্যবহার করেন।

> **অন্যান্য অপশনের কাজ:**
> * **Google Chrome, Mozilla Firefox, Microsoft Edge:** এগুলো সবই ওয়েবসাইট ও ওয়েব অ্যাপ্লিকেশন দেখার জনপ্রিয় **Web Browser**।

### Cloud Computing, AI/ML & Emerging Tech (2)

<span style="color: #1D4ED8;">**Q38. What is AI Development?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. The process of creating systems that can perform tasks requiring human intelligence**</span>
* B. The process of repairing computer hardware
* C. The process of designing only computer networks
* D. The process of increasing internet speed

> **ব্যাখ্যা:** **AI (Artificial Intelligence) Development** বলতে এমন বুদ্ধিমান কম্পিউটার সিস্টেম ও সফটওয়্যার তৈরি করার প্রক্রিয়াকে বোঝায়, যা মানুষের বুদ্ধিমত্তা প্রয়োজন হয় এমন কাজ—যেমন শেখা (Learning), যুক্তি বিশ্লেষণ, ভাষা বোঝা ও সিদ্ধান্ত নেওয়া—স্বয়ংক্রিয়ভাবে করতে পারে। **উদাহরণ:** ব্যাংকের ক্রেডিট কার্ডে অস্বাভাবিক লেনদেন ধরে ফেলার স্বয়ংক্রিয় Fraud Detection সিস্টেম তৈরি করা।

> **অন্যান্য অপশনের কাজ:**
> * **Repairing hardware / Designing networks / Increasing internet speed:** এগুলো যথাক্রমে হার্ডওয়্যার রক্ষণাবেক্ষণ, নেটওয়ার্ক ইঞ্জিনিয়ারিং এবং ব্যান্ডউইথ বৃদ্ধির কাজ—AI (Artificial Intelligence) ডেভেলপমেন্ট নয়।

<span style="color: #1D4ED8;">**Q39. What is the Purpose of a Neural Network in AI?**</span>
* A. To store files permanently in a computer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. To enable machines to learn patterns and make decisions from data**</span>
* C. To increase the speed of computer hardware
* D. To create computer networks only

> **ব্যাখ্যা:** AI-তে **Artificial Neural Network (ANN)**-এর মূল উদ্দেশ্য হলো মানুষের মস্তিষ্কের নিউরনের মতো গাণিতিক স্তরের মাধ্যমে বিপুল পরিমাণ ডেটা থেকে জটিল **প্যাটার্ন শেখা** এবং সেই অভিজ্ঞতার ভিত্তিতে সঠিক **সিদ্ধান্ত বা পূর্বাভাস** দেওয়া। **উদাহরণ:** হাজার হাজার পুরনো লোনের তথ্য থেকে প্যাটার্ন শিখে নতুন গ্রাহককে লোন দেওয়া নিরাপদ হবে কি না তা অনুমান করা।

> **অন্যান্য অপশনের কাজ:**
> * **Store files permanently:** এটি হার্ডডিস্ক/SSD বা ডেটাবেজের কাজ।
> * **Increase hardware speed / Create networks:** এগুলো সিস্টেম হার্ডওয়্যার বা নেটওয়ার্ক অবকাঠামোর কাজ।

### General Knowledge — Bangladesh Affairs (1)

<span style="color: #1D4ED8;">**Q40. What is Dem.and Money?**</span>
* A. Money kept only for investment purposes
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Money that people want to hold for transactions and daily needs**</span>
* C. Money stored in a bank for a fixed period
* D. Money used only for international trade

> **ব্যাখ্যা:** অর্থনীতি ও ব্যাংকিংয়ে **Demand for Money** (প্রশ্নে "Dem.and Money" ছাপা হয়েছে) বলতে বোঝায় মানুষ ও ব্যবসা প্রতিষ্ঠানগুলো দৈনন্দিন **লেনদেন (Transactions)**, বাজার-সদাই বা জরুরি প্রয়োজন মেটানোর জন্য বন্ড বা স্থায়ী সম্পদে বিনিয়োগ না করে হাতে **নগদ বা তরল অর্থ (Cash/Liquidity)** ধরে রাখতে চায়।

> **অন্যান্য অপশনের কাজ:**
> * **Stored in a bank for a fixed period:** এটি মেয়াদি আমানত বা **Fixed Deposit (FDR)** বোঝায়।
> * **Only for investment / international trade:** Demand for money মূলত দৈনন্দিন লেনদেন ও তারল্যের চাহিদার সাথে যুক্ত।

### English (5)

<span style="color: #1D4ED8;">**Q41. What is the meaning of 'French leave'?**</span>
* A. Leave on holidays
* B. Spending time in French
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Leave without permission**</span>
* D. Emergency leave

<span style="color: #1D4ED8;">**Q42. Identify the correct passive form of the sentence "Open the door".**</span>
* A. Let the door is opened
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Let the door be opened**</span>
* C. Let the door be open
* D. The door should be opened

<span style="color: #1D4ED8;">**Q43. What is the abstract noun form of 'Hero'?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Heroism**</span>
* B. Heroine
* C. Heroic
* D. Hero-like

> **ব্যাখ্যা:** An abstract noun names a quality, state, or concept that cannot be physically seen or touched. Adding the suffix **-ism** to the concrete noun *hero* creates **heroism**, which represents the quality or state of being brave and heroic. * **Heroism:** Abstract noun (the quality of great bravery). * **Heroine:** Common noun (the feminine form of *hero*). * **Heroic:** Adjective (describes a brave person or action). * **Hero-like:** Adjective (means resembling a hero).

<span style="color: #1D4ED8;">**Q44. What is the antonym of 'Honorary'?**</span>
* A. Official
* B. Literary
* C. Honorable
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Salaried**</span>

> **ব্যাখ্যা:** Honorary** শব্দের অর্থ হলো 'অবৈতনিক' বা 'সম্মানসূচক'—অর্থাৎ যে পদের জন্য কোনো বেতন বা পারিশ্রমিক (salary) দেওয়া হয় না। এর ঠিক বিপরীত বা Antonym হলো **Salaried** (বেতনভুক্ত)। * **Official:** দাপ্তরিক। * **Literary:** সাহিত্যবিষয়ক। * **Honorable:** সম্মানীয় (এটি Honorary-এর কাছাকাছি অর্থ বহন করে, বিপরীত নয়)।

<span style="color: #1D4ED8;">**Q45. Choose the correct one.**</span>
* A. Let he, you and I go their
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Let you, me and him go there**</span>
* C. Let you, him and me go their
* D. Let I, you and he go there

> **ব্যাখ্যা:** এই বাক্যটি সঠিক হওয়ার পেছনে ৩টি গ্রামার রুল কাজ করেছে: 1. **Object Form:** Let একটি verb, আর verb-এর পর সবসময় pronoun-এর **Objective form** বসে (যেমন: *me, him, her, them*)। তাই *I* বা *he* (Subjective form) বসবে না। 2. **Pronoun Order (231 Rule):** সাধারণ বা পজিটিভ কাজের ক্ষেত্রে একাধিক pronoun একসাথে বসলে **2nd person (you) $\rightarrow$ 3rd person (him) $\rightarrow$ 1st person (me)** সিরিয়াল মেনে চলে। *(নোট: বইয়ের অপশন (b)-তে টাইপিং মিস্টেকের কারণে you, me and him ছাপা হয়েছে, তবে গ্রামাটিক্যালি শুদ্ধ ক্রম হলো you, him and me)*। 3. **Adverb 'There':** অপশন (c)-তে you, him and me সিরিয়াল ঠিক থাকলেও শেষে ভুল বানান **their** (তাদের) দেওয়া আছে। সঠিক শব্দটি হবে স্থানবাচক **there** (সেখানে), যা অপশন (b)-তে আছে।

### Bangla (1)

<span style="color: #1D4ED8;">**Q46. He was accused ___ sealing.** *(Note: টাইপিং মিস্টেক, শব্দটি হবে **stealing**)**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. of**</span>
* B. by
* C. for
* D. with

> **ব্যাখ্যা:** Appropriate Preposition-এর নিয়ম অনুযায়ী, কাউকে কোনো অপরাধ বা দোষে অভিযুক্ত করা বোঝাতে **accuse** শব্দের পর সবসময় **of** বসে (accused of \= অভিযুক্ত)। তাই সঠিক বাক্যটি হবে: *"He was accused **of** stealing."* (তাকে চুরির দায়ে অভিযুক্ত করা হয়েছিল)।

---

## 8. Officer IT - 2026 — 59 Questions

### Programming Languages & OOP (1)

<span style="color: #1D4ED8;">**Q1. OOP stands for**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Object Oriented Programming**</span>
* B. Open office Protocol
* C. Object Operating Program
* D. Output Oriented Process

> **ব্যাখ্যা:** **OOP**-এর পূর্ণরূপ হলো **Object Oriented Programming**। এটি একটি প্রোগ্রামিং পদ্ধতি (paradigm), যেখানে বাস্তব জগতের বস্তুর মতো করে প্রোগ্রামকে **Class** (নকশা) এবং **Object** (বাস্তব রূপ)-এ ভাগ করে লেখা হয়। এর চারটি মূল স্তম্ভ হলো Encapsulation, Abstraction, Inheritance এবং Polymorphism।
> **উদাহরণ:** ব্যাংকিং সফটওয়্যারে প্রতিটি গ্রাহকের হিসাবকে একটি `BankAccount` অবজেক্ট হিসেবে ভাবা যায়, যার ভেতর ডেটা (`accountNumber`, `balance`) এবং কাজ (`deposit()`, `withdraw()`) একসাথে থাকে। *(অন্যান্য অপশনগুলো প্রচলিত কোনো IT পরিভাষা নয়, শুধু বিভ্রান্ত করার জন্য দেওয়া হয়েছে।)*

### Data Structures, Algorithms & Theory of Computation (5)

<span style="color: #1D4ED8;">**Q2. Which one of these is NOT shared by the same process's threads?**</span>
* A. Address Space
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Stack**</span>
* C. Message Queue
* D. File Descriptor Table

> **ব্যাখ্যা:** একই প্রসেসের ভেতরে থাকা একাধিক **Thread** একে অপরের সাথে প্রসেসের Address Space, Heap, Code, Global variables, Message Queue এবং File Descriptor Table শেয়ার করে। কিন্তু প্রতিটি থ্রেডের নিজস্ব ফাংশন কল ও লোকাল ভেরিয়েবল ট্র্যাক রাখার জন্য নিজস্ব আলাদা **Stack** (এবং Registers/Program Counter) থাকে—এটি কখনো শেয়ার হয় না।
> **উদাহরণ:** একটি ওয়েব সার্ভার প্রসেসের ১০টি থ্রেড একই ডাটাবেস কানেকশন পুল (Heap/FD) শেয়ার করলেও, প্রতিটি থ্রেড আলাদা গ্রাহকের রিকোয়েস্ট প্রসেস করার লোকাল ভেরিয়েবল নিজের ব্যক্তিগত **Stack**-এ রাখে।
> **অন্যান্য অপশনের কাজ:**
> * **Address Space, Message Queue ও File Descriptor Table:** এগুলো প্রসেসের শেয়ার্ড রিসোর্স, যা ওই প্রসেসের সব থ্রেড মিলে ব্যবহার করতে পারে।

<span style="color: #1D4ED8;">**Q3. The data structure required to check whether an expression contains a balanced parenthesis is?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Stack**</span>
* B. Queue
* C. Tree
* D. Array

> **ব্যাখ্যা:** কোনো গাণিতিক বা প্রোগ্রামিং এক্সপ্রেশনে বন্ধনী (`()`, `{}`, `[]`) সঠিকভাবে জোড়া মিলানো বা **balanced** আছে কি না তা যাচাই করতে **Stack** (LIFO: Last-In, First-Out) ডেটা স্ট্রাকচার প্রয়োজন হয়।
> **ধাপে ধাপে কার্যপদ্ধতি:**
> ১. এক্সপ্রেশন বাম থেকে ডানে পড়ার সময় কোনো opening bracket (`(`, `{`, `[`) পেলে তা Stack-এ **push** করা হয়।
> ২. কোনো closing bracket (`)`, `}`, `]`) পেলে Stack-এর ওপর থেকে **pop** করে দেখা হয় সেটি ঠিক একই ধরনের opening bracket কি না।
> ৩. পুরো এক্সপ্রেশন শেষে Stack খালি থাকলে বন্ধনীগুলো **balanced**, নইলে unbalanced।
> **উদাহরণ:** `{[()]}` যাচাইয়ে `{`, `[`, `(` পরপর push হবে এবং `)`, `]`, `}` ঠিক উল্টো ক্রমে pop হয়ে মিলে যাবে।
> **অন্যান্য অপশনের কাজ:**
> * **Queue:** FIFO (First-In, First-Out) ক্রমে কাজ করে, তাই সর্বশেষ খোলা বন্ধনীর সাথে মিলানো যায় না।
> * **Tree / Array:** হায়ারার্কিক্যাল বা ইনডেক্সভিত্তিক ডেটা সংরক্ষণের জন্য ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q4. What data structure is often results in a time-space tradeoff by using extra memory to speed up operations?**</span>
* A. Arrays
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Hash tables**</span>
* C. Stacks
* D. Queues

> **ব্যাখ্যা:** **Hash Table** হলো **Time-Space Tradeoff**-এর অন্যতম সেরা উদাহরণ। এতে অতিরিক্ত মেমোরি (বড় আকারের array/bucket) ব্যবহার করে হ্যাশ ফাংশনের মাধ্যমে প্রতিটি কী-কে সরাসরি একটি ইনডেক্সে ম্যাপ করা হয়, ফলে সার্চ, ইনসার্ট ও ডিলিট অপারেশন গড়ে মাত্র **$O(1)$** (ধ্রুবক) সময়ে অতি দ্রুত সম্পন্ন করা যায়।
> **উদাহরণ:** ব্যাংকের লেনদেন যাচাইয়ে ১ কোটি গ্রাহকের Account ID অ্যারেতে খুঁজে বের করতে অনেক সময় লাগত, কিন্তু Hash Table-এ কিছু বাড়তি মেমোরি খরচ করে মুহূর্তেই নির্দিষ্ট গ্রাহকের তথ্য পাওয়া যায়।
> **অন্যান্য অপশনের কাজ:**
> * **Arrays:** পাশাপাশি মেমোরিতে থাকে; ইনডেক্স জানা থাকলে $O(1)$ হয় কিন্তু মান খুঁজতে $O(n)$ সময় লাগে।
> * **Stacks ও Queues:** যথাক্রমে LIFO (Last-In, First-Out) এবং FIFO (First-In, First-Out) ক্রমে ডেটা প্রসেস করে, দ্রুত কী-ভিত্তিক সার্চের জন্য তৈরি নয়।

<span style="color: #1D4ED8;">**Q5. Which dynamic programming approach starts solving from the smallest sub problems?**</span>
* A. Greedy approach
* B. Recursive approach
* C. Top-down approach
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Bottom-up approach**</span>

> **ব্যাখ্যা:** ডাইনামিক প্রোগ্রামিংয়ের **Bottom-up approach** (যাকে **Tabulation**-ও বলা হয়)-এ বড় সমস্যাটি সরাসরি সমাধান না করে **সবচেয়ে ছোট ভিত্তি উপ-সমস্যা (base subproblems)** থেকে সমাধান শুরু করা হয় এবং সেগুলোর ফলাফল টেবিলে সংরক্ষণ করে ধাপে ধাপে মূল বড় সমস্যার সমাধানে পৌঁছানো হয়।
> **উদাহরণ:** Fibonacci সিরিজ বের করতে `dp[0] = 0`, `dp[1] = 1` থেকে লুপ চালিয়ে `dp[2]`, `dp[3]`... এভাবে `dp[n]` বের করা হলো Bottom-up পদ্ধতি।
> **অন্যান্য অপশনের কাজ:**
> * **Top-down approach (Memoization):** বড় সমস্যা `f(n)` থেকে রিকার্সিভভাবে ছোট অংশে নেমে আসে ও ফলাফল ক্যাশ করে রাখে।
> * **Greedy approach:** প্রতিটি ধাপে তাৎক্ষণিকভাবে সবচেয়ে লাভজনক পছন্দটি বেছে নেয় (সব সময় অপ্টিমাল ফল দেয় না)।
> * **Recursive approach:** ফাংশন নিজেকে বারবার কল করে সমস্যা সমাধান করে (পুনরাবৃত্ত ফলাফল সংরক্ষণ না করলে ধীর হতে পারে)।

<span style="color: #1D4ED8;">**Q6. Which data structure is generally used for implementing recursion?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Stack**</span>
* B. Queue
* C. List
* D. Array

> **ব্যাখ্যা:** প্রোগ্রামিংয়ে **Recursion** (একটি ফাংশন নিজেকেই বারবার কল করা) বাস্তবায়নের জন্য সাধারণত **Stack** (বিশেষত **Call Stack**) ব্যবহৃত হয়। প্রতিটি রিকার্সিভ কলের সময় ফাংশনের লোকাল ভেরিয়েবল, প্যারামিটার ও রিটার্ন অ্যাড্রেস LIFO ক্রমে Stack-এ জমা হয় এবং বেস কেস পৌঁছালে উল্টো ক্রমে সমাধান হয়ে বেরিয়ে আসে।
> **উদাহরণ:** `factorial(3)` কল করলে Stack-এ `factorial(3)` -> `factorial(2)` -> `factorial(1)` জমা হয়, তারপর `1`, `2`, `6` হিসেবে একে একে ফিরে আসে।
> **অন্যান্য অপশনের কাজ:**
> * **Queue:** FIFO (First-In, First-Out) ক্রমে কাজ করে (যেমন BFS (Breadth-First Search) অ্যালগরিদম বা প্রিন্টার কিউ), রিকার্সনের জন্য উপযুক্ত নয়।
> * **List ও Array:** সাধারণ ডেটা তালিকা সংরক্ষণের স্ট্রাকচার।

### Web Technologies & APIs (5)

<span style="color: #1D4ED8;">**Q7. In the Model-View-Controller (MVC) architecture used in web applications, which component is responsible for handling HTTP requests such as GET and POST?**</span>
* A. Model
* B. View
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Controller**</span>
* D. Both Model and View

> **ব্যাখ্যা:** ওয়েব অ্যাপ্লিকেশনের **MVC (Model-View-Controller)** আর্কিটেকচারে ব্যবহারকারীর কাছ থেকে আসা HTTP রিকোয়েস্ট (যেমন **GET, POST, PUT, DELETE**) গ্রহণ করে, প্রসেস করে ও উপযুক্ত উত্তর ফেরত পাঠানোর মূল দায়িত্ব হলো **Controller**-এর।
> **উদাহরণ:** একজন গ্রাহক ওয়েব ফর্মে টাকা পাঠানোর বাটনে চাপ দিলে HTTP `POST` রিকোয়েস্টটি প্রথমে **Controller**-এ যায়; Controller তখন **Model**-কে দিয়ে ব্যালেন্স আপডেট করে ও ফলাফল দেখাতে **View** লোড করে।
> **অন্যান্য অপশনের কাজ:**
> * **Model:** ডাটাবেস সংযোগ, ডেটা সংরক্ষণ ও মূল বিজনেস লজিক পরিচালনা করে।
> * **View:** ব্যবহারকারীর সামনে প্রদর্শিত UI (HTML/CSS/Template) তৈরি করে।

<span style="color: #1D4ED8;">**Q8. Which language is used to manage databases?**</span>
* A. HTML
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SQL**</span>
* C. XML
* D. JAVA

> **ব্যাখ্যা:** রিলেশনাল ডাটাবেস তৈরি, তথ্য অনুসন্ধান, হালনাগাদ ও পরিচালনা (manage) করার জন্য স্ট্যান্ডার্ড ভাষা হলো **SQL (Structured Query Language)**। Oracle, MySQL, PostgreSQL, MS SQL Server-সহ প্রায় সব রিলেশনাল ডাটাবেস SQL দিয়েই নিয়ন্ত্রিত হয়।
> **উদাহরণ:** ব্যাংকিং ডাটাবেস থেকে গ্রাহকের ব্যালেন্স দেখতে `SELECT balance FROM accounts WHERE acc_no = 101;` কমান্ড ব্যবহার করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **HTML (HyperText Markup Language):** ওয়েবপেজের কাঠামো তৈরির মার্কআপ ভাষা।
> * **XML (eXtensible Markup Language):** ডেটা সংরক্ষণ ও আদান-প্রদানের জন্য ব্যবহৃত ট্যাগভিত্তিক মার্কআপ ভাষা।
> * **JAVA:** সাধারণ উদ্দেশ্যে ব্যবহৃত অবজেক্ট-ওরিয়েন্টেড প্রোগ্রামিং ভাষা (ডাটাবেস অ্যাপ্লিকেশন লিখতে ব্যবহৃত হলেও ডাটাবেস ম্যানেজ করার নিজস্ব কুয়েরি ভাষা নয়)।

<span style="color: #1D4ED8;">**Q9. Which of the following tags is used to define an image in HTML?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. <img>**</span>
* B. <image>
* C. <picture>
* D. <src>

> **ব্যাখ্যা:** HTML ওয়েব পেজে কোনো ছবি যুক্ত করার জন্য **`<img>`** ট্যাগ ব্যবহার করা হয়। এটি একটি self-closing (void) ট্যাগ, যেখানে ছবির ঠিকানা দিতে `src` এবং বিকল্প টেক্সট দিতে `alt` অ্যাট্রিবিউট ব্যবহৃত হয়।
> **উদাহরণ:** `<img src="bank-logo.png" alt="Bank Logo">` লিখে ওয়েবপেজে ব্যাংকের লোগো দেখানো হয়।
> **অন্যান্য অপশনের কাজ:**
> * **`<picture>`:** স্ক্রিনের আকার অনুযায়ী একাধিক ছবির উৎস (`<source>`) দেওয়ার কন্টেইনার ট্যাগ, তবে ছবি প্রদর্শনের জন্য এর ভেতরেও শেষ পর্যন্ত `<img>` ট্যাগই লিখতে হয়।
> * **`<image>` ও `<src>`:** HTML (HyperText Markup Language)-এ ছবি যুক্ত করার বৈধ স্ট্যান্ডার্ড ট্যাগ নয় (`src` হলো `<img>`-এর একটি attribute)।

<span style="color: #1D4ED8;">**Q10. What does CSS stand for?**</span>
* A. Computer Style Sheets
* B. Creative Style Sheets
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Cascading Style Sheets**</span>
* D. Colorful Style Sheets

> **ব্যাখ্যা:** **CSS**-এর পূর্ণরূপ হলো **Cascading Style Sheets**। HTML দিয়ে ওয়েবপেজের কাঠামো তৈরি করা হয়, আর CSS দিয়ে সেই পেজের রং, ফন্ট, লেআউট, মার্জিন এবং মোবাইল/ডেস্কটপ রেসপনসিভ ডিজাইন নির্ধারণ করা হয়। একাধিক স্টাইল নিয়মের মধ্যে অগ্রাধিকারের ধাপ বা প্রবাহ (cascade) মেনে স্টাইল প্রয়োগ হয় বলেই এর নাম Cascading Style Sheets।
> **উদাহরণ:** HTML দিয়ে "Login" বাটন তৈরি করার পর CSS দিয়ে সেটিকে নীল রং, গোল কোনা ও সুন্দর ফন্ট দেওয়া হয়। *(অন্য অপশনগুলো সঠিক পূর্ণরূপ নয়।)*

<span style="color: #1D4ED8;">**Q11. Which is not a programming language?**</span>
* A. Python
* B. Java
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. HTML**</span>
* D. C++

> **ব্যাখ্যা:** **HTML (HyperText Markup Language)** কোনো **Programming Language নয়**, এটি একটি **Markup Language**। প্রোগ্রামিং ভাষার মতো এতে ভেরিয়েবল, লজিক্যাল কন্ডিশন (`if-else`), লুপ বা গাণিতিক গণনা করার ক্ষমতা নেই—বরং এটি শুধু ট্যাগ (`<h1>`, `<p>`, `<table>`) ব্যবহার করে ওয়েবপেজের কাঠামো ও কনটেন্ট সাজিয়ে দেখায়।
> **উদাহরণ:** HTML হলো বাড়ির ইট-কাঠামো, CSS হলো রং ও সাজসজ্জা, আর প্রোগ্রামিং ভাষা (যেমন JavaScript, Python) হলো বাড়ির বিদ্যুৎ ও স্বয়ংক্রিয় যন্ত্রপাতির কার্যকারিতা।
> **অন্যান্য অপশনের কাজ:**
> * **Python, Java ও C++:** এগুলো সবই পূর্ণাঙ্গ সাধারণ-উদ্দেশ্যের **Programming Language**, যা দিয়ে লজিক, অ্যালগরিদম ও সম্পূর্ণ সফটওয়্যার তৈরি করা হয়।

### Computer Networks & Data Communication (15)

<span style="color: #1D4ED8;">**Q12. HTTPS is more secure than HTTP because it uses:**</span>
* A. IP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Encryption**</span>
* C. Cookies
* D. Proxy

> **ব্যাখ্যা:** **HTTPS (Hypertext Transfer Protocol Secure)** সাধারণ HTTP-এর চেয়ে বেশি নিরাপদ কারণ এটি **SSL/TLS Encryption** ব্যবহার করে। এর ফলে ব্যবহারকারীর ব্রাউজার ও ওয়েব সার্ভারের মধ্যে আদান-প্রদান হওয়া সব তথ্য এনক্রিপ্টেড (সাংকেতিক কোডে রূপান্তরিত) থাকে, তাই মাঝপথে হ্যাকার ডেটা আটকালেও পড়তে পারে না।
> **উদাহরণ:** অনলাইন ব্যাংকিংয়ে পাসওয়ার্ড বা কার্ডের CVV পাঠানোর সময় HTTPS থাকায় কেউ মাঝপথে আড়ি পাতলেও আসল নম্বর দেখতে পায় না।
> **অন্যান্য অপশনের কাজ:**
> * **IP (Internet Protocol):** নেটওয়ার্কে প্রতিটি ডিভাইসকে শনাক্ত করার ঠিকানা, এটি ডেটা এনক্রিপ্ট করে না।
> * **Cookies:** ব্রাউজারে ব্যবহারকারীর সেশন বা পছন্দ সংরক্ষণের ছোট টেক্সট ফাইল।
> * **Proxy:** ক্লায়েন্ট ও সার্ভারের মাঝে মধ্যস্থতাকারী সার্ভার হিসেবে কাজ করে (ক্যাশিং, ফিল্টারিং বা অ্যানোনিমিটির জন্য)।

<span style="color: #1D4ED8;">**Q13. Which protocol is used for file transfer?**</span>
* A. SMTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. FTP**</span>
* C. SNMP
* D. TELNET

> **ব্যাখ্যা:** কম্পিউটার নেটওয়ার্কে এক হোস্ট থেকে অন্য হোস্টে ফাইল আপলোড বা ডাউনলোড করার জন্য **FTP (File Transfer Protocol)** ব্যবহৃত হয় (ডিফল্ট পোর্ট 20 ও 21)। তবে ব্যাংকিং বা সংবেদনশীল পরিবেশে এনক্রিপ্টেড ফাইল আদান-প্রদানের জন্য SFTP বা FTPS ব্যবহার করা হয়।
> **উদাহরণ:** ব্যাংকের শাখা সার্ভার থেকে প্রধান কার্যালয়ের সার্ভারে দিনের শেষে লেনদেনের লগ বা রিপোর্ট ফাইল পাঠানো।
> **অন্যান্য অপশনের কাজ:**
> * **SMTP (Simple Mail Transfer Protocol):** এক মেইল সার্ভার থেকে অন্য সার্ভারে বা ক্লায়েন্ট থেকে সার্ভারে ইমেইল পাঠানোর প্রোটোকল।
> * **SNMP (Simple Network Management Protocol):** নেটওয়ার্কের রাউটার, সুইচ ও সার্ভারের অবস্থা দূর থেকে মনিটর ও ম্যানেজ করার প্রোটোকল।
> * **TELNET:** রিমোট সার্ভারে কমান্ড-লাইন সংযোগ নেওয়ার পুরনো ও অনিরাপদ (unencrypted) প্রোটোকল।

<span style="color: #1D4ED8;">**Q14. IPv4 address size is:**</span>
* A. 16-bit
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 32-bit**</span>
* C. 64-bit
* D. 128-bit

> **ব্যাখ্যা:** একটি **IPv4 (Internet Protocol version 4)** অ্যাড্রেসের আকার **32-bit** (অর্থাৎ 4 বাইট)। একে ডট দিয়ে আলাদা করা 4টি 8-bit অংশে (octet) লেখা হয়, যেখানে প্রতিটি অংশ `0` থেকে `255` পর্যন্ত হতে পারে। এর মাধ্যমে মোট $2^{32}$ (প্রায় ৪৩০ কোটি) ইউনিক ঠিকানা তৈরি করা যায়।
> **উদাহরণ:** `192.168.10.1` হলো একটি 32-bit IPv4 ঠিকানা। *(তুলনামূলকভাবে আধুনিক **IPv6** অ্যাড্রেস হলো **128-bit**।)*

<span style="color: #1D4ED8;">**Q15. Which layer is responsible for routing in OSI model?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Network**</span>
* B. Transport
* C. Data Link
* D. Session

> **ব্যাখ্যা:** OSI মডেলের ৭টি স্তরের মধ্যে **Network Layer (Layer 3)** বিভিন্ন নেটওয়ার্কের মধ্যে ডেটা প্যাকেটের সেরা পথ নির্ধারণ বা **Routing** করার জন্য দায়ী। এই স্তরেই **Logical Addressing (IP Address)** ব্যবহার হয় এবং **Router** কাজ করে।
> **উদাহরণ:** ঢাকার একটি ব্যাংকের শাখা নেটওয়ার্ক থেকে চট্টগ্রামের আরেকটি শাখায় কোন পথ ধরে প্যাকেট দ্রুত পৌঁছাবে, তা Network Layer-এর রাউটার ঠিক করে।
> **অন্যান্য অপশনের কাজ:**
> * **Transport (Layer 4):** End-to-end সংযোগ (TCP/UDP (Transmission Control Protocol / User Datagram Protocol)), ডেটা সেগমেন্টেশন ও ত্রুটি নিয়ন্ত্রণ করে।
> * **Data Link (Layer 2):** একই LAN (Local Area Network)-এর ভেতর MAC (Media Access Control) address-এর মাধ্যমে ফ্রেম পাঠানো ও ত্রুটি শনাক্ত করে।
> * **Session (Layer 5):** দুটি অ্যাপ্লিকেশনের মধ্যে লজিক্যাল সেশন তৈরি, পরিচালনা ও সমাপ্ত করে।

<span style="color: #1D4ED8;">**Q16. Which protocol is primarily used for securely browsing the web?**</span>
* A. HTTP
* B. FTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. HTTPS**</span>
* D. SMTP

> **ব্যাখ্যা:** ওয়েব ব্রাউজার ও ওয়েব সার্ভারের মধ্যে নিরাপদ ও এনক্রিপ্টেড ওয়েব ব্রাউজিংয়ের জন্য **HTTPS (Hypertext Transfer Protocol Secure)** প্রোটোকল ব্যবহৃত হয় (ডিফল্ট পোর্ট 443)। এটি SSL/TLS ব্যবহার করে ডেটার গোপনীয়তা ও অখণ্ডতা রক্ষা করে।
> **উদাহরণ:** ব্রাউজারের অ্যাড্রেস বারে তালা (padlock) চিহ্নসহ `https://...` দেখা মানে আপনার ও ব্যাংকের ওয়েবসাইটের তথ্য সুরক্ষিত অবস্থায় আদান-প্রদান হচ্ছে।
> **অন্যান্য অপশনের কাজ:**
> * **HTTP (HyperText Transfer Protocol):** ওয়েব ব্রাউজিংয়ের সাধারণ প্রোটোকল, তবে ডেটা এনক্রিপ্ট করে না (পোর্ট 80)।
> * **FTP (File Transfer Protocol):** নেটওয়ার্কে ফাইল স্থানান্তরের প্রোটোকল।
> * **SMTP (Simple Mail Transfer Protocol):** ইমেইল পাঠানোর প্রোটোকল।

<span style="color: #1D4ED8;">**Q17. A user reports the internet is down. You can Ping 8.8.8.8 but cannot browse "[www.google.com](https://www.google.com/search?q=https%3A%2F%2Fwww.google.com)". What is the most likely issue?**</span>
* A. The ISP gateway is down
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. The DNS server is unreachable or misconfigured**</span>
* C. The network cable is unplugged
* D. The DHCP server is full

> **ব্যাখ্যা:** `8.8.8.8` (Google-এর পাবলিক IP) পিং করতে পারার অর্থ হলো আপনার নেটওয়ার্ক কেবল, লোকাল IP/DHCP এবং ISP গেটওয়ে সব ঠিকমতো কাজ করছে ও ইন্টারনেট সংযোগ সচল আছে। কিন্তু ডোমেইন নাম (`www.google.com`) দিয়ে ব্রাউজ করতে না পারার প্রধান কারণ হলো **DNS (Domain Name System) সার্ভার কাজ করছে না বা ভুলভাবে কনফিগার করা হয়েছে**—যার কারণে ডোমেইন নামটি IP ঠিকানায় রূপান্তরিত হচ্ছে না।
> **উদাহরণ:** ফোনে কল যাচ্ছে কিন্তু কারও নাম সার্চ করে নম্বর পাওয়া যাচ্ছে না—মানে ফোন লাইন ঠিক আছে, শুধু ফোনবুক (DNS) কাজ করছে না।
> **অন্যান্য অপশনের কাজ:**
> * **ISP (Internet Service Provider) gateway down:** গেটওয়ে বন্ধ থাকলে `8.8.8.8`-এও Ping যেত না।
> * **Network cable unplugged:** কেবল খোলা থাকলে কোনো নেটওয়ার্ক সংযোগই থাকত না।
> * **DHCP (Dynamic Host Configuration Protocol) server full:** ডিভাইস IP (Internet Protocol) না পেলে `8.8.8.8`-এ পিং করা সম্ভব হতো না।

<span style="color: #1D4ED8;">**Q18. What is the correct binary representation of the IP address 192.168.1.1?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 11000000.10101000.00000001.00000001**</span>
* B. 10100000.10101000.00000001.00000001
* C. 11000000.10001000.00000001.00000001
* D. 11000000.10101000.00000011.00000001

> **ব্যাখ্যা:** প্রতিটি IPv4 অকটেটকে ৮-বিটের বাইনারিতে রূপান্তর করতে `128, 64, 32, 16, 8, 4, 2, 1` স্থানীয় মানগুলো যোগ করে হিসাব করা হয়:
> * **192:** `128 + 64 = 192` -> `11000000`
> * **168:** `128 + 32 + 8 = 168` -> `10101000`
> * **1:** `1` (৮ বিটে পূরণ করে) -> `00000001`
> * **1:** `1` (৮ বিটে পূরণ করে) -> `00000001`
> সবগুলো অকটেট একত্রে ডট দিয়ে লিখলে হয় **`11000000.10101000.00000001.00000001`**।

<span style="color: #1D4ED8;">**Q19. What is the definition of "Throughput" in networking?**</span>
* A. The theoretical maximum speed of the medium
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. The actual amount of data successfully transferred over a period**</span>
* C. The time it takes for a packet to travel to the destination
* D. The number of errors on the line

> **ব্যাখ্যা:** নেটওয়ার্কে **Throughput** হলো একটি নির্দিষ্ট সময়ের মধ্যে (যেমন প্রতি সেকেন্ডে) এক প্রান্ত থেকে অন্য প্রান্তে **প্রকৃতপক্ষে যতটুকু ডেটা সফলভাবে স্থানান্তরিত হয়**। এটি সাধারণত bps, Kbps বা Mbps-এ মাপা হয় এবং নেটওয়ার্ক জ্যাম বা প্যাকেট লসের কারণে তাত্ত্বিক সর্বোচ্চ গতির চেয়ে কম হয়।
> **উদাহরণ:** আপনার ইন্টারনেট প্যাকেজ ১০০ Mbps (Bandwidth = সর্বোচ্চ ক্ষমতা), কিন্তু বাস্তবে ডাউনলোডের সময় পাচ্ছেন ৮০ Mbps—এই ৮০ Mbps হলো প্রকৃত **Throughput**।
> **অন্যান্য অপশনের কাজ:**
> * **Option A (Bandwidth):** মিডিয়ামের তাত্ত্বিক সর্বোচ্চ ডেটা বহন ক্ষমতা।
> * **Option C (Latency):** একটি প্যাকেট উৎস থেকে গন্তব্যে পৌঁছাতে যে সময় লাগে।
> * **Option D (Error Rate):** লাইনে ডেটা পাঠানোর সময় ত্রুটিপূর্ণ বিট বা প্যাকেটের সংখ্যা।

<span style="color: #1D4ED8;">**Q20. Which port must be open to allow sending emails from a client to a server?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 25 or 587**</span>
* B. 110
* C. 143
* D. 443

> **ব্যাখ্যা:** ক্লায়েন্ট থেকে সার্ভারে বা এক মেইল সার্ভার থেকে আরেক মেইল সার্ভারে ইমেইল পাঠাতে **SMTP (Simple Mail Transfer Protocol)** ব্যবহৃত হয়। এর প্রচলিত পোর্ট হলো **25** (সার্ভার-টু-সার্ভার ও সাধারণ SMTP) এবং **587** (আধুনিক ক্লায়েন্ট থেকে নিরাপদ/authenticated মেইল সাবমিশনের জন্য)।
> **উদাহরণ:** Outlook বা Thunderbird থেকে ব্যাংকের মেইল সার্ভারে ইমেইল পাঠাতে ফায়ারওয়ালে পোর্ট **587** (বা **25**) খোলা থাকতে হয়।
> **অন্যান্য অপশনের কাজ:**
> * **110:** **POP3 (Post Office Protocol v3)** প্রোটোকলের পোর্ট, যা সার্ভার থেকে ইমেইল রিসিভ/ডাউনলোড করতে ব্যবহৃত হয়।
> * **143:** **IMAP (Internet Message Access Protocol)** প্রোটোকলের পোর্ট, যা সার্ভারেই ইমেইল সিঙ্ক ও রিসিভ করতে ব্যবহৃত হয়।
> * **443:** **HTTPS** (সুরক্ষিত ওয়েব ব্রাউজিং)-এর পোর্ট।

<span style="color: #1D4ED8;">**Q21. Which command is used to view active connections and ports?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. netstat**</span>
* B. ping
* C. nslookup
* D. ipconfig

> **ব্যাখ্যা:** Windows ও Linux উভয় সিস্টেমেই বর্তমানে চলমান নেটওয়ার্ক সংযোগ (active connections), খোলা পোর্ট (listening ports) এবং সংশ্লিষ্ট প্রোটোকল (TCP/UDP) দেখতে **`netstat`** (Network Statistics) কমান্ড ব্যবহার করা হয়।
> **উদাহরণ:** সার্ভারে কোন পোর্টে কোন প্রোগ্রাম সংযুক্ত আছে বা সন্দেহজনক কোনো বাহ্যিক সংযোগ চলছে কি না তা দেখতে `netstat -ano` (Windows) বা `netstat -tulnp` (Linux) চালানো হয়।
> **অন্যান্য অপশনের কাজ:**
> * **ping:** গন্তব্য হোস্ট সচল আছে কি না ও সংযোগের সময় (RTT) যাচাই করে।
> * **nslookup:** ডোমেইন নামের বিপরীতে IP (Internet Protocol) address (DNS (Domain Name System) রেকর্ড) খুঁজে বের করে।
> * **ipconfig:** Windows হোস্টের IP (Internet Protocol) কনফিগারেশন দেখায়।

<span style="color: #1D4ED8;">**Q22. Which of the following service use TCP?**</span>
* A. DHCP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SMTP**</span>
* C. CSMA
* D. DNS

> **ব্যাখ্যা:** **SMTP (Simple Mail Transfer Protocol)** ইমেইল আদান-প্রদানের জন্য **TCP** (পোর্ট 25, 587) ব্যবহার করে। কারণ ইমেইল পাঠানোর সময় কোনো শব্দ বা তথ্য যেন হারিয়ে না যায় এবং সঠিক ক্রমে গন্তব্যে পৌঁছায়—তার জন্য TCP-এর নির্ভরযোগ্য (reliable) ও সংযোগ-ভিত্তিক ডেলিভারি প্রয়োজন।
> **উদাহরণ:** গ্রাহকের কাছে ব্যাংকের ই-স্টেটমেন্ট পাঠানোর সময় প্রতিটি বাইট নিখুঁতভাবে পৌঁছাতে SMTP-এর নিচে TCP কাজ করে।
> **অন্যান্য অপশনের কাজ:**
> * **DHCP (Dynamic Host Configuration Protocol):** নেটওয়ার্কে স্বয়ংক্রিয় IP (Internet Protocol) বরাদ্দ দিতে **UDP** (পোর্ট 67, 68) ব্যবহার করে।
> * **CSMA:** এটি কোনো ট্রান্সপোর্ট লেয়ার সার্ভিস নয়, বরং Data Link Layer-এ শেয়ার্ড চ্যানেল অ্যাক্সেস নিয়ন্ত্রণ পদ্ধতি (যেমন CSMA/CD, CSMA/CA)।
> * **DNS (Domain Name System):** সাধারণ দ্রুত নাম-রূপান্তর query-র জন্য **UDP** (পোর্ট 53) ব্যবহার করে *(যদিও বড় রেসপন্স বা zone transfer-এ TCP (Transmission Control Protocol)-ও ব্যবহৃত হয়, তবে প্রদত্ত বিকল্পগুলোর মধ্যে SMTP (Simple Mail Transfer Protocol) সম্পূর্ণরূপে TCP-নির্ভর)*।

<span style="color: #1D4ED8;">**Q23. Which standard TCP port is assigned for contacting SSH servers?**</span>
* A. 21
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 22**</span>
* C. 23
* D. 24

> **ব্যাখ্যা:** **SSH (Secure Shell)** সার্ভারের সাথে নিরাপদ ও এনক্রিপ্টেড রিমোট কমান্ড-লাইন সংযোগ স্থাপনের জন্য স্ট্যান্ডার্ড **TCP পোর্ট 22** নির্ধারিত রয়েছে।
> **উদাহরণ:** ডেটা সেন্টারে থাকা Linux ব্যাংকিং সার্ভারে রিমোটভাবে রক্ষণাবেক্ষণ করতে অ্যাডমিন `ssh user@server-ip` চালালে সেটি বাই-ডিফল্ট পোর্ট **22**-এ সংযোগ করে।
> **অন্যান্য অপশনের কাজ:**
> * **21:** **FTP** (File Transfer Protocol)-এর কন্ট্রোল পোর্ট।
> * **23:** **Telnet** (অনিরাপদ রিমোট টার্মিনাল)-এর পোর্ট।
> * **24:** প্রাইভেট মেইল সিস্টেমের জন্য সংরক্ষিত (সাধারণ স্ট্যান্ডার্ড সার্ভিসে ব্যবহৃত হয় না)।

<span style="color: #1D4ED8;">**Q24. An administrator is troubleshooting network connectivity and would like to view the path that packets are taking from workstation A to server 1. Which of the following command line tools is MOST appropriate to use?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. traceroute**</span>
* B. dig
* C. ping
* D. route

> **ব্যাখ্যা:** নেটওয়ার্কে প্যাকেট উৎস (Workstation A) থেকে গন্তব্য (Server 1) পর্যন্ত পৌঁছাতে **কোন কোন পথ ও রাউটার (hops) অতিক্রম করছে** এবং প্রতিটি ধাপে কত সময় লাগছে তা দেখতে **`traceroute`** (Linux/macOS-এ; Windows-এ `tracert`) কমান্ড সবচেয়ে উপযুক্ত। এটি IP প্যাকেটের TTL (Time To Live) মান ধাপে ধাপে বাড়িয়ে প্রতিটি মধ্যবর্তী রাউটার শনাক্ত করে।
> **উদাহরণ:** ব্যাংকের প্রধান সার্ভার ধীর হয়ে গেলে কোন ISP রাউটারে প্যাকেট আটকে যাচ্ছে তা বের করতে অ্যাডমিন `traceroute server1` চালান।
> **অন্যান্য অপশনের কাজ:**
> * **dig:** DNS (Domain Name System) সার্ভার থেকে ডোমেইন সম্পর্কিত রেকর্ড (A, MX, NS ইত্যাদি) query করে।
> * **ping:** গন্তব্যে সংযোগ পৌঁছায় কি না ও মোট round-trip সময় দেখায়, কিন্তু মাঝের পথের রাউটারগুলো দেখায় না।
> * **route:** লোকাল কম্পিউটারের রাউটিং টেবিল দেখে বা পরিবর্তন করে।

<span style="color: #1D4ED8;">**Q25. Which statement best describes a public IP address?**</span>
* A. Used only within a local network
* B. Not routable on the Internet
* C. Assigned only by local routers
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Unique and globally routable on the Internet**</span>

> **ব্যাখ্যা:** **Public IP Address** হলো এমন একটি IP ঠিকানা যা পুরো বিশ্বজুড়ে **একক বা অনন্য (Unique)** এবং **পাবলিক ইন্টারনেটে সরাসরি রাউটেবল (Globally Routable)**। ইন্টারনেটে যেকোনো সার্ভার বা ওয়েবসাইটে পৌঁছাতে হলে Public IP-এর প্রয়োজন হয়, যা ISP বা আঞ্চলিক ইন্টারনেট রেজিস্ট্রি (RIR) বরাদ্দ দেয়।
> **উদাহরণ:** `8.8.8.8` বা আপনার ব্যাংকের ওয়েবসাইটের আসল সার্ভার IP হলো Public IP। *(বিপরীতে `192.168.x.x` বা `10.x.x.x` হলো **Private IP**, যা শুধু লোকাল নেটওয়ার্কে ব্যবহৃত হয় ও NAT-এর মাধ্যমে ইন্টারনেটে যায়।)*

<span style="color: #1D4ED8;">**Q26. Port number for HTTP is:**</span>
* A. 21
* B. 25
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 80**</span>
* D. 443

> **ব্যাখ্যা:** সাধারণ (unencrypted) **HTTP (Hypertext Transfer Protocol)**-এর স্ট্যান্ডার্ড TCP পোর্ট নম্বর হলো **80**। ওয়েব ব্রাউজারে `http://example.com` লিখলে ব্রাউজার স্বয়ংক্রিয়ভাবে সার্ভারের পোর্ট 80-এ সংযোগ করে।
> **উদাহরণ:** কোনো ওয়েব সার্ভার ইনস্টল করার পর সাধারণ HTTP সাইট চালাতে ফায়ারওয়ালে পোর্ট **80** খুলতে হয় (আর HTTPS-এর জন্য **443**)।
> **অন্যান্য অপশনের কাজ:**
> * **21:** **FTP** (ফাইল ট্রান্সফার)-এর কন্ট্রোল পোর্ট।
> * **25:** **SMTP** (ইমেইল পাঠানো)-এর পোর্ট।
> * **443:** **HTTPS** (এনক্রিপ্টেড ওয়েব ব্রাউজিং)-এর পোর্ট।

### Database Management Systems (DBMS & SQL) (4)

<span style="color: #1D4ED8;">**Q27. What does ACID stand for in database transactions?**</span>
* A. All Columns in Database
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Atomicity, Consistency, Isolation, Durability**</span>
* C. Automated Commit in Database
* D. Association of Conditions in Data

> **ব্যাখ্যা:** ডাটাবেস ট্রানজেকশনের নির্ভরযোগ্যতা নিশ্চিত করতে **ACID** হলো চারটি মৌলিক বৈশিষ্ট্যের সংক্ষিপ্ত রূপ:
> * **Atomicity (অবিভাজ্যতা):** ট্রানজেকশনটি পুরোপুরি সম্পন্ন হবে, নইলে সম্পূর্ণ বাতিল (rollback) হবে—"All or Nothing"।
> * **Consistency (সামঞ্জস্যতা):** ট্রানজেকশনের আগে ও পরে ডাটাবেস সব বৈধ নিয়ম মেনে সামঞ্জস্যপূর্ণ অবস্থায় থাকবে।
> * **Isolation (বিচ্ছিন্নতা):** একসাথে চলা একাধিক ট্রানজেকশন একে অপরের ওপর কোনো অবাঞ্ছিত প্রভাব ফেলবে না।
> * **Durability (স্থায়িত্ব):** একবার ট্রানজেকশন সফল (commit) হয়ে গেলে সিস্টেম ক্র্যাশ বা বিদ্যুৎ চলে গেলেও তা স্থায়ীভাবে সংরক্ষিত থাকবে।
> **উদাহরণ:** অ্যাকাউন্ট A থেকে ৫,০০০ টাকা কেটে অ্যাকাউন্ট B-তে জমা করার সময় মাঝপথে বিদ্যুৎ চলে গেলে টাকা গায়েব না হয়ে পুরো লেনদেন বাতিল হবে (Atomicity), আর সফল হলে দুজনের মোট ব্যালেন্স অপরিবর্তিত থাকবে (Consistency)।

<span style="color: #1D4ED8;">**Q28. If a process fails, most operating systems write the error information to a ---**</span>
* A. new file
* B. another running file
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. log file**</span>
* D. database

> **ব্যাখ্যা:** কোনো প্রসেস বা অ্যাপ্লিকেশন ব্যর্থ (fail/crash) হলে বেশিরভাগ অপারেটিং সিস্টেম ও সফটওয়্যার সেই ত্রুটির বিস্তারিত তথ্য, সময় ও কারণ একটি **Log File**-এ লিখে রাখে। সিস্টেম অ্যাডমিনিস্ট্রেটররা পরে এই লগ ফাইল দেখে সমস্যার মূল কারণ (troubleshooting ও root cause analysis) বের করেন।
> **উদাহরণ:** Linux সার্ভারে সিস্টেম এরর `/var/log/syslog`-এ এবং Windows-এ Event Viewer লগে জমা হয়; ব্যাংকের পেমেন্ট সার্ভিস থেমে গেলে ইঞ্জিনিয়ার প্রথমেই Error Log পরীক্ষা করেন।

<span style="color: #1D4ED8;">**Q29. After groups have been established, SQL applies predicates in the clause, allowing aggregate functions to be used.**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Having**</span>
* B. Where
* C. With
* D. Select

> **ব্যাখ্যা:** SQL-এ `GROUP BY` ব্যবহার করে ডেটাগুলোকে গ্রুপে ভাগ করার **পরে** সেই গ্রুপগুলোর ওপর শর্ত (predicate) প্রয়োগ করতে **`HAVING`** ক্লজ ব্যবহার করা হয়, এবং এখানেই `SUM()`, `COUNT()`, `AVG()` ইত্যাদি Aggregate Function ব্যবহার করা যায়।
> **উদাহরণ:** প্রতিটি শাখার মোট আমানত বের করে শুধু যেসব শাখার মোট আমানত ১০ লাখ টাকার বেশি সেগুলো দেখাতে:
> `SELECT branch_id, SUM(balance) FROM accounts GROUP BY branch_id HAVING SUM(balance) > 1000000;`
> **অন্যান্য অপশনের কাজ:**
> * **Where:** গ্রুপ তৈরির **আগে** একক সারি (row) ফিল্টার করে এবং এতে সরাসরি Aggregate Function ব্যবহার করা যায় না।
> * **With:** Common Table Expression (CTE) বা অস্থায়ী নামযুক্ত রেজাল্ট সেট তৈরি করে।
> * **Select:** কোন কোন কলাম বা মান আউটপুটে দেখানো হবে তা নির্বাচন করে।

<span style="color: #1D4ED8;">**Q30. Which command is used to remove a table?**</span>
* A. DELETE
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. DROP**</span>
* C. REMOVE
* D. Truncate

> **ব্যাখ্যা:** SQL-এ ডাটাবেস থেকে কোনো টেবিলের ভেতরের সব তথ্যসহ **সম্পূর্ণ টেবিলটিই (কাঠামো/schema সহ) চিরতরে মুছে ফেলতে** **`DROP`** কমান্ড (`DROP TABLE table_name;`) ব্যবহার করা হয়। এটি একটি DDL (Data Definition Language) কমান্ড।
> **উদাহরণ:** `DROP TABLE temp_transactions;` চালালে `temp_transactions` টেবিলটি ও এর সব ডেটা ডাটাবেস থেকে পুরোপুরি বিলুপ্ত হয়ে যাবে।
> **অন্যান্য অপশনের কাজ:**
> * **DELETE:** এটি DML (Data Manipulation Language) কমান্ড; শর্ত (`WHERE`) দিয়ে টেবিলের নির্দিষ্ট বা সব সারি (rows) মুছে ফেলে, কিন্তু টেবিলের কাঠামো ঠিক থাকে এবং Rollback করা যায়।
> * **Truncate:** এটি DDL (Data Definition Language) কমান্ড; টেবিলের সব সারি খুব দ্রুত মুছে ফেলে তবে খালি টেবিলের কাঠামোটি বজায় রাখে।
> * **REMOVE:** SQL (Structured Query Language)-এ টেবিল মোছার জন্য প্রচলিত কোনো স্ট্যান্ডার্ড কমান্ড নয়।

### Operating Systems & System Administration (6)

<span style="color: #1D4ED8;">**Q31. What does "GUI" stand for in computing?**</span>
* A. Global User Interface
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Graphical User Interface**</span>
* C. General Utility Interface
* D. Graphical Unit Interconnection

> **ব্যাখ্যা:** কম্পিউটিংয়ে **GUI**-এর পূর্ণরূপ হলো **Graphical User Interface**। এতে ব্যবহারকারী জটিল টেক্সট কমান্ড টাইপ না করেই মাউস বা টাচের মাধ্যমে আইকন, বাটন, মেনু ও উইন্ডো দেখে সহজে কম্পিউটার পরিচালনা করতে পারেন।
> **উদাহরণ:** Windows, macOS বা ব্যাংকের ক্যাশ কাউন্টারের সফটওয়্যারে মাউস দিয়ে বাটনে ক্লিক করে কাজ করা হলো GUI; আর Command Prompt বা Linux Terminal হলো CLI (Command Line Interface)। *(অন্য অপশনগুলো সঠিক পূর্ণরূপ নয়।)*

<span style="color: #1D4ED8;">**Q32. Which command in Linux is used to change the permissions of a file?**</span>
* A. chown
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. chmod**</span>
* C. chgrp
* D. umask

> **ব্যাখ্যা:** Linux বা Unix সিস্টেমে কোনো ফাইল বা ডিরেক্টরির অনুমতি (**Read `r=4`, Write `w=2`, Execute `x=1`**) পরিবর্তন করতে **`chmod` (change mode)** কমান্ড ব্যবহৃত হয়।
> **উদাহরণ:** ব্যাংকের ব্যাকআপ স্ক্রিপ্ট শুধু মালিক চালাতে পারবেন ও অন্যরা পড়তে পারবেন এমন পারমিশন দিতে `chmod 744 backup.sh` কমান্ড ব্যবহার করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **chown:** ফাইলের মালিক (owner) এবং গ্রুপ পরিবর্তন করে।
> * **chgrp:** শুধু ফাইলের গ্রুপ (group ownership) পরিবর্তন করে।
> * **umask:** নতুন তৈরি হওয়া ফাইল বা ডিরেক্টরির ডিফল্ট পারমিশন মাস্ক নির্ধারণ করে।

<span style="color: #1D4ED8;">**Q33. If a process is executing in its critical section, then no other processes can be executing in their critical section. What is the condition called?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. mutual exclusion**</span>
* B. race condition
* C. critical condition.
* D. synchronous condition

> **ব্যাখ্যা:** অপারেটিং সিস্টেমে কোনো শেয়ার্ড রিসোর্স ব্যবহারের কোড অংশকে **Critical Section** বলে। যখন একটি প্রসেস তার Critical Section-এ কাজ করছে, তখন অন্য কোনো প্রসেসকে তার Critical Section-এ ঢুকতে না দেওয়ার এই শর্ত বা নিয়মকে **Mutual Exclusion** বলা হয়। এটি Semaphore বা Mutex লক দিয়ে নিশ্চিত করা হয়।
> **উদাহরণ:** একই ব্যাংক অ্যাকাউন্টের ব্যালেন্সে একসাথে দুটি লেনদেন আপডেট করতে গেলে ডেটা ভুল হয়ে যাবে; তাই Mutual Exclusion নিশ্চিত করে এক সময়ে কেবল একটি প্রসেসই ব্যালেন্স আপডেট করতে পারে।
> **অন্যান্য অপশনের কাজ:**
> * **Race condition:** একাধিক প্রসেস বা থ্রেড একসাথে শেয়ার্ড ডেটা পরিবর্তন করতে গিয়ে অনিশ্চিত ও ভুল ফলাফল তৈরি হওয়ার ত্রুটি। *(অন্য দুটি অপশন প্রচলিত OS (Operating System) পরিভাষা নয়।)*

<span style="color: #1D4ED8;">**Q34. Which scheduling algorithm gives minimum average waiting time**</span>
* A. FCFS
* B. Round Robin
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SJF**</span>
* D. Priority

> **ব্যাখ্যা:** CPU শিডিউলিং অ্যালগরিদমগুলোর মধ্যে **SJF (Shortest Job First)** প্রদত্ত প্রসেসগুলোর জন্য **সর্বনিম্ন গড় অপেক্ষার সময় (Minimum Average Waiting Time)** নিশ্চিত করে। কারণ এতে যে প্রসেসের CPU burst time সবচেয়ে কম, তাকে আগে চালানো হয়—ফলে অন্য ছোট প্রসেসগুলোকে দীর্ঘ কাজের পেছনে আটকে থাকতে হয় না।
> **উদাহরণ:** একজন গ্রাহকের কাজ করতে ২০ মিনিট লাগবে আর ৩ জনের কাজ করতে ১ মিনিট করে লাগবে—আগে ১ মিনিটের ৩ জনকে সেবা দিলে সবার গড় অপেক্ষার সময় অনেক কমে যায়।
> **অন্যান্য অপশনের কাজ:**
> * **FCFS (First-Come, First-Served):** যে আগে আসে সে আগে সেবা পায়; বড় কাজ সামনে পড়লে Convoy Effect-এ গড় অপেক্ষার সময় বেড়ে যায়।
> * **Round Robin:** প্রতিটি প্রসেসকে সমান সময়-খণ্ড (Time Quantum) দিয়ে ঘুরিয়ে চালায়; response time ভালো হলেও গড় অপেক্ষার সময় SJF (Shortest Job First)-এর চেয়ে বেশি হতে পারে।
> * **Priority:** অগ্রাধিকারের ভিত্তিতে কাজ চালায়; নিম্ন-অগ্রাধিকারের প্রসেস Starvation-এ পড়তে পারে।

<span style="color: #1D4ED8;">**Q35. Context switching occurs in:**</span>
* A. Compiler
* B. Memory
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. CPU**</span>
* D. I/O device

> **ব্যাখ্যা:** **Context Switching** ঘটে **CPU**-তে। যখন অপারেটিং সিস্টেম CPU-তে চলমান একটি প্রসেস বা থ্রেডকে থামিয়ে অন্য একটি প্রসেস চালানোর সিদ্ধান্ত নেয়, তখন বর্তমান প্রসেসের CPU রেজিস্টার ও Program Counter-এর অবস্থা সংরক্ষণ (PCB-তে) করে নতুন প্রসেসের অবস্থা **CPU**-তে লোড করা হয়—এই প্রক্রিয়াই Context Switching।
> **উদাহরণ:** ব্যাংকের সার্ভারের একটি CPU কোর একই সেকেন্ডে শত শত বার এক গ্রাহকের লেনদেন প্রসেস থেকে আরেক গ্রাহকের রিকোয়েস্ট প্রসেসে দ্রুত সুইচ করে।
> **অন্যান্য অপশনের কাজ:**
> * **Compiler:** সোর্স কোডকে মেশিন কোডে অনুবাদ করে।
> * **Memory (RAM (Random Access Memory)):** প্রসেসের ডেটা ও PCB (Process Control Block) সংরক্ষণ করে রাখে, কিন্তু এক্সিকিউশন ও সুইচিং ঘটে CPU (Central Processing Unit)-তে।
> * **I/O device:** ইনপুট ও আউটপুট আদান-প্রদান করে।

<span style="color: #1D4ED8;">**Q36. Which command is used to display the IP configuration on a Windows host?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. ipconfig**</span>
* B. route print
* C. netstat
* D. tracert

> **ব্যাখ্যা:** Windows অপারেটিং সিস্টেমে কম্পিউটারের নেটওয়ার্ক অ্যাডাপ্টারের IP address, Subnet Mask ও Default Gateway দেখতে **`ipconfig`** কমান্ড ব্যবহৃত হয়। বিস্তারিত তথ্য (MAC address, DNS, DHCP সার্ভার) দেখতে `ipconfig /all` চালানো হয়। *(Linux-এ এর সমতুল্য কমান্ড হলো `ifconfig` বা `ip addr`।)*
> **উদাহরণ:** অফিসে ইন্টারনেট না পেলে সাপোর্ট ইঞ্জিনিয়ার `ipconfig` চালিয়ে দেখেন পিসি ঠিকমতো IP ও গেটওয়ে পেয়েছে কি না।
> **অন্যান্য অপশনের কাজ:**
> * **route print:** কম্পিউটারের লোকেল রাউটিং টেবিল দেখায়।
> * **netstat:** সক্রিয় নেটওয়ার্ক সংযোগ (active connections) ও খোলা পোর্টসমূহ দেখায়।
> * **tracert:** উৎস থেকে গন্তব্যে পৌঁছাতে ডেটা প্যাকেট কোন কোন রাউটার (hop) অতিক্রম করে তা দেখায়।

### Computer Architecture, Hardware, Digital Logic Design & EEE (7)

<span style="color: #1D4ED8;">**Q37. Which storage has fastest access speed?**</span>
* A. HDD
* B. SSD
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Cache**</span>
* D. DVD

> **ব্যাখ্যা:** মেমোরি হায়ারার্কিতে CPU-এর যত কাছাকাছি মেমোরি থাকে, তার অ্যাক্সেস গতি তত বেশি হয় (`Register > Cache > RAM > SSD > HDD > DVD`)। প্রদত্ত অপশনগুলোর মধ্যে **Cache** (যা অতি দ্রুতগতির SRAM দিয়ে তৈরি এবং CPU-এর ভেতরে বা খুব কাছে থাকে) সবচেয়ে দ্রুতগতিতে ডেটা সরবরাহ করে।
> **উদাহরণ:** CPU বারবার ব্যবহার হওয়া তথ্য RAM বা হার্ডডিস্কে খুঁজতে না গিয়ে সরাসরি Cache থেকে মুহূর্তেই নিয়ে নেয়—যেমন ডেস্কে প্রায়ই প্রয়োজনীয় ফাইল হাতের কাছে রাখা।
> **অন্যান্য অপশনের কাজ:**
> * **HDD (Hard Disk Drive):** ঘূর্ণায়মান ম্যাগনেটিক ডিস্কভিত্তিক স্থায়ী স্টোরেজ; গতি তুলনামূলক ধীর।
> * **SSD (Solid State Drive):** ফ্ল্যাশ মেমোরিভিত্তিক স্থায়ী স্টোরেজ; HDD (Hard Disk Drive)-এর চেয়ে অনেক দ্রুত কিন্তু Cache বা RAM (Random Access Memory)-এর চেয়ে ধীর।
> * **DVD:** অপটিক্যাল ডিস্ক স্টোরেজ, যা প্রদত্ত বিকল্পগুলোর মধ্যে সবচেয়ে ধীর।

<span style="color: #1D4ED8;">**Q38. Which component is often referred to as the "brain" of the computer?**</span>
* A. Hard Drive
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Central Processing Unit (CPU)**</span>
* C. RAM
* D. Power Supply Unit

> **ব্যাখ্যা:** **Central Processing Unit (CPU)**-কে কম্পিউটারের **"Brain" (মস্তিষ্ক)** বলা হয়। কারণ কম্পিউটারের সব গাণিতিক ও যুক্তিমূলক হিসাব (ALU-এর মাধ্যমে) এবং অন্যান্য সব হার্ডওয়্যারের কাজের সমন্বয় ও নিয়ন্ত্রণ (Control Unit-এর মাধ্যমে) CPU-ই সম্পন্ন করে।
> **উদাহরণ:** একজন গ্রাহক ATM থেকে টাকা তুলতে পিন দিলে পিন যাচাই, ব্যালেন্স বিয়োগ ও টাকা বের করার নির্দেশনা সব প্রসেস করে CPU।
> **অন্যান্য অপশনের কাজ:**
> * **Hard Drive:** দীর্ঘমেয়াদি স্থায়ী ডেটা ও সফটওয়্যার সংরক্ষণ করে (Power বন্ধ হলেও ডেটা থাকে)।
> * **RAM (Random Access Memory):** চলমান প্রোগ্রাম ও ডেটা সাময়িকভাবে ধরে রাখে যাতে CPU (Central Processing Unit) দ্রুত ব্যবহার করতে পারে।
> * **Power Supply Unit (PSU):** ওয়াল সকেটের AC বিদ্যুৎকে কম্পিউটারের উপযোগী নিম্ন-ভোল্টেজ DC বিদ্যুতে রূপান্তর করে।

<span style="color: #1D4ED8;">**Q39. What is the result of the logic operation: (1 AND 0) OR (1 AND 1)?**</span>
* A. 0
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 1**</span>
* C. Null
* D. -1

> **ব্যাখ্যা:** প্রদত্ত লজিক এক্সপ্রেশনটি হলো `(1 AND 0) OR (1 AND 1)`। বুলিয়ান অ্যালজেব্রায় ধাপে ধাপে হিসাব:
> ১. প্রথম ব্র্যাকেট: `1 AND 0 = 0` *(কারণ AND অপারেশনে সব ইনপুট `1` হলে তবেই আউটপুট `1` হয়)*
> ২. দ্বিতীয় ব্র্যাকেট: `1 AND 1 = 1` *(উভয় ইনপুটই `1`)*
> ৩. এবার OR অপারেশন: `0 OR 1 = 1` *(কারণ OR অপারেশনে যেকোনো একটি ইনপুট `1` হলেই আউটপুট `1` হয়)*
> সুতরাং চূড়ান্ত ফলাফল **1**।

<span style="color: #1D4ED8;">**Q40. What is a "Logic Gate" that outputs 1 only if the inputs are different (e.g., 1 and 0)?**</span>
* A. AND
* B. OR
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. XOR**</span>
* D. NAND

> **ব্যাখ্যা:** **XOR (Exclusive OR)** এমন একটি লজিক গেট যার আউটপুট কেবল তখনই `1` হয় যখন ইনপুট দুটি **ভিন্ন** হয় (`1` ও `0` অথবা `0` ও `1`)। ইনপুট দুটি একই হলে (`0` ও `0` বা `1` ও `1`) আউটপুট `0` হয়।
> **উদাহরণ:** মেমোরি বা নেটওয়ার্কে **Parity Bit** পরীক্ষা করে ডেটা ত্রুটি ধরা এবং Cryptography-তে এনক্রিপশনের কাজে XOR গেট ব্যাপকভাবে ব্যবহৃত হয়।
> **অন্যান্য অপশনের কাজ:**
> * **AND:** সব ইনপুট `1` হলেই কেবল আউটপুট `1` হয়।
> * **OR:** যেকোনো একটি ইনপুট `1` হলেই আউটপুট `1` হয় (`1` ও `1`-এও `1` দেয়)।
> * **NAND:** AND-এর বিপরীত; উভয় ইনপুট `1` হলে `0`, বাকি সব ক্ষেত্রে `1` দেয়।

<span style="color: #1D4ED8;">**Q41. What is the decimal value of the binary number 111?**</span>
* A. 3
* B. 5
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 7**</span>
* D. 9

> **ব্যাখ্যা:** বাইনারি সংখ্যা `111`-কে দশমিকে (Decimal) রূপান্তর করতে প্রতিটি অঙ্কের স্থানীয় মান ($2^n$) দিয়ে গুণ করে যোগ করতে হয়:
> $$(111)_2 = (1 	imes 2^2) + (1 	imes 2^1) + (1 	imes 2^0) = (1 	imes 4) + (1 	imes 2) + (1 	imes 1) = 4 + 2 + 1 = 7$$
> সুতরাং বাইনারি `111`-এর দশমিক মান হলো **7**।

<span style="color: #1D4ED8;">**Q42. The memory that is allocated for any object is**</span>
* A. Cache
* B. HDD
* C. ROM
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. RAM**</span>

> **ব্যাখ্যা:** প্রোগ্রাম চলাকালে (runtime) কোনো **Object** তৈরি হলে সেটির জন্য প্রসেসরের তাৎক্ষণিক ব্যবহারের উপযোগী মেমোরি **RAM (Random Access Memory)**-এ (বিশেষত Heap বা Stack অংশে) বরাদ্দ করা হয়। প্রোগ্রাম বন্ধ হলে বা অবজেক্টের কাজ শেষ হলে সেই মেমোরি মুক্ত (free/garbage collected) হয়।
> **উদাহরণ:** Java বা C++-এ `new Account()` লিখলে প্রোগ্রাম রান হওয়ার সময় RAM-এর Heap এলাকায় ওই অবজেক্টের জন্য জায়গা বরাদ্দ হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Cache:** CPU (Central Processing Unit)-এর অভ্যন্তরীণ অতি দ্রুতগতির বাফার মেমোরি, যেখানে OS (Operating System) বা প্রোগ্রামার সরাসরি অবজেক্ট অ্যালোকেট করেন না।
> * **HDD (Hard Disk Drive):** স্থায়ী স্টোরেজ, যেখানে ফাইল বা ডাটাবেস সংরক্ষিত থাকে।
> * **ROM (Read-Only Memory):** অপরিবর্তনীয় ফার্মওয়্যার (BIOS/UEFI) রাখার স্থায়ী মেমোরি।

<span style="color: #1D4ED8;">**Q43. Which of the following is a type of memory that retains its contents even when the power is turned off?**</span>
* A. RAM
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. ROM**</span>
* C. Cache memory
* D. Register

> **ব্যাখ্যা:** **ROM (Read-Only Memory)** হলো এক ধরনের **Non-volatile memory**, যা কম্পিউটারের বিদ্যুৎ সংযোগ বন্ধ করে দিলেও ভেতরের তথ্য মুছে যায় না বরং স্থায়ীভাবে ধরে রাখে। কম্পিউটার চালু করার প্রাথমিক নির্দেশাবলি (BIOS/UEFI firmware) এতে সংরক্ষিত থাকে।
> **উদাহরণ:** কম্পিউটার বন্ধ করে আবার চালু করলেও মাদারবোর্ডের BIOS সেটিংস ও বুট প্রোগ্রাম ROM থেকে ঠিকই লোড হয়।
> **অন্যান্য অপশনের কাজ:**
> * **RAM (Random Access Memory), Cache memory ও Register:** এগুলো সবই **Volatile memory**—অর্থাৎ বিদ্যুৎ চলে গেলে বা পিসি বন্ধ হলে এদের ভেতরের সব তথ্য মুছে যায়।

### Cyber Security, Cryptography & Software Security (10)

<span style="color: #1D4ED8;">**Q44. Which attack floods a system with traffic?**</span>
* A. Phishing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. DOS**</span>
* C. Spoofing
* D. Sniffing

> **ব্যাখ্যা:** **DoS (Denial of Service)** এমন একটি সাইবার আক্রমণ যেখানে আক্রমণকারী কোনো সার্ভার, ওয়েবসাইট বা নেটওয়ার্কে একসাথে বিপুল পরিমাণ ভুয়া ট্রাফিক বা রিকোয়েস্ট পাঠিয়ে সিস্টেমকে ব্যস্ত বা অচল করে দেয়, ফলে বৈধ ব্যবহারকারীরা আর সেবা পায় না। একাধিক কম্পিউটার (Botnet) দিয়ে এটি করলে তাকে **DDoS (Distributed DoS)** বলে।
> **উদাহরণ:** কোনো ব্যাংকের ইন্টারনেট ব্যাংকিং ওয়েবসাইটে একসাথে লাখ লাখ ভুয়া লগইন রিকোয়েস্ট পাঠিয়ে আসল গ্রাহকদের লেনদেন বন্ধ করে দেওয়া।
> **অন্যান্য অপশনের কাজ:**
> * **Phishing:** ভুয়া ইমেইল বা লিংক পাঠিয়ে প্রতারণার মাধ্যমে পাসওয়ার্ড, পিন বা OTP (One-Time Password) চুরি করা।
> * **Spoofing:** নিজের আসল পরিচয় (যেমন IP (Internet Protocol) address, MAC (Media Access Control) বা email sender) লুকিয়ে অন্যের পরিচয়ের ছদ্মবেশ ধারণ করা।
> * **Sniffing:** নেটওয়ার্ক দিয়ে চলাচল করা ডেটা প্যাকেট গোপনে আড়ি পেতে পর্যবেক্ষণ বা সংগ্রহ করা।

<span style="color: #1D4ED8;">**Q45. Firewall is used to:**</span>
* A. Store data
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Monitor network traffic**</span>
* C. Compile programs
* D. Create backups

> **ব্যাখ্যা:** **Firewall** হলো হার্ডওয়্যার বা সফটওয়্যারভিত্তিক একটি নেটওয়ার্ক নিরাপত্তা ব্যবস্থা, যা নির্ধারিত নিরাপত্তা নিয়ম (security rules) অনুযায়ী ইনকামিং ও আউটগোয়িং **নেটওয়ার্ক ট্রাফিক পর্যবেক্ষণ (monitor) ও নিয়ন্ত্রণ (filter)** করে এবং অননুমোদিত সংযোগ আটকে দেয়।
> **উদাহরণ:** ব্যাংকের অভ্যন্তরীণ কোর ব্যাংকিং নেটওয়ার্ক ও বাইরের ইন্টারনেটের মাঝে দারোয়ানের মতো বসে থাকে—শুধু অনুমোদিত পোর্ট ও বৈধ ট্রাফিক ভেতরে ঢুকতে দেয়।
> *(অন্য অপশনগুলো যেমন ডেটা সংরক্ষণ করে Storage/Database, প্রোগ্রাম কম্পাইল করে Compiler এবং ব্যাকআপ নেয় Backup software।)*

<span style="color: #1D4ED8;">**Q46. Which concept ensures that a sender cannot deny having sent a message?**</span>
* A. Confidentiality
* B. Integrity
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Non-repudiation**</span>
* D. Availability

> **ব্যাখ্যা:** ইনফরমেশন সিকিউরিটিতে **Non-repudiation** নিশ্চিত করে যে কোনো বার্তা বা লেনদেন পাঠানোর পর প্রেরক আর অস্বীকার করতে পারবেন না যে তিনিই সেটি পাঠিয়েছেন। এটি সাধারণত প্রেরকের Private Key দিয়ে তৈরি **Digital Signature** এবং অডিট লগের মাধ্যমে নিশ্চিত করা হয়।
> **উদাহরণ:** একজন কর্মকর্তা ডিজিটাল স্বাক্ষর দিয়ে ফান্ড ট্রান্সফার অনুমোদন করলে সিস্টেমে তার প্রমাণ থেকে যায়—পরে তিনি "আমি এটি পাঠাইনি" বলে অস্বীকার করতে পারবেন না।
> **অন্যান্য অপশনের কাজ:**
> * **Confidentiality:** অনুমোদিত ব্যক্তি ছাড়া অন্য কেউ যেন তথ্য দেখতে না পায় (গোপনীয়তা)।
> * **Integrity:** তথ্য যেন মাঝপথে অননুমোদিতভাবে পরিবর্তিত বা বিকৃত না হয় (অখণ্ডতা)।
> * **Availability:** প্রয়োজনের সময় অনুমোদিত ব্যবহারকারীর জন্য সিস্টেম ও ডেটা সচল থাকা (প্রাপ্যতা)।

<span style="color: #1D4ED8;">**Q47. Which of the following describes a "Phishing" attack?**</span>
* A. Scanning ports to find open services
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Sending fraudulent emails to trick users into revealing credentials**</span>
* C. Overloading a server with traffic
* D. Intercepting Wi-Fi signals from a parking lot

> **ব্যাখ্যা:** **Phishing** হলো এক ধরনের Social Engineering সাইবার আক্রমণ, যেখানে প্রতারকরা ব্যাংক বা পরিচিত প্রতিষ্ঠানের ছদ্মবেশে ভুয়া ইমেইল, SMS বা নকল ওয়েবসাইটের লিংক পাঠিয়ে ব্যবহারকারীকে বিভ্রান্ত করে এবং তাদের **পাসওয়ার্ড, পিন, কার্ড নম্বর বা OTP হাতিয়ে নেয়**।
> **উদাহরণ:** "আপনার ব্যাংক অ্যাকাউন্ট ব্লক হয়ে যাবে, এখনই এই লিংকে লগইন করে যাচাই করুন"—এমন ভুয়া ইমেইল পাঠিয়ে লগইন তথ্য চুরি করা।
> **অন্যান্য অপশনের কাজ:**
> * **Port scanning (Option A):** সার্ভারে কোন কোন পোর্ট বা সার্ভিস খোলা আছে তা খুঁজে বের করা।
> * **DoS/DDoS (Option C):** অতিরিক্ত ট্রাফিক পাঠিয়ে সার্ভার অচল করে দেওয়া।
> * **Wireless sniffing/Eavesdropping (Option D):** অনিরাপদ Wi-Fi সিগন্যাল গোপনে ধরে তথ্য দেখা।

<span style="color: #1D4ED8;">**Q48. Which of the following effectively mitigates "Social Engineering" attacks?**</span>
* A. Installing a stronger firewall
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Regular security awareness training for employees**</span>
* C. Increasing the complexity of database passwords
* D. Upgrading the server RAM

> **ব্যাখ্যা:** **Social Engineering** আক্রমণ প্রযুক্তিগত ত্রুটির চেয়ে মানুষের মনস্তত্ত্ব, ভয়, তাড়াহুড়া বা অজ্ঞতাকে কাজে লাগিয়ে (যেমন ফোনে ব্যাংক কর্মকর্তা সেজে OTP চাওয়া বা ফিশিং লিংকে ক্লিক করানো) তথ্য হাতিয়ে নেয়। ফায়ারওয়াল বা সার্ভারের RAM বাড়িয়ে মানুষের ভুল সিদ্ধান্ত ঠেকানো যায় না—তাই কর্মীদের নিয়মিত **Security Awareness Training** দেওয়াই এর সবচেয়ে কার্যকর প্রতিরোধ ব্যবস্থা।
> **উদাহরণ:** ব্যাংকের সব কর্মীকে নিয়মিত ফিশিং ইমেইল চেনার প্রশিক্ষণ ও মক-টেস্ট দিলে কেউ অজানা অ্যাটাচমেন্ট বা লিংকে ক্লিক করে প্রতারিত হবেন না।
> **অন্যান্য অপশনের কাজ:**
> * **Firewall / Strong DB passwords / Server RAM (Random Access Memory):** এগুলো নেটওয়ার্ক ট্রাফিক ফিল্টার, ডাটাবেস নিরাপত্তা বা সিস্টেমের গতি বাড়ায়, কিন্তু মানুষ নিজেই প্রতারিত হয়ে তথ্য বলে দিলে তা ঠেকাতে পারে না।

<span style="color: #1D4ED8;">**Q49. Which of the following is an Administrative Control?**</span>
* A. Security Guards
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. User Training Program**</span>
* C. Smart Cards
* D. Encryption

> **ব্যাখ্যা:** সিকিউরিটি কন্ট্রোল প্রধানত ৩ প্রকার: Administrative, Physical ও Technical। **Administrative Control** বলতে মানুষের আচরণ ও প্রক্রিয়া নিয়ন্ত্রণের জন্য তৈরি নীতিমালা, পদ্ধতি ও প্রশিক্ষণকে বোঝায়—তাই **User Training Program** একটি Administrative Control।
> **উদাহরণ:** ব্যাংকের নতুন কর্মীদের জন্য সাইবার নিরাপত্তা নীতিমালা পড়া বাধ্যতামূলক করা এবং নিয়মিত সচেতনতামূলক প্রশিক্ষণ দেওয়া।
> **অন্যান্য অপশনের কাজ:**
> * **Security Guards:** এটি **Physical Control** (ভৌত নিরাপত্তা ব্যবস্থা)।
> * **Smart Cards:** এটি ভৌত টোকেনসহ **Technical / Access Control** হিসেবে ব্যবহৃত হয়।
> * **Encryption:** এটি **Technical (Logical) Control**, যা সফটওয়্যার/অ্যালগরিদমের মাধ্যমে ডেটা সুরক্ষিত রাখে।

<span style="color: #1D4ED8;">**Q50. Which of the following is the most secure method for remote administration of a Linux server?**</span>
* A. Telnet using root account
* B. SSH using password authentication
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SSH using key-based authentication**</span>
* D. VNC without encryption

> **ব্যাখ্যা:** রিমোট Linux সার্ভার পরিচালনার সবচেয়ে নিরাপদ পদ্ধতি হলো **SSH (Secure Shell) ব্যবহার করে Key-based Authentication** (Public Key ও Private Key)। কারণ এতে সব ডেটা এনক্রিপ্টেড থাকে এবং পাসওয়ার্ড না থাকায় Brute-force বা Dictionary attack দিয়ে লগইন ভাঙা প্রায় অসম্ভব।
> **উদাহরণ:** ব্যাংকের প্রোডাকশন কোর সার্ভারে অ্যাডমিনরা পাসওয়ার্ডের বদলে নিজেদের কম্পিউটারে সুরক্ষিত Private Key (`~/.ssh/id_ed25519`) ব্যবহার করে SSH লগইন করেন।
> **অন্যান্য অপশনের কাজ:**
> * **Telnet using root:** সম্পূর্ণ প্লেইনটেক্সট (অনিরাপদ), পাসওয়ার্ড নেটওয়ার্কে সহজেই চুরি করা যায়।
> * **SSH (Secure Shell) using password:** এনক্রিপ্টেড হলেও দুর্বল পাসওয়ার্ড Brute-force আক্রমণে ভাঙার ঝুঁকি থাকে।
> * **VNC without encryption:** রিমোট ডেস্কটপ স্ক্রিন ও পাসওয়ার্ড এনক্রিপশন ছাড়া পাঠায়, যা অত্যন্ত ঝুঁকিপূর্ণ।

<span style="color: #1D4ED8;">**Q51. What describes a "Dictionary Attack"?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Guessing passwords by trying every word in a pre-defined list**</span>
* B. Trying every possible combination of characters (Brute Force)
* C. Stealing the physical password notebook
* D. Asking the user for their password

> **ব্যাখ্যা:** **Dictionary Attack** হলো এমন একটি পাসওয়ার্ড ভাঙার পদ্ধতি, যেখানে আক্রমণকারী এলোমেলো অক্ষর চেষ্টা না করে আগে থেকে তৈরি করা সাধারণ শব্দ, নাম ও ফাঁস হওয়া জনপ্রিয় পাসওয়ার্ডের একটি তালিকা (wordlist/dictionary) ব্যবহার করে একের পর এক লগইন করার চেষ্টা করে।
> **উদাহরণ:** `password123`, `dhaka2026`, `admin` ইত্যাদি লাখ লাখ পরিচিত শব্দ থাকা একটি ফাইল দিয়ে স্বয়ংক্রিয় স্ক্রিপ্ট চালিয়ে অ্যাকাউন্টে ঢোকার চেষ্টা করা।
> **অন্যান্য অপশনের কাজ:**
> * **Brute Force (Option B):** নির্দিষ্ট দৈর্ঘ্যের সম্ভাব্য সব অক্ষর, সংখ্যা ও চিহ্নের কম্বিনেশন (`aaa`, `aab`...) একে একে চেষ্টা করে, যা Dictionary Attack-এর চেয়ে অনেক বেশি সময়সাপেক্ষ।

<span style="color: #1D4ED8;">**Q52. What is the primary purpose of a "Demilitarized Zone" (DMZ)?**</span>
* A. To store the core database
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. To host public-facing services (Web, Email) separate from the Internal LAN**</span>
* C. To connect the CEO's computer to the internet
* D. To test viruses safely

> **ব্যাখ্যা:** **DMZ (Demilitarized Zone)** হলো অভ্যন্তরীণ সুরক্ষিত নেটওয়ার্ক (Internal LAN) এবং বাইরের অনিরাপদ ইন্টারনেটের মাঝখানে অবস্থিত একটি পৃথক ও বিচ্ছিন্ন সাবনেট বা বাফার জোন। জনসাধারণের জন্য উন্মুক্ত সেবা যেমন **Web Server, Email Server বা DNS Server** এই DMZ-এ রাখা হয়, যাতে কোনো পাবলিক সার্ভার হ্যাক হলেও আক্রমণকারী সরাসরি ভেতরের কোর নেটওয়ার্ক বা ডাটাবেসে ঢুকতে না পারে।
> **উদাহরণ:** ব্যাংকের পাবলিক ওয়েবসাইট ও ইন্টারনেট ব্যাংকিংয়ের ফ্রন্ট-এন্ড সার্ভার DMZ-এ থাকে, আর গ্রাহকের মূল হিসাবের কোর ব্যাংকিং ডাটাবেস থাকে ভেতরের সুরক্ষিত LAN-এ।

<span style="color: #1D4ED8;">**Q53. Wrapping data and its related functionality into a single entity is known as**</span>
* A. Abstraction
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Encapsulation**</span>
* C. Polymorphism
* D. Modularity

> **ব্যাখ্যা:** Object-Oriented Programming-এ ডেটা (variables/attributes) এবং সেই ডেটার ওপর কাজ করা ফাংশনগুলোকে (methods) একটি একক ইউনিট বা **Class**-এর ভেতর একত্রে আবদ্ধ করে রাখাকে **Encapsulation** বলে। এর সাথে `private`/`protected` ব্যবহার করে ডেটা সুরক্ষাও (Data Hiding) নিশ্চিত করা হয়।
> **উদাহরণ:** `BankAccount` ক্লাসের ভেতর `balance` (private ডেটা) এবং `deposit()` ও `withdraw()` মেথড একসাথে রাখা, যাতে বাইরের কেউ সরাসরি `balance` পরিবর্তন করতে না পারে।
> **অন্যান্য অপশনের কাজ:**
> * **Abstraction:** জটিল অভ্যন্তরীণ বিবরণ লুকিয়ে শুধু প্রয়োজনীয় ব্যবহারযোগ্য ইন্টারফেস দেখানো।
> * **Polymorphism:** একই ফাংশন বা অপারেটরের ভিন্ন ভিন্ন প্রেক্ষাপটে ভিন্ন আচরণ করার ক্ষমতা।
> * **Modularity:** বড় প্রোগ্রামকে ছোট ছোট স্বাধীন মডিউলে ভাগ করে পরিচালনা করা।

### Software Engineering & System Design (SDLC) (3)

<span style="color: #1D4ED8;">**Q54. Which model is known as linear sequential model?**</span>
* A. Agile
* B. Spiral
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Waterfall**</span>
* D. V-Model

> **ব্যাখ্যা:** সফটওয়্যার ডেভেলপমেন্ট লাইফ সাইকেল (SDLC)-এর **Waterfall Model**-কে **Linear Sequential Model** বলা হয়। কারণ এতে কাজের ধাপগুলো (Requirement Analysis -> Design -> Implementation -> Testing -> Deployment -> Maintenance) একটির পর একটি সরলরৈখিকভাবে নিচের দিকে এগোয় এবং একটি ধাপ শেষ না করে পরের ধাপে যাওয়া যায় না।
> **উদাহরণ:** সরকারি নীতিমালা বা ব্যাংকের নির্দিষ্ট ফিক্সড নিয়মের রিপোর্টিং সফটওয়্যার তৈরি, যেখানে শুরু থেকেই সব চাহিদা অপরিবর্তনীয় থাকে।
> **অন্যান্য অপশনের কাজ:**
> * **Agile:** ছোট ছোট চক্রে (Sprints) দ্রুত কাজ করে ও গ্রাহকের মতামত অনুযায়ী সহজে পরিবর্তন আনা যায়।
> * **Spiral:** ঝুঁকি বিশ্লেষণকে (Risk Analysis) প্রাধান্য দিয়ে বারবার চক্রাকারে বড় প্রজেক্ট তৈরি করে।
> * **V-Model:** Waterfall-এর বর্ধিত রূপ, যেখানে প্রতিটি ডেভেলপমেন্ট ধাপের বিপরীতে সমান্তরাল একটি টেস্টিং ধাপ থাকে।

<span style="color: #1D4ED8;">**Q55. Which of the following is a key principle of "Agile" project management?**</span>
* A. Detailed documentation is more important than working software
* B. Following a plan is more important than responding to change
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Iterative development and customer collaboration**</span>
* D. Contract negotiation is the primary goal

> **ব্যাখ্যা:** **Agile** প্রজেক্ট ম্যানেজমেন্টের মূল নীতিই হলো বড় প্রজেক্টকে ছোট ছোট ধাপে (**Iterative development**) ভাগ করে দ্রুত কার্যকর সফটওয়্যার তৈরি করা এবং পুরো সময়জুড়ে গ্রাহকের সাথে নিবিড় যোগাযোগ (**Customer collaboration**) বজায় রেখে প্রয়োজন অনুযায়ী পরিবর্তন গ্রহণ করা।
> **উদাহরণ:** ব্যাংকের নতুন মোবাইল অ্যাপ একসাথে ২ বছর পর লঞ্চ না করে প্রতি ২ সপ্তাহের Sprint-এ প্রথমে লগইন, তারপর ফান্ড ট্রান্সফার, এরপর বিল পেমেন্ট—এভাবে গ্রাহকের ফিডব্যাক নিয়ে তৈরি করা।
> **অন্যান্য অপশনের কাজ:**
> * Agile Manifesto অনুযায়ী বড় ডকুমেন্টেশনের চেয়ে **Working software**, কঠিন চুক্তি আলোচনার চেয়ে **Customer collaboration** এবং স্থির প্ল্যান আঁকড়ে থাকার চেয়ে **Responding to change**-কে বেশি গুরুত্ব দেওয়া হয়।

<span style="color: #1D4ED8;">**Q56. Source code translation and Program modularization are the activities of**</span>
* A. Reverse engineering
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Forward engineering**</span>
* C. Reengineering
* D. Testing

> **ব্যাখ্যা:** সফটওয়্যার ইঞ্জিনিয়ারিংয়ের প্রদত্ত প্রশ্ন ও উত্তরপত্র অনুযায়ী এখানে **Forward engineering** উত্তর ধরা হয়েছে—যেখানে ডিজাইন বা স্পেসিফিকেশন থেকে নতুন ও উন্নত **সোর্স কোড অনুবাদ (translation)** ও **মডিউলার প্রোগ্রাম** তৈরি করা হয়। *(নোট: Pressman-এর পাঠ্যবই অনুযায়ী পুরনো লিগ্যাসি কোডের **Source code translation** ও **Program modularization** মূলত **Reengineering / Code Restructuring** প্রক্রিয়ারও অন্তর্ভুক্ত, তবে সংশ্লিষ্ট MCQ প্রশ্নব্যাংকে এটি Forward engineering হিসেবে চিহ্নিত আছে।)*
> **অন্যান্য অপশনের কাজ:**
> * **Reverse engineering:** বিদ্যমান সোর্স কোড বা সফটওয়্যার বিশ্লেষণ করে তার মূল ডিজাইন, আর্কিটেকচার ও রিকোয়ারমেন্ট বের করা।
> * **Reengineering:** পুরনো (legacy) সিস্টেমকে বিশ্লেষণ, কোড পরিমার্জন ও আধুনিকায়ন করে নতুনভাবে গঠন করা।
> * **Testing:** সফটওয়্যারে ত্রুটি (bug) খুঁজে বের করা ও কাঙ্ক্ষিত মান যাচাই করা।

### Cloud Computing, AI/ML & Emerging Tech (3)

<span style="color: #1D4ED8;">**Q57. Which tool is used for version control?**</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Git**</span>
* B. Jenkins
* C. Docker
* D. Maven

> **ব্যাখ্যা:** **Git** হলো বিশ্বের সবচেয়ে জনপ্রিয় Distributed **Version Control System (VCS)**। এটি সফটওয়্যার কোডের প্রতিটি পরিবর্তনের ইতিহাস সংরক্ষণ করে, একাধিক ডেভেলপারকে একসাথে কাজ করতে সাহায্য করে এবং ভুল হলে সহজেই কোডের আগের অবস্থায় (commit) ফিরে যাওয়ার সুযোগ দেয়।
> **উদাহরণ:** ব্যাংকের মোবাইল অ্যাপে ১০ জন ডেভেলপার একসাথে কাজ করলে কে কোন ফাইল পরিবর্তন করেছে তা Git ট্র্যাক রাখে এবং কনফ্লিক্ট ছাড়া কোড একত্র (merge) করে।
> **অন্যান্য অপশনের কাজ:**
> * **Jenkins:** CI/CD অটোমেশন সার্ভার, যা কোড স্বয়ংক্রিয়ভাবে বিল্ড, টেস্ট ও ডিপ্লয় করে।
> * **Docker:** অ্যাপ্লিকেশনকে তার নির্ভরশীল লাইব্রেরিসহ হালকা **Container**-এ চালানোর প্ল্যাটফর্ম।
> * **Maven:** মূলত Java প্রজেক্টের বিল্ড অটোমেশন ও dependency management টুল।

<span style="color: #1D4ED8;">**Q58. What is "Cloud Storage"?**</span>
* A. Storing data on your local hard drive
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Storing data on the internet servers managed by a provider**</span>
* C. Storing data on a CD-ROM
* D. Printing data on paper

> **ব্যাখ্যা:** **Cloud Storage** বলতে বোঝায় নিজের কম্পিউটারের হার্ডডিস্কের পরিবর্তে কোনো ক্লাউড সেবা প্রদানকারী প্রতিষ্ঠানের (যেমন AWS, Google, Microsoft) **ইন্টারনেট-সংযুক্ত রিমোট সার্ভারে ডেটা সংরক্ষণ করা**। এর ফলে ইন্টারনেট সংযোগ থাকলে যেকোনো স্থান ও ডিভাইস থেকে নিরাপদে ডেটা অ্যাক্সেস ও ব্যাকআপ পাওয়া যায়।
> **উদাহরণ:** Google Drive, OneDrive, Dropbox বা প্রতিষ্ঠানের ডেটা AWS S3-তে সংরক্ষণ করা। *(অন্য অপশনগুলো স্থানীয় বা অফলাইন সংরক্ষণ পদ্ধতি।)*

<span style="color: #1D4ED8;">**Q59. Which neural network architecture is the foundation of most modern LLMs?**</span>
* A. Bayesian Network
* B. Convolutional Neural Network (CNN)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Transformer**</span>
* D. Auto encoder

> **ব্যাখ্যা:** আধুনিক অধিকাংশ Large Language Models (LLMs)—যেমন GPT, Gemini, Claude, LLaMA—এর মূল ভিত্তি হলো **Transformer** নিউরাল নেটওয়ার্ক আর্কিটেকচার (২০১৭ সালে গুগলের গবেষকদের প্রস্তাবিত)। এর মূল শক্তি হলো **Self-Attention mechanism**, যা পুরো বাক্যের শব্দগুলোর পারস্পরিক সম্পর্ক একসাথে সমান্তরালভাবে (parallel) বুঝতে পারে।
> **উদাহরণ:** ব্যাংকের কাস্টমার সাপোর্ট চ্যাটবট যখন গ্রাহকের দীর্ঘ প্রশ্ন পড়ে মুহূর্তেই প্রসঙ্গ বুঝে উত্তর দেয়, তখন তার পেছনে Transformer আর্কিটেকচার কাজ করে।
> **অন্যান্য অপশনের কাজ:**
> * **Bayesian Network:** সম্ভাব্যতাভিত্তিক গ্রাফিক্যাল মডেল, যা কারণ-ফলাফল সম্পর্ক বিশ্লেষণে ব্যবহৃত হয়।
> * **CNN (Convolutional Neural Network):** মূলত ছবি শনাক্তকরণ, ভিডিও ও কম্পিউটার ভিশনের কাজে বেশি ব্যবহৃত হয়।
> * **Autoencoder:** ডেটার মাত্রা কমানো (dimensionality reduction), নয়েজ দূর করা ও ফিচার শেখার জন্য ব্যবহৃত হয়।