# Software Security — Previous Questions (Topic-Wise with Bangla Explanations)

---

## Part 1: Web & Application Security Attacks & Defenses (SQLi, XSS, CSRF, WAF, LLM) (15)

<span style="color: #1D4ED8;">**Q1. The most effective primary defense against SQL injection is:**</span> *[1. Combined Bank (AP)-31.10.2026]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Parameterized queries**</span>
* B. Longer passwords
* C. Longer session timeouts
* D. Disabling cookies

> **ব্যাখ্যা:** **Parameterized Queries (Prepared Statements)** ব্যবহার করলে ইউজারের ইনপুট সরাসরি SQL কোড হিসেবে execute হয় না বরং ডেটা হিসেবে থাকে, যা SQL Injection প্রতিরোধের সবচেয়ে কার্যকর উপায়।

---

<span style="color: #1D4ED8;">**Q2. If data is stored in a SQL database, which attack is possible to hack the data?**</span> *[4. Senior Officer (IT)-25.07.2026]*
* A. Phishing Attack
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SQL Injection Attack**</span>
* C. DDoS Attack
* D. Man-in-the-Middle Attack

> **ব্যাখ্যা:** ইনপুট সঠিকভাবে স্যানিটাইজ না করলে আক্রমণকারী ইনপুট ফিল্ডে ক্ষতিকর SQL কোড ঢুকিয়ে (**SQL Injection**) ডেটাবেজ থেকে সংবেদনশীল তথ্য হাতিয়ে নিতে পারে।
> **অন্যান্য অপশনের কাজ:**
> * **Phishing Attack:** ভুয়া ইমেইল বা লিংকের মাধ্যমে ইউজারের কাছ থেকে লগইন তথ্য বা OTP হাতিয়ে নেওয়া।
> * **DDoS Attack:** বিপুল ট্রাফিক পাঠিয়ে সার্ভার অচল করে দেওয়া (Availability নষ্ট করে)।
> * **Man-in-the-Middle Attack:** দুই পক্ষের মধ্যকার নেটওয়ার্ক যোগাযোগের মাঝে আড়িপাতা বা ডেটা পরিবর্তন করা।

---

<span style="color: #1D4ED8;">**Q3. How can we prevent SQL injection Attack?**</span> *[23. AME(IT)- Sonali, Janata & RAKUB- 2020]*
* A. Show the database error to the users
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. User input validation**</span>
* C. Use the user input directly
* D. Do not remove potential malicious code

> **ব্যাখ্যা:** **Input validation** (ও Parameterized Queries) ব্যবহার করে ক্ষতিকর কোড ফিল্টার করলে SQL Injection প্রতিরোধ করা যায়। (ডেটাবেজ এরর ইউজারকে দেখানো নিরাপদ নয়)।

---

<span style="color: #1D4ED8;">**Q4. Which tool could be used for detecting vulnerability through SQL injection?**</span> *[26. Combined Bank (IT/ICT) - 2019 & 32. Sonali Bank AE - 2016]*
* A. nmap
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. metasploit**</span>
* C. bit defender
* D. UML

> **ব্যাখ্যা:** পেনিট্রেশন টেস্টিং ও এক্সপ্লয়টেশন ফ্রেমওয়ার্ক **Metasploit** দিয়ে SQL injection সহ বিভিন্ন সফটওয়্যার দুর্বলতা (vulnerability) শনাক্ত ও পরীক্ষা করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **nmap:** নেটওয়ার্ক ডিসকভারি এবং ওপেন পোর্ট/সার্ভিস স্ক্যান করার টুল।
> * **Bitdefender:** একটি জনপ্রিয় অ্যান্টিভাইরাস ও এন্ডপয়েন্ট সিকিউরিটি সফটওয়্যার।
> * **UML (Unified Modeling Language):** সফটওয়্যার আর্কিটেকচার ও ডিজাইন ভিজ্যুয়ালাইজ করার মডেলিং ল্যাঙ্গুয়েজ।

---

<span style="color: #1D4ED8;">**Q5. Between a client and a web server, which of the following is used to inspect the data sent from the client to the web server and block attacks such as SQL injection?**</span> *[16. SO (IT) - September’2021]*
* A. Cluster configuration
* B. Load balancing function
* C. SSL-VPN function
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. WAF**</span>

> **ব্যাখ্যা:** **WAF (Web Application Firewall)** HTTP/HTTPS ট্রাফিক পর্যবেক্ষণ করে **SQL Injection** ও **XSS**-এর মতো অ্যাপ্লিকেশন-লেয়ার আক্রমণ ব্লক করে।
> **অন্যান্য অপশনের কাজ:**
> * **Cluster configuration:** একাধিক সার্ভারকে একসাথে যুক্ত করে High Availability ও পারফরম্যান্স বাড়ানো।
> * **Load balancing function:** আসা ট্রাফিক একাধিক ব্যাকএন্ড সার্ভারে সমানভাবে বণ্টন করা।
> * **SSL-VPN function:** ব্রাউজার বা ক্লায়েন্ট থেকে এনক্রিপ্টেড রিমোট অ্যাক্সেস প্রদান করা।

---

<span style="color: #1D4ED8;">**Q6. Which attack tricks a browser into sending an authenticated request?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. XSS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. CSRF**</span>
* C. DDoS
* D. Brute force

> **ব্যাখ্যা:** **CSRF (Cross-Site Request Forgery)** আক্রমণে লগইন করা ইউজারের ব্রাউজারকে কৌশলে ব্যবহার করে তার অজান্তে ব্যাংক/সার্ভারে অননুমোদিত রিকোয়েস্ট পাঠানো হয় (প্রতিরোধ: CSRF Token ও SameSite Cookie)।
> **অন্যান্য অপশনের কাজ:**
> * **XSS (Cross-Site Scripting):** ওয়েবপেজে ক্ষতিকর JavaScript ঢুকিয়ে ইউজারের ব্রাউজারে রান করা (যেমন সেশন কুকি চুরি)।
> * **DDoS:** অসংখ্য কম্পিউটার (Botnet) দিয়ে সার্ভার ওভারলোড করা।
> * **Brute force:** সম্ভাব্য সব পাসওয়ার্ড কম্বিনেশন চেষ্টা করে লগইন ভাঙা।

---

<span style="color: #1D4ED8;">**Q7. Which is not a type of DNS attack?**</span> *[21. AE(IT)- Sonali, Janata & RAKUB- 2020 & 24. Officer(IT) - 2020]*
* A. Cache Poisoning Attack
* B. Denial of service Attack
* C. DNS spoofing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. CSRF Attack**</span>

> **ব্যাখ্যা:** **CSRF** একটি **ওয়েব অ্যাপ্লিকেশন** আক্রমণ, এটি DNS আক্রমণ নয়।
> **অন্যান্য অপশনের কাজ:**
> * **Cache Poisoning Attack:** DNS রিজলভারের ক্যাশে ভুয়া IP ঠিকানা ঢুকিয়ে ইউজারকে নকল সাইটে পাঠানো।
> * **Denial of Service (DoS) Attack:** DNS সার্ভারকে অতিরিক্ত কুয়েরি পাঠিয়ে অচল করা।
> * **DNS Spoofing:** DNS রেসপন্স নকল করে ইউজারকে ক্ষতিকর সার্ভারে রিডাইরেক্ট করা।

---

<span style="color: #1D4ED8;">**Q8. Which attack redirects users to a fake website?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. Phishing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Pharming**</span>
* C. Man-in-the-Middle (MitM)
* D. SQL Injection

> **ব্যাখ্যা:** **Pharming** আক্রমণে DNS বা hosts ফাইল পরিবর্তন করে ব্যবহারকারীকে আসল ওয়েবসাইটের বদলে স্বয়ংক্রিয়ভাবে ভুয়া ওয়েবসাইটে রিডাইরেক্ট করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Phishing:** ভুয়া ইমেইল বা মেসেজের লিংকে ক্লিক করিয়ে নকল সাইটে নিয়ে যাওয়া।
> * **Man-in-the-Middle (MitM):** যোগাযোগের মাঝপথে ডেটা আড়িপাতা বা পরিবর্তন করা।
> * **SQL Injection:** ইনপুটের মাধ্যমে ডেটাবেজে অননুমোদিত SQL কোড চালানো।

---

<span style="color: #1D4ED8;">**Q9. Which of the following describes a "Phishing" attack?**</span> *[8. Officer IT-2026]*
* A. Scanning ports to find open services
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Sending fraudulent emails to trick users into revealing credentials**</span>
* C. Overloading a server with traffic
* D. Intercepting Wi-Fi signals from a parking lot

> **ব্যাখ্যা:** প্রতারণামূলক ইমেইল বা মেসেজের মাধ্যমে ইউজারকে ফাঁদে ফেলে পাসওয়ার্ড/ওটিপি চুরি করাকে **Phishing** বলে।

---

<span style="color: #1D4ED8;">**Q10. Which of the following effectively mitigates "Social Engineering" attacks?**</span> *[8. Officer IT-2026]*
* A. Installing a stronger firewall
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Regular security awareness training for employees**</span>
* C. Increasing the complexity of database passwords
* D. Upgrading the server RAM

> **ব্যাখ্যা:** **Social Engineering** মানুষের মানসিক দুর্বলতাকে কাজে লাগায়, তাই নিয়মিত **Security Awareness Training** এটি প্রতিরোধের সবচেয়ে কার্যকর উপায়।

---

<span style="color: #1D4ED8;">**Q11. Which of the following is an attack that threatens the integrity of information?**</span> *[21. AE(IT)- Sonali, Janata & RAKUB- 2020 & 24. Officer(IT) - 2020]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Falsification of web pages**</span>
* B. Illegal copy of data stored in system
* C. DoS attack that creates system overload
* D. Wiretapping of communication contents

> **ব্যাখ্যা:** ওয়েবপেজ বিকৃত বা পরিবর্তন (**Falsification/Defacement**) করা সরাসরি তথ্যের **Integrity** লঙ্ঘন করে।
> **অন্যান্য অপশনের কাজ:**
> * **Illegal copy of data / Wiretapping:** ডেটার গোপনীয়তা বা **Confidentiality** নষ্ট করে।
> * **DoS attack:** সিস্টেমের প্রাপ্যতা বা **Availability** নষ্ট করে।

---

<span style="color: #1D4ED8;">**Q12. Which HTML attribute is used to hide characters of an input password?**</span> *[20. AP- September’2020]*
* A. href
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. type**</span>
* C. tyle
* D. src

> **ব্যাখ্যা:** `<input type="password">` ব্যবহার করলে পাসওয়ার্ড টাইপ করার সময় অক্ষরগুলো বিন্দু বা তারকা (`••••`) দিয়ে লুকানো থাকে।

---

<span style="color: #1D4ED8;">**Q13. Which of the following statements is true regarding Cookies?**</span> *[35. Janata Bank — AEO-(IT) - 2015]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. It is stored in web-client**</span>
* B. It is stored in server
* C. Each browsing time cookies become reset
* D. It is client-side program

> **ব্যাখ্যা:** **Cookie** ক্লায়েন্টের ব্রাউজারে সংরক্ষিত ছোট টেক্সট ডেটা (সেশন ম্যানেজমেন্টের জন্য ব্যবহৃত; সুরক্ষায় `HttpOnly`, `Secure` ও `SameSite` ফ্ল্যাগ ব্যবহৃত হয়)।

---

<span style="color: #1D4ED8;">**Q14. Which of the following is the primary purpose of a "Demilitarized Zone" (DMZ)?**</span> *[8. Officer IT-2026]*
* A. To store the core database
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. To host public-facing services (Web, Email) separate from the Internal LAN**</span>
* C. To connect the CEO's computer to the internet
* D. To test viruses safely

> **ব্যাখ্যা:** **DMZ** পাবলিক-ফেসিং ওয়েব/ইমেইল অ্যাপ্লিকেশনগুলোকে অভ্যন্তরীণ কোর ডেটাবেজ ও LAN থেকে আলাদা করে নিরাপত্তা স্তর তৈরি করে।
> **অন্যান্য অপশনের কাজ:**
> * **Core database:** অত্যন্ত সংবেদনশীল কোর ডেটাবেজ সবসময় সুরক্ষিত **Internal LAN**-এ রাখা হয়।
> * **Test viruses safely:** ম্যালওয়্যার বা ভাইরাস নিরাপদভাবে পরীক্ষা করার জন্য **Sandbox** বা বিচ্ছিন্ন ভার্চুয়াল মেশিন ব্যবহৃত হয়।

---

<span style="color: #1D4ED8;">**Q15. What is a major security risk when using LLMs with external tools?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Data normalization
* B. Model quantization
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Prompt injection**</span>
* D. Tokenization

> **ব্যাখ্যা:** **Prompt Injection** (OWASP LLM Top 10-এর প্রধান ঝুঁকি) হলো ক্ষতিকর ইনপুটের মাধ্যমে LLM-এর নির্দেশনা বদলে দিয়ে অননুমোদিত এক্সটার্নাল টুল কল বা সংবেদনশীল ডেটা ফাঁস করানো।
> **অন্যান্য অপশনের কাজ:**
> * **Data normalization:** ডেটাকে নির্দিষ্ট রেঞ্জ বা ফরম্যাটে সাজিয়ে তোলার প্রি-প্রসেসিং ধাপ।
> * **Model quantization:** মডেলের মেমোরি ও হিসাবের খরচ কমাতে ওজনগুলোর (weights) প্রিসিশন কমানো (যেমন FP32 থেকে INT8)।
> * **Tokenization:** ইনপুট টেক্সটকে ছোট অংশে (token) ভাগ করে মডেলকে বোঝার উপযোগী করা।

---

## Part 2: Authentication, Authorization, Passwords & Access Control (18)

<span style="color: #1D4ED8;">**Q16. A logged-in user with a "viewer" role receives HTTP 403 on an admin page. Which concept denied access?**</span> *[1. Combined Bank (AP)-31.10.2026]*
* A. Authentication
* B. Encryption
* C. Hashing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Authorization**</span>

> **ব্যাখ্যা:** **Authentication** যাচাই করে "আপনি কে" (HTTP 401), আর **Authorization** যাচাই করে "আপনার কী অনুমতি আছে" (**HTTP 403 Forbidden**)।
> **অন্যান্য অপশনের কাজ:**
> * **Authentication:** ইউজারের পরিচয় যাচাই করা (যেমন লগইন)।
> * **Encryption:** ডেটাকে গোপন কোডে রূপান্তর করা যা কেবল Key দিয়ে পড়া যায়।
> * **Hashing:** ডেটাকে নির্দিষ্ট দৈর্ঘ্যের একমুখী ফিক্সড-লেংথ মান (Digest)-এ রূপান্তর করা।

---

<span style="color: #1D4ED8;">**Q17. What is the principle of least privilege?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. Every user receives administrator access
* B. All services must run as root
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Users and processes receive only the permissions necessary for their tasks**</span>
* D. Passwords should never expire

> **ব্যাখ্যা:** **Least Privilege** নীতি অনুযায়ী প্রতিটি ব্যবহারকারী বা সফটওয়্যার প্রসেসকে তার কাজ করার জন্য ন্যূনতম প্রয়োজনীয় অনুমতিই দেওয়া হয়।

---

<span style="color: #1D4ED8;">**Q18. What is Two-Factor Authentication?**</span> *[5. Senior Officer (IT)-22.05.2026]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. A security process that requires two different methods of verification**</span>
* B. A method of creating two user accounts
* C. A technique used to store two copies of data
* D. A process of using two passwords only

> **ব্যাখ্যা:** **2FA (Two-Factor Authentication)** লগইনের সময় দুটি ভিন্ন ফ্যাক্টর (যেমন পাসওয়ার্ড + OTP/বায়োমেট্রিক) দিয়ে পরিচয় নিশ্চিত করে।

---

<span style="color: #1D4ED8;">**Q19. Which of the following is an example of "something you are" in authentication?**</span> *[3. Officer (IT)-27.07.2026]*
* A. Password
* B. Smart Card
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Fingerprint**</span>
* D. PIN

> **ব্যাখ্যা:** Authentication-এর ৩ ফ্যাক্টর: Something you know (Password/PIN), Something you have (Smart Card/Token), Something you are (**Fingerprint/Biometric**)।
> **অন্যান্য অপশনের কাজ:**
> * **Password / PIN:** "Something you know" (জ্ঞানের ফ্যাক্টর)।
> * **Smart Card:** "Something you have" (মালিকানার ফ্যাক্টর)।

---

<span style="color: #1D4ED8;">**Q20. Which technique is commonly used to protect stored passwords against offline guessing attacks?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. Store passwords in plaintext
* B. Use reversible encryption alone
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Use a unique salt and a password-hashing**</span>
* D. None

> **ব্যাখ্যা:** প্রতিটি পাসওয়ার্ডের সাথে ইউনিক **Salt** যোগ করে ওয়ান-ওয়ে হ্যাশ (`bcrypt`/`Argon2`/`SHA-256`) করলে Rainbow Table ও অফলাইন ক্র্যাকিং থেকে রক্ষা পাওয়া যায়।

---

<span style="color: #1D4ED8;">**Q21. What is the useful technique of Password security?**</span> *[4. Senior Officer (IT)-25.07.2026]*
* A. Storing passwords in a text file
* B. Encryption
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Salted Hash**</span>
* D. Plain text storage

> **ব্যাখ্যা:** ডেটাবেজে পাসওয়ার্ড সংরক্ষণের সবচেয়ে নিরাপদ পদ্ধতি হলো **Salted Hash**।

---

<span style="color: #1D4ED8;">**Q22. What is the best method to protect passwords when storing them in a database?**</span> *[5. Senior Officer (IT)-22.05.2026]*
* A. Store passwords as plain text
* B. Store passwords using encryption only
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Store passwords using salted hashing**</span>
* D. Store passwords in a text file

> **ব্যাখ্যা:** এনক্রিপশন ডিক্রিপ্ট করা যায়, কিন্তু **Salted Hashing** একমুখী হওয়ায় ডেটাবেজ ফাঁস হলেও আসল পাসওয়ার্ড বের করা যায় না।

---

<span style="color: #1D4ED8;">**Q23. User passwords in Linux are stored as —**</span> *[16. SO (IT) - September’2021]*
* <span>A. Direct text data</span>
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Encrypted using some sort of hashing function**</span>
* C. Encrypted using monoalphabetic cipher
* D. Encrypted using a homophonic substitution cipher

> <span style="color: #DC2626;">**Warning (Printed Key Error):**</span> মূল উত্তরপত্রে (A) ছাপা হলেও, প্রকৃতপক্ষে Linux-এ ইউজার পাসওয়ার্ড `/etc/shadow` ফাইলে **হ্যাশিং ফাংশন (Salted Hash) দিয়ে সংরক্ষিত** থাকে—সঠিক উত্তর **(B)**।

---

<span style="color: #1D4ED8;">**Q24. Which attack tries common passwords against many different accounts?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. SQL injection
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Password spraying**</span>
* C. XSS
* D. Replay attack

> **ব্যাখ্যা:** অ্যাকাউন্ট লকআউট এড়াতে অনেকগুলো ইউজার অ্যাকাউন্টে কয়েকটি কমন পাসওয়ার্ড (যেমন `Password123`) চেষ্টা করাকে **Password Spraying** বলে।
> **অন্যান্য অপশনের কাজ:**
> * **SQL injection:** ডেটাবেজে ক্ষতিকর SQL কুয়েরি চালানো।
> * **XSS:** ওয়েবপেজে ক্ষতিকর JavaScript রান করা।
> * **Replay attack:** নেটওয়ার্ক থেকে বৈধ ডেটা বা টোকেন ক্যাপচার করে পুনরায় পাঠিয়ে অননুমোদিত অ্যাক্সেস নেওয়া।

---

<span style="color: #1D4ED8;">**Q25. What describes a "Dictionary Attack"?**</span> *[8. Officer IT-2026]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Guessing passwords by trying every word in a pre-defined list**</span>
* B. Trying every possible combination of characters (Brute Force)
* C. Stealing the physical password notebook
* D. Asking the user for their password

> **ব্যাখ্যা:** পূর্বনির্ধারিত শব্দতালিকা (wordlist) ব্যবহার করে পাসওয়ার্ড অনুমানের চেষ্টাকে **Dictionary Attack** বলে।
> **অন্যান্য অপশনের কাজ:**
> * **Brute Force:** কোনো শব্দতালিকা ছাড়া বর্ণ-সংখ্যার সম্ভাব্য সব কম্বিনেশন চেষ্টা করে পাসওয়ার্ড বের করা।

---

<span style="color: #1D4ED8;">**Q26. Which command in Linux is used to change the permissions of a file?**</span> *[8. Officer IT-2026]*
* A. chown
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. chmod**</span>
* C. chgrp
* D. umask

> **ব্যাখ্যা:** `chmod` (Change Mode) দিয়ে ফাইলের Read/Write/Execute অনুমতি পরিবর্তন করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **chown:** ফাইলের মালিক (Owner) পরিবর্তন করা।
> * **chgrp:** ফাইলের গ্রুপ মালিকানা (Group) পরিবর্তন করা।
> * **umask:** নতুন তৈরি হওয়া ফাইল বা ডিরেক্টরির ডিফল্ট পারমিশন নির্ধারণ করা।

---

<span style="color: #1D4ED8;">**Q27. Which UNIX/Linux command is used to make all files and sub-directories in the directory "progs" executable by all users?**</span> *[16. SO (IT) - September’2021]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. `chmod -R a+x progs`**</span>
* B. `chmod -R 222 progs`
* C. `chmod -X a+x progs`
* D. `chmod -X 222 progs`

> **ব্যাখ্যা:** `-R` = Recursive (সব ফাইল ও সাব-ডিরেক্টরি), `a+x` = All users-এর জন্য Execute অনুমতি যোগ।
> **অন্যান্য অপশনের কাজ:**
> * **222:** এটি কেবল Write-only (`-w--w--w-`) পারমিশন দেয়, Execute নয়।
> * **-X:** `chmod`-এ রিকার্সিভ করার জন্য `-R` ব্যবহৃত হয়, `-X` নয়।

---

<span style="color: #1D4ED8;">**Q28. Which SQL command is used to give user permission to access a table?**</span> *[5. Senior Officer (IT)-22.05.2026]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. GRANT**</span>
* B. REVOKE
* C. COMMIT
* D. CREATE

> **ব্যাখ্যা:** ডেটাবেজে অ্যাক্সেস কন্ট্রোলের জন্য `GRANT` (DCL) দিয়ে অনুমতি দেওয়া হয়।
> **অন্যান্য অপশনের কাজ:**
> * **REVOKE:** পূর্বে দেওয়া অনুমতি প্রত্যাহার করা (DCL)।
> * **COMMIT:** ট্রানজ্যাকশনের পরিবর্তন স্থায়ীভাবে সেভ করা (TCL)।
> * **CREATE:** নতুন টেবিল বা ডেটাবেজ অবজেক্ট তৈরি করা (DDL)।

---

<span style="color: #1D4ED8;">**Q29. Which mechanism determines what an authenticated user is allowed to do?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Authentication
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Authorization**</span>
* C. Accounting
* D. Auditing

> **ব্যাখ্যা:** ইউজার লগইন করার পর (**Authentication**) সে কোন রিসোর্স বা অ্যাকশন ব্যবহারের অনুমতি পাবে তা নির্ধারণ করে **Authorization**।
> **অন্যান্য অপশনের কাজ:**
> * **Authentication:** ইউজারের পরিচয় যাচাই করা ("আপনি কে")।
> * **Accounting:** ইউজার কতটুকু রিসোর্স বা সময় ব্যবহার করল তার হিসাব রাখা (AAA মডেলের অংশ)।
> * **Auditing:** নিরাপত্তা ও কমপ্লায়েন্স যাচাইয়ের জন্য সিস্টেম লগ ও কার্যক্রম পর্যালোচনা করা।

---

<span style="color: #1D4ED8;">**Q30. Which mechanism protects against repeated password guessing?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Disable logging
* B. Use shared accounts
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Account lockout policy**</span>
* D. Disable MFA

> **ব্যাখ্যা:** **Account Lockout Policy** নির্দিষ্ট সংখ্যক (যেমন ৩-৫ বার) ভুল পাসওয়ার্ড দেওয়ার পর অ্যাকাউন্ট সাময়িকভাবে লক করে **Brute-force** ও **Dictionary Attack** প্রতিরোধ করে।

---

<span style="color: #1D4ED8;">**Q31. Which technique protects password hashes against rainbow-table attacks?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Plain-text storage
* B. Reversible encryption
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Salted hashing**</span>
* D. Base64 encoding

> **ব্যাখ্যা:** প্রতিটি পাসওয়ার্ডের সাথে র‍্যান্ডম **Salt** যোগ করে হ্যাশ করলে পূর্ব-গণনাকৃত (precomputed) **Rainbow Table** দিয়ে পাসওয়ার্ড ক্র্যাক করা সম্ভব হয় না।
> **অন্যান্য অপশনের কাজ:**
> * **Reversible encryption:** সঠিক Key থাকলে মূল ডেটা ডিক্রিপ্ট করা যায়, যা পাসওয়ার্ড স্টোরেজের জন্য আদর্শ নয়।
> * **Base64 encoding:** এটি কেবল ডেটা এনকোডিং (কোনো এনক্রিপশন বা নিরাপত্তা নয়), সহজেই ডিকোড করা যায়।

---

<span style="color: #1D4ED8;">**Q32. Which Linux command modifies file permissions?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. chown
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. chmod**</span>
* C. passwd
* D. grep

> **ব্যাখ্যা:** `chmod` (Change Mode) কমান্ড দিয়ে Linux-এ ফাইল ও ডিরেক্টরির Read/Write/Execute পারমিশন পরিবর্তন করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **chown:** ফাইলের মালিক (Owner) ও গ্রুপ পরিবর্তন করা।
> * **passwd:** ইউজারের পাসওয়ার্ড পরিবর্তন করা।
> * **grep:** ফাইলের ভেতর নির্দিষ্ট টেক্সট বা প্যাটার্ন খোঁজা।

---

<span style="color: #1D4ED8;">**Q33. What permissions does chmod 640 assign?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Owner rwx, group r, others none
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Owner rw, group r, others none**</span>
* C. Owner r, group rw, others r
* D. Owner rwx, group rw, others rw

> **ব্যাখ্যা:** অক্টাল পারমিশনে **Read (r)=4, Write (w)=2, Execute (x)=1**। তাই **6** (`4+2`) = Owner `rw-`, **4** = Group `r--`, **0** = Others `---` (অর্থাৎ `-rw-r-----`)।

---

## Part 3: Malware, Backdoors, Rootkits & Software Vulnerabilities (15)

<span style="color: #1D4ED8;">**Q34. Which one is the part of software vulnerability?**</span> *[19. Officer (IT) - 2020 & 24. Officer(IT) - 2020]*
* A. Lack of users knowledge
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Hidden bugs**</span>
* C. Radiation of Transmission line
* D. Passing internal information by employees

> **ব্যাখ্যা:** সফটওয়্যারের কোডে লুকানো ত্রুটি বা **Hidden bugs** নিরাপত্তার দুর্বলতা (**Software Vulnerability**) তৈরি করে।

---

<span style="color: #1D4ED8;">**Q35. What is a Bug?**</span> *[5. Senior Officer (IT)-22.05.2026]*
* A. A type of computer hardware
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. An error or defect in a software program**</span>
* C. A computer virus only
* D. A programming language

> **ব্যাখ্যা:** প্রোগ্রামের ভুল বা ত্রুটিকে **Bug** বলে, যা অনেক সময় নিরাপত্তা দুর্বলতায় রূপ নেয়।

---

<span style="color: #1D4ED8;">**Q36. Which of the following is not a malware?**</span> *[29. Combined Bank — Senior Officer (IT/ICT) - 31-11-2018]*
* A. Virus
* B. Worm
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Bug**</span>
* D. Trojan horse

> **ব্যাখ্যা:** Virus, Worm ও Trojan horse ক্ষতিকর **Malware**; কিন্তু **Bug** হলো সফটওয়্যারের কোডিং ত্রুটি।
> **অন্যান্য অপশনের কাজ:**
> * **Virus:** বৈধ ফাইলের সাথে যুক্ত হয়ে ছড়ায় এবং রান করলে ক্ষতি করে।
> * **Worm:** কোনো হোস্ট ফাইল ছাড়াই নেটওয়ার্কের মাধ্যমে নিজে নিজে (self-replicating) ছড়িয়ে পড়ে।
> * **Trojan horse:** বৈধ সফটওয়্যারের ছদ্মবেশে সিস্টেমে ঢোকে, কিন্তু নিজে কপি তৈরি করে না।

---

<span style="color: #1D4ED8;">**Q37. Software that downloaded from internet and installed, which is malicious, is called -**</span> *[12. BCC-AP - 2023]*
<span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**Answer: Malware (or Malicious Software)**</span>

> **ব্যাখ্যা:** ব্যবহারকারীর ক্ষতি করার উদ্দেশ্যে তৈরি সফটওয়্যারই **Malware**।

---

<span style="color: #1D4ED8;">**Q38. In computer systems, what is Trojan Horse?**</span> *[19. Officer (IT) - 2020]*
* A. Virus
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Malware**</span>
* C. Worm
* D. Spyware

> **ব্যাখ্যা:** **Trojan Horse** বৈধ সফটওয়্যারের ছদ্মবেশে সিস্টেমে প্রবেশ করা একটি ক্ষতিকর **Malware** (এটি ভাইরাসের মতো নিজে কপি তৈরি করে না)।
> **অন্যান্য অপশনের কাজ:**
> * **Virus:** ফাইলকে সংক্রমিত করে নিজের কপি তৈরি করা ম্যালওয়্যার।
> * **Worm:** নেটওয়ার্ক দিয়ে স্বয়ংক্রিয়ভাবে ছড়ানো ম্যালওয়্যার।
> * **Spyware:** ব্যবহারকারীর অজান্তে তার কার্যক্রম ও তথ্য গোপনে সংগ্রহ করা ম্যালওয়্যার।

---

<span style="color: #1D4ED8;">**Q39. Trojan can be introduced through?**</span> *[28. Combined Bank — AME - 30-11-2018]*
* A. Internet browsing
* B. Database accessing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. emails**</span>
* D. troubleshooting

> **ব্যাখ্যা:** ফিশিং **Email** বা ভুয়া অ্যাটাচমেন্টের মাধ্যমে সাধারণত ট্রোজান ছড়ায়।

---

<span style="color: #1D4ED8;">**Q40. ......... A means of regaining access to a compromised system by installing software or configuring existing software to enable remote access under attacker-defined conditions.**</span> *[20. AP- September’2020]*
* A. Spyware
* B. Ransomware
* C. Cross-site Scripting
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Backdoor**</span>

> **ব্যাখ্যা:** স্বাভাবিক প্রমাণীকরণ (authentication) এড়িয়ে পরে আবার দূর থেকে সিস্টেমে ঢোকার গোপন পথকে **Backdoor** বলে।
> **অন্যান্য অপশনের কাজ:**
> * **Spyware:** গোপনে ইউজারের তথ্য ও কীস্ট্রোক চুরি করা।
> * **Ransomware:** ইউজারের ফাইল এনক্রিপ্ট করে মুক্তিপণ দাবি করা।
> * **Cross-site Scripting (XSS):** ওয়েবসাইটে ক্ষতিকর স্ক্রিপ্ট ইনজেক্ট করা।

---

<span style="color: #1D4ED8;">**Q41. Which of the following is a package of unauthorized programs and tools that has functions to create a back door in a server and hide the trace of entry into the server?**</span> *[21. AE(IT)- Sonali, Janata & RAKUB- 2020 & 24. Officer(IT) - 2020]*
* A. RFID
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Rootkit**</span>
* C. TKIP
* D. web beacon

> **ব্যাখ্যা:** **Rootkit** হলো এমন একটি টুলকিট যা সার্ভারে গোপন ব্যাকডোর তৈরি করে এবং নিজের অস্তিত্ব ও অনুপ্রবেশের চিহ্ন লুকিয়ে রাখে।
> **অন্যান্য অপশনের কাজ:**
> * **RFID:** রেডিও ওয়েভের মাধ্যমে বস্তু বা কার্ড শনাক্তকরণের প্রযুক্তি।
> * **TKIP:** Wi-Fi (WPA) নিরাপত্তায় ব্যবহৃত পুরোনো এনক্রিপশন প্রোটোকল।
> * **Web beacon:** ইমেইল বা ওয়েবপেজে ইউজারের ভিজিট ট্র্যাক করার ক্ষুদ্র স্বচ্ছ ইমেজ (Tracking pixel)।

---

<span style="color: #1D4ED8;">**Q42. Viruses that take up residence in the computer's memory and making hard to detect is called-**</span> *[19. Officer (IT) - 2020 & 24. Officer(IT) - 2020]*
* A. Cluster Virus
* B. Self-Encrypting Virus
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Stealth Virus**</span>
* D. Macro Virus

> **ব্যাখ্যা:** **Stealth Virus** অ্যান্টিভাইরাস স্ক্যানকে ফাঁকি দিয়ে মেমোরিতে লুকিয়ে থাকে।
> **অন্যান্য অপশনের কাজ:**
> * **Cluster Virus:** সিস্টেমের ডিরেক্টরি এন্ট্রি পরিবর্তন করে প্রোগ্রাম চালু করলেই নিজে রান হয়।
> * **Self-Encrypting Virus:** শনাক্তকরণ এড়াতে নিজের কোড এনক্রিপ্ট করে রাখে।
> * **Macro Virus:** Word বা Excel-এর মতো ডকুমেন্টের ম্যাক্রো ফিচারের মাধ্যমে ছড়ায়।

---

<span style="color: #1D4ED8;">**Q43. An unsolicited e-mail message sent to many recipients at once is a ____**</span> *[11. Officer IT - OCT’2024]*
* A. worm
* B. virus
* C. threat
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. spam**</span>

> **ব্যাখ্যা:** অনাকাঙ্ক্ষিতভাবে একসাথে অসংখ্য মানুষকে পাঠানো বাল্ক ইমেইলকে **Spam** বলে।
> **অন্যান্য অপশনের কাজ:**
> * **Worm / Virus:** স্বয়ংক্রিয় বা ফাইল-নির্ভর ক্ষতিকর প্রোগ্রাম (ম্যালওয়্যার)।
> * **Threat:** সিস্টেমের ক্ষতি করতে পারে এমন সম্ভাব্য যেকোনো বিপদ।

---

<span style="color: #1D4ED8;">**Q44. Elaboration of VIRUS is —**</span> *[36. Sonali Bank — Senior Officer (IT) - 2013]*
* A. Versatile Information Research Under Seize
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Vital Information Resource Under Seize.**</span>
* C. Volume of information Resource under Seize
* D. Video Information Resource Under Seize

> **ব্যাখ্যা:** কম্পিউটার সিকিউরিটিতে **VIRUS**-এর প্রচলিত পূর্ণরূপ **Vital Information Resource Under Seize**।

---

<span style="color: #1D4ED8;">**Q45. Which phase of Incident Response removes malware from infected systems?**</span> *[3. Officer (IT)-27.07.2026]*
* A. Preparation
* B. Containment
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Eradication**</span>
* D. Recovery

> **ব্যাখ্যা:** Incident Response-এর **Eradication** ধাপে সিস্টেম থেকে ম্যালওয়্যার ও মূল কারণ সম্পূর্ণ নির্মূল করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Preparation:** ঘটনার আগেই নীতিমালা, ব্যাকআপ ও টুলস প্রস্তুত রাখা।
> * **Containment:** সংক্রমণ যেন অন্য সিস্টেমে ছড়াতে না পারে সেজন্য আক্রান্ত অংশ আলাদা (Isolate) করা।
> * **Recovery:** পরিষ্কারকৃত সিস্টেম ও ডেটা ব্যাকআপ থেকে পুনরায় চালু করা।

---

<span style="color: #1D4ED8;">**Q46. Which of the following is the most secure practice for protecting a computer system?**</span> *[3. Officer (IT)-27.07.2026]*
* A. Share passwords with colleagues.
* B. Disable antivirus software.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Regularly update the operating system.**</span>
* D. Use the same password for every account.

> **ব্যাখ্যা:** নিয়মিত **OS ও সফটওয়্যার আপডেট (Patching)** করলে পরিচিত নিরাপত্তা দুর্বলতাগুলো বন্ধ হয়।

---

<span style="color: #1D4ED8;">**Q47. Which of the following is the best practice before installing new software on a bank computer?**</span> *[3. Officer (IT)-27.07.2026]*
* A. Disable the firewall permanently.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Verify that the software is from a trusted source.**</span>
* C. Turn off the antivirus permanently.
* D. Remove all existing software.

> **ব্যাখ্যা:** যেকোনো নতুন সফটওয়্যার ইনস্টলের আগে তা **Trusted Source** (ডিজিটাল সিগনেচার/অফিশিয়াল সোর্স) থেকে এসেছে কি না যাচাই করা আবশ্যক।

---

<span style="color: #1D4ED8;">**Q48. Which malware encrypts files and demands payment?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Spyware
* B. Adware
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Ransomware**</span>
* D. Rootkit

> **ব্যাখ্যা:** **Ransomware** ভিকটিমের ফাইল বা সিস্টেম এনক্রিপ্ট করে অচল করে দেয় এবং ডিক্রিপশন কী-এর বিনিময়ে মুক্তিপণ (Ransom) দাবি করে।
> **অন্যান্য অপশনের কাজ:**
> * **Spyware:** গোপনে ইউজারের তথ্য ও ব্রাউজিং অভ্যাস চুরি করা।
> * **Adware:** ব্যবহারকারীর সম্মতি ছাড়া অনাকাঙ্ক্ষিত বিজ্ঞাপন প্রদর্শন করা।
> * **Rootkit:** সিস্টেমে গোপন ব্যাকডোর তৈরি করে নিজের উপস্থিতি লুকিয়ে রাখা।

---

## Part 4: CIA Triad, Secure Coding, Exception Handling & Fail-Safe Architecture (12)

<span style="color: #1D4ED8;">**Q49. Which of the following best describes the CIA Triad in information security?**</span> *[3. Officer (IT)-27.07.2026 & 20. AP - 2020]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Confidentiality, Integrity, Availability**</span>
* B. Confidentiality, Internet, Authentication
* C. Communication, Integrity, Access
* D. Cryptography, Identification, Authorization

> **ব্যাখ্যা:** তথ্য ও সফটওয়্যার নিরাপত্তার তিনটি মূল স্তম্ভ হলো **Confidentiality** (গোপনীয়তা), **Integrity** (অখণ্ডতা), এবং **Availability** (প্রাপ্যতা)।
> **অন্যান্য অপশনের কাজ:**
> * **Identification / Authentication / Authorization:** এগুলো অ্যাক্সেস কন্ট্রোল (AAA) মডেলের অংশ, মূল CIA Triad নয়।

---

<span style="color: #1D4ED8;">**Q50. In the CIA Triad, what does "A" stand for?**</span> *[5. Senior Officer (IT)-22.05.2026]*
* A. Authentication
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Availability**</span>
* C. Authorization
* D. Access Control

> **ব্যাখ্যা:** CIA Triad-এ **A** = **Availability**।

---

<span style="color: #1D4ED8;">**Q51. Which of the following principle would be broken if a computer was no longer accessible?**</span> *[11. Officer IT - OCT’2024]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Availability**</span>
* B. Access control
* C. Confidentiality
* D. All of the above

> **ব্যাখ্যা:** সিস্টেম বা সফটওয়্যার অনুপলব্ধ হলে **Availability** নীতি ভঙ্গ হয়।
> **অন্যান্য অপশনের কাজ:**
> * **Access control:** কে কোন রিসোর্স ব্যবহার করতে পারবে তা নিয়ন্ত্রণ করা।
> * **Confidentiality:** তথ্য যেন অননুমোদিত ব্যক্তি দেখতে না পায় তা নিশ্চিত করা।

---

<span style="color: #1D4ED8;">**Q52. Which concept ensures that a sender cannot deny having sent a message?**</span> *[8. Officer IT-2026]*
* A. Confidentiality
* B. Integrity
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Non-repudiation**</span>
* D. Availability

> **ব্যাখ্যা:** **Non-repudiation** (Digital Signature ও অডিট লগিং দ্বারা নিশ্চিত) প্রমাণ করে প্রেরক মেসেজ বা ট্রানজ্যাকশন পাঠিয়েছেন—তিনি পরে অস্বীকার করতে পারেন না।
> **অন্যান্য অপশনের কাজ:**
> * **Confidentiality:** ডেটার গোপনীয়তা রক্ষা (Encryption দ্বারা নিশ্চিত)।
> * **Integrity:** ডেটা পথে পরিবর্তিত হয়নি তা নিশ্চিত করা (Hash/MAC দ্বারা নিশ্চিত)।
> * **Availability:** প্রয়োজনের সময় সিস্টেম সচল থাকা।

---

<span style="color: #1D4ED8;">**Q53. Which of the following describes investigating moral conduct concerning the digital media landscape?**</span> *[11. Officer IT - OCT’2024]*
* A. Cyber law
* B. Cyber safety
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Cyber ethics**</span>
* D. Cyber security

> **ব্যাখ্যা:** ডিজিটাল মাধ্যমে নৈতিক আচরণ ও করণীয়-বর্জনীয় নিয়ে আলোচনা করে **Cyber Ethics**।
> **অন্যান্য অপশনের কাজ:**
> * **Cyber law:** ডিজিটাল অপরাধ ও ইন্টারনেট সংক্রান্ত রাষ্ট্রীয় আইন-কানুন।
> * **Cyber safety:** অনলাইনে নিরাপদ থাকার ব্যক্তিগত অভ্যাস ও সতর্কতা।
> * **Cyber security:** সিস্টেম, নেটওয়ার্ক ও ডেটা রক্ষার প্রযুক্তিগত সুরক্ষা ব্যবস্থা।

---

<span style="color: #1D4ED8;">**Q54. What are computer crimes that are organized around the Internet called?**</span> *[5. Senior Officer (IT)-22.05.2026]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Cyber Crimes**</span>
* B. Computer Hardware Crimes
* C. Software Errors
* D. Network Maintenance

> **ব্যাখ্যা:** ইন্টারনেট ও কম্পিউটার সিস্টেম ব্যবহার করে সংঘটিত অপরাধকে **Cyber Crime** বলে।

---

<span style="color: #1D4ED8;">**Q55. Which of the following does NOT achieve encapsulation? / Which variable violates the principle of encapsulation?**</span> *[10. BB AD (ICT) - Feb’2025 & 12. BCC-AP - 2023]*
* A. Using private access specifier
* B. Using classes in object-oriented programming
* C. Using getter and setter methods
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Using global variables**</span>

> **ব্যাখ্যা:** নিরাপদ সফটওয়্যার ডিজাইনে **Global variable** যেকোনো স্থান থেকে পরিবর্তন করা যায় বলে এটি Data Hiding বা **Encapsulation** নীতি ভঙ্গ করে।
> **অন্যান্য অপশনের কাজ:**
> * **Private access specifier / Classes / Getter-Setter:** এগুলো ডেটাকে ক্লাসের ভেতরে সুরক্ষিত রেখে নিয়ন্ত্রিতভাবে অ্যাক্সেস দেয় (Encapsulation নিশ্চিত করে)।

---

<span style="color: #1D4ED8;">**Q56. The statements that allow you to define a block of code to be tested for exceptions while it is being executed is called ___**</span> *[12. BCC-AP - 2023]*
<span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**Answer: Try-catch**</span>

> **ব্যাখ্যা:** রানটাইম এরর নিরাপদভাবে সামাল দিতে **Try-catch** ব্লক ব্যবহার করা হয়।

---

<span style="color: #1D4ED8;">**Q57. Why do we need to handle exceptions?**</span> *[29. Combined Bank — Senior Officer (IT/ICT) - 31-11-2018]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. To prevent abnormal termination of program**</span>
* B. To encourage exception prone program
* C. To avoid syntax errors
* D. To save memory

> **ব্যাখ্যা:** Exception handling প্রোগ্রামের হঠাৎ ক্র্যাশ (abnormal termination) ও স্ট্যাক-ট্রেস তথ্য ফাঁস হওয়া ঠেকায়।

---

<span style="color: #1D4ED8;">**Q58. Which of the following is an example of a fail-safe concept for improving the security and reliability of an information system?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. Even when the user performs an incorrect operation, a problem does not occur in the system.
* B. Even when there is a partial system fault, the required functions of the overall system are maintained.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. When a device configuring the system fails, damage can be minimized by enabling the system to stop safely.**</span>
* D. When a system failure occurs, processing is continued by switching to a standby system.

> **ব্যাখ্যা:** **Fail-safe** সিস্টেম ত্রুটি দেখা দিলে ক্ষতি বা অননুমোদিত অ্যাক্সেস ঠেকাতে সিস্টেমকে নিরাপদ অবস্থায় (safe state) বন্ধ করে দেয়।
> **অন্যান্য অপশনের কাজ:**
> * **অপশন A (Fool-proof):** ইউজার ভুল অপারেশন করলেও সিস্টেমে যেন সমস্যা না হয় (যেমন ইনপুট ভ্যালিডেশন বা কনফার্মেশন পপ-আপ)।
> * **অপশন B (Fail-soft):** আংশিক ত্রুটি হলেও পারফরম্যান্স কিছুটা কমিয়ে মূল কার্যক্রম চালু রাখা।
> * **অপশন D (Fail-over):** মূল সিস্টেম বিকল হলে স্বয়ংক্রিয়ভাবে স্ট্যান্ডবাই সিস্টেমে সুইচ করা।

---

<span style="color: #1D4ED8;">**Q59. Which of the following describes a fail-over system?**</span> *[9. Senior Officer IT - Octber’2025]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. When a device fails, the system automatically switches to another standby system.**</span>
* B. The system can detect and correct single-bit memory errors.
* C. The system can perform rollback recovery after transaction failure
* D. The system stops safely to avoid further damage.

> **ব্যাখ্যা:** **Fail-over** সিস্টেমে মূল সার্ভার/ডিভাইস বিকল হলে স্বয়ংক্রিয়ভাবে স্ট্যান্ডবাই সিস্টেম দায়িত্ব নিয়ে নেয় (High Availability)।
> **অন্যান্য অপশনের কাজ:**
> * **Single-bit memory error correction:** এটি **ECC (Error-Correcting Code)** মেমোরির কাজ।
> * **Rollback recovery:** এটি ডেটাবেজ **ACID (Atomicity)** প্রোপার্টির কাজ।
> * **Stops safely:** এটি **Fail-safe** ডিজাইনের বৈশিষ্ট্য।

---

<span style="color: #1D4ED8;">**Q60. What does the CIA Triad stand for in cybersecurity?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Control, Intelligence, Authentication
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Confidentiality, Integrity, Availability**</span>
* C. Cryptography, Inspection, Authorization
* D. Compliance, Identity, Auditing

> **ব্যাখ্যা:** সাইবার ও সফটওয়্যার নিরাপত্তার তিনটি মৌলিক স্তম্ভ হলো **Confidentiality** (গোপনীয়তা), **Integrity** (অখণ্ডতা), এবং **Availability** (প্রাপ্যতা)।

---

## Part 5: Secure Storage, Backups, Cloud Security & Incident Response (9)

<span style="color: #1D4ED8;">**Q61. Which type of backup can preserve a point-in-time view of a system or data?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. Differential Backup
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Snapshot**</span>
* C. Incremental Backup
* D. Full Backup

> **ব্যাখ্যা:** **Snapshot** কোনো নির্দিষ্ট মুহূর্তে (Point-in-time) সিস্টেম বা ভার্চুয়াল মেশিনের সম্পূর্ণ অবস্থার একটি কপি সংরক্ষণ করে, যা Ransomware বা ভুল আপডেটের পর দ্রুত রোলব্যাকে কাজে লাগে।
> **অন্যান্য অপশনের কাজ:**
> * **Full Backup:** সব ফাইলের সম্পূর্ণ কপি তৈরি করা।
> * **Incremental Backup:** শেষ যেকোনো ব্যাকআপের পর শুধু পরিবর্তিত ফাইলগুলো নেওয়া (দ্রুত ব্যাকআপ, রিস্টোর সময় বেশি)।
> * **Differential Backup:** শেষ Full ব্যাকআপের পর থেকে সব পরিবর্তিত ফাইল নেওয়া।

---

<span style="color: #1D4ED8;">**Q62. Among different types of backup methods, which of the following is incremental backup?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. All files are backed up regardless of update information, and that information is left unchanged
* B. All files are backed up regardless of update information, and that information is reset
* C. Only files marked as updated are backed up, and the update information is left unchanged
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Only files marked as updated are backed up, and the update information is reset.**</span>

> **ব্যাখ্যা:** **Incremental Backup**-এ কেবল শেষ ব্যাকআপের পর পরিবর্তিত ফাইলগুলো ব্যাকআপ নেওয়া হয় এবং archive bit রিসেট করা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **অপশন B:** সব ফাইল ব্যাকআপ ও bit রিসেট = **Full Backup**।
> * **অপশন C:** শুধু পরিবর্তিত ফাইল কিন্তু bit অপরিবর্তিত = **Differential Backup**।

---

<span style="color: #1D4ED8;">**Q63. Which of the following is the appropriate description of a hot site in a backup configuration?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. A shared site prepared for loading backup data and programs after failure
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. A standby site updated in real time via network, allowing immediate resumption**</span>
* C. A spare site prepared beforehand where hardware and backups are loaded manually
* D. A spare site with hardware only, backups restored when failure occurs

> **ব্যাখ্যা:** **Hot Site** হলো হার্ডওয়্যার, সফটওয়্যার ও রিয়েল-টাইম ডেটা সিংকসহ সম্পূর্ণ প্রস্তুত ব্যাকআপ সাইট, যা দুর্যোগের পর তাৎক্ষণিক চালু করা যায়।
> **অন্যান্য অপশনের কাজ:**
> * **Cold Site (অপশন C-এর কাছাকাছি):** শুধু ফাঁকা জায়গা, পাওয়ার ও এসি থাকে; দুর্যোগের পর হার্ডওয়্যার ও ডেটা আনতে হয়।
> * **Warm Site (অপশন D):** হার্ডওয়্যার ও নেটওয়ার্ক আগে থেকেই থাকে, শুধু ব্যাকআপ ডেটা রিস্টোর করতে হয়।

---

<span style="color: #1D4ED8;">**Q64. A computer operator in an organization has accidentally deleted an important document. How can the document be recovered?**</span> *[5. Senior Officer (IT)-22.05.2026]*
* A. By formatting the hard disk
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. By restoring from the Recycle Bin or backup copy**</span>
* C. By installing a new operating system
* D. By deleting temporary files

> **ব্যাখ্যা:** ভুলবশত ডিলিট হওয়া ফাইল **Recycle Bin** অথবা নিরাপদ **Backup Copy** থেকে পুনরুদ্ধার করা যায়।

---

<span style="color: #1D4ED8;">**Q65. The Bangladesh Bank robbery, also known as the Bangladesh bank cyber heist, was a theft that took place in February 2016. The governor of the central bank engaged ____ to lead the security incident response, vulnerability assessment and remediation.**</span> *[21. AE(IT)- Sonali, Janata & RAKUB- 2020 & 24. Officer(IT) - 2020]*
* A. Fortinet Cyber Security
* B. Zacco Cyber security Research Lab
* C. Palo Alto Networks
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. World Informatix Cyber Security**</span>

> **ব্যাখ্যা:** ২০১৬ সালের বাংলাদেশ ব্যাংক সাইবার হ্যাকিং ঘটনার ফরেনসিক ও ইনসিডেন্ট রেসপন্সের জন্য **World Informatix Cyber Security**-কে নিয়োগ দেওয়া হয়েছিল।

---

<span style="color: #1D4ED8;">**Q66. The main threat of Cloud based provisioning is:**</span> *[30. ICB (AP) - 2017 & 32. Sonali Bank AE - 2016]*
* A. Cost
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Security**</span>
* C. Virtualization
* D. All of the above

> **ব্যাখ্যা:** ক্লাউড কম্পিউটিং ও প্রোভিশনিংয়ের ক্ষেত্রে সবচেয়ে বড় উদ্বেগ ও ঝুঁকি হলো ডেটা ও অ্যাপ্লিকেশনের **Security**।

---

<span style="color: #1D4ED8;">**Q67. Blockchain is best described as:**</span> *[3. Officer (IT)-27.07.2026]*
* A. A centralized database controlled by one organization
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. A distributed and tamper-resistant digital ledger**</span>
* C. A computer virus
* D. A web browser technology

> **ব্যাখ্যা:** **Blockchain** ক্রিপ্টোগ্রাফিক হ্যাশের মাধ্যমে যুক্ত একটি বিকেন্দ্রীকৃত ও **Tamper-resistant** (অপরিবর্তনযোগ্য) ডিজিটাল লেজার।

---

<span style="color: #1D4ED8;">**Q68. Which document records IT incidents and their resolutions?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Purchase requisition
* B. User manual
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Incident register**</span>
* D. Attendance sheet

> **ব্যাখ্যা:** **Incident Register** (বা Incident Log) হলো এমন একটি আনুষ্ঠানিক নথি যেখানে সব IT ও নিরাপত্তা সংক্রান্ত ঘটনা (Incident), তার প্রভাব এবং সমাধানের বিবরণ লিপিবদ্ধ রাখা হয়।

---

<span style="color: #1D4ED8;">**Q69. Which disaster recovery site is ready to operate with minimal delay?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Cold site
* B. Empty site
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Hot site**</span>
* D. Storage-only site

> **ব্যাখ্যা:** **Hot Site** হলো হার্ডওয়্যার, সফটওয়্যার ও রিয়েল-টাইম ডেটাসহ সম্পূর্ণ প্রস্তুত ডুপ্লিকেট সাইট, যা দুর্যোগের পর ন্যূনতম সময়ে (minimal delay) চালু করা যায়।
> **অন্যান্য অপশনের কাজ:**
> * **Cold site:** শুধু ফাঁকা জায়গা, পাওয়ার ও কুলিং থাকে; হার্ডওয়্যার ও ডেটা পরে সেটআপ করতে হয়।

---

## Quick Exam Revision Summary (একনজরে সব Software Security Concept & Real Scenarios)

---

### 1. Web & Application Vulnerabilities (OWASP Core Attacks & Defenses)
| Attack / Defense | Mechanism & Prevention | Real-Life Banking Scenario |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**SQL Injection (SQLi)**</span> | ইনপুট ফিল্ডে SQL কোড ঢুকিয়ে ডেটাবেজ হ্যাক করা। **প্রতিরোধ:** **Parameterized Queries (Prepared Statements)** + Input Validation + **WAF**। | লগইন বক্সে `' OR '1'='1` দিয়ে ঢোকার চেষ্টা ব্লক করতে Java `PreparedStatement` ব্যবহার করা। |
| <span style="color: #1D4ED8;">**CSRF (Cross-Site Request Forgery)**</span> | লগইন করা ইউজারের ব্রাউজারকে কৌশলে দিয়ে অননুমোদিত রিকোয়েস্ট পাঠানো। **প্রতিরোধ:** **CSRF Token** + `SameSite` Cookie। | ব্যাংক পোর্টালে লগইন থাকা অবস্থায় অন্য ট্যাবের ক্ষতিকর লিংকে ক্লিক করে ফান্ড ট্রান্সফার হওয়া। |
| <span style="color: #1D4ED8;">**XSS (Cross-Site Scripting)**</span> | ওয়েবপেজে ক্ষতিকর JavaScript ঢুকিয়ে সেশন কুকি চুরি। **প্রতিরোধ:** Output Encoding, CSP, `HttpOnly` Cookie। | কমেন্ট বক্সে `<script>` ট্যাগ লিখে অন্য ইউজারের সেশন টোকেন চুরি করা। |
| <span style="color: #1D4ED8;">**Phishing vs Pharming**</span> | **Phishing** = ভুয়া ইমেইল/লিংক; **Pharming** = DNS/hosts বদলে ভুয়া সাইটে রিডাইরেক্ট; **Social Engineering** প্রতিরোধে **Security Awareness Training**। | ব্যাংকের মতো দেখতে ভুয়া মেইল আসলে **Phishing**; আসল URL টাইপ করেও নকল সাইটে গেলে **Pharming**। |
| <span style="color: #1D4ED8;">**WAF & DMZ**</span> | **WAF** HTTP ট্রাফিক ফিল্টার করে SQLi/XSS আটকায়; **DMZ** পাবলিক ওয়েব সার্ভারকে কোর ডেটাবেজ LAN থেকে আলাদা রাখে। | অনলাইন ব্যাংকিং ওয়েব সার্ভার **DMZ**-এ রাখা এবং সামনে **WAF** বসানো। |

---

### 2. Authentication, Authorization & Password Security
| Concept / Control | Core Rule & Mechanism | Real-Life Banking Scenario |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**Authentication vs Authorization**</span> | **Authentication** = পরিচয় যাচাই (HTTP 401); **Authorization** = অনুমতি যাচাই (HTTP **403 Forbidden**)। | "Viewer" রোলের কর্মী অ্যাডমিন পেজে ঢুকতে চাইলে **Authorization** বাধা দেয় (`403`)। |
| <span style="color: #1D4ED8;">**3 Auth Factors & 2FA**</span> | **Know** (Password/PIN), **Have** (Smart Card/OTP), **Are** (**Fingerprint**/Biometric)। **2FA** = যেকোনো ২টি ভিন্ন ফ্যাক্টর। | এটিএম কার্ড (Have) + পিন (Know) বা পাসওয়ার্ড + ফিঙ্গারপ্রিন্ট লগইন। |
| <span style="color: #1D4ED8;">**Least Privilege & Access Control**</span> | প্রয়োজনের অতিরিক্ত অনুমতি না দেওয়া; Linux-এ **`chmod`** (Permission), SQL-এ **`GRANT`/`REVOKE`**। | জুনিয়র অফিসারকে শুধু রিড-অনলি (`SELECT`) অ্যাক্সেস দেওয়া, `DROP/DELETE` নয়। |
| <span style="color: #1D4ED8;">**Salted Hashing**</span> | ইউনিক **Salt** + One-way Hash (`bcrypt`/`Argon2`) দিয়ে পাসওয়ার্ড সংরক্ষণ (Plaintext বা কেবল Encryption নিরাপদ নয়)। | ডেটাবেজ চুরি হলেও একই পাসওয়ার্ডের ২ জন ইউজারের হ্যাশ আলাদা হওয়ায় Rainbow Table কাজ করে না। |
| <span style="color: #1D4ED8;">**Dictionary vs Password Spraying**</span> | **Dictionary** = শব্দতালিকা দিয়ে ১ অ্যাকাউন্টে চেষ্টা; **Password Spraying** = কমন পাসওয়ার্ড অনেক অ্যাকাউন্টে চেষ্টা (লকআউট এড়াতে)। | ব্যাংকের সব কর্মীর ইমেইলে `Bank@2026` দিয়ে ১ বার করে চেষ্টা করা হলো **Password Spraying**। |

---

### 3. Malware, Vulnerabilities, Resilience & Incident Response
| Term / Mechanism | Key Concept & Distinction | Real-Life Scenario |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**Bug vs Vulnerability vs Malware**</span> | **Bug** = কোডের ত্রুটি (Malware নয়); **Hidden Bugs** তৈরি করে **Vulnerability**; **Malware** = Virus, Worm, Trojan, Spyware, Ransomware। | সফটওয়্যারে Null check না থাকা **Bug**; একে কাজে লাগিয়ে ডেটা চুরি করা হ্যাকারের **Exploit**। |
| <span style="color: #1D4ED8;">**Trojan, Backdoor, Rootkit, Stealth**</span> | **Trojan** = বৈধ অ্যাপের ছদ্মবেশ; **Backdoor** = গোপন রিমোট অ্যাক্সেস; **Rootkit** = ব্যাকডোর + লগ/চিহ্ন লুকায়; **Stealth Virus** = মেমোরিতে লুকায়। | ফ্রি ক্র্যাক সফটওয়্যার ইনস্টল করলে ভেতরে **Trojan** ও সার্ভারে লুকানো **Rootkit** ঢোকা। |
| <span style="color: #1D4ED8;">**CIA Triad & Non-repudiation**</span> | **Confidentiality** (গোপনীয়তা), **Integrity** (অখণ্ডতা), **Availability** (সচল থাকা); **Non-repudiation** = প্রেরক অস্বীকার করতে পারে না। | ওয়েবসাইট হ্যাক করে লেখা বদলানো **Integrity** ভঙ্গ; সার্ভার ডাউন হওয়া **Availability** ভঙ্গ। |
| <span style="color: #1D4ED8;">**Fail-Safe vs Fail-Over**</span> | **Fail-Safe** = ত্রুটি হলে ক্ষতি কমাতে নিরাপদ অবস্থায় বন্ধ হওয়া; **Fail-Over** = স্বয়ংক্রিয়ভাবে স্ট্যান্ডবাই সিস্টেমে সুইচ করা। | ফায়ারওয়াল ক্র্যাশ করলে সব ট্রাফিক ব্লক করা **Fail-Safe**; ব্যাকআপ সার্ভারে সুইচ করা **Fail-Over**। |
| <span style="color: #1D4ED8;">**Backups & Incident Response**</span> | **Snapshot** = Point-in-time কপি; **Incremental** = শেষ ব্যাকআপের পর পরিবর্তন + bit reset; **Hot Site** = রিয়েল-টাইম রেডি; **Eradication** = ম্যালওয়্যার নির্মূল। | র‍্যানসমওয়্যার আক্রমণে **Containment** (আইসোলেট) $\to$ **Eradication** (মুছে ফেলা) $\to$ **Snapshot/Hot Site** দিয়ে Recovery। |
