# Server, Virtualization, Data Center & Cloud Computing — Step-by-Step Study Guide & Previous Questions

> **শেখার ক্রম (Learning Path):** এই ফাইলটি **Zero-to-Hero** ধাপে সাজানো হয়েছে:  
> **Part 1 (Physical Server & RAID)** $\to$ **Part 2 (Server Services & Admin)** $\to$ **Part 3 (Virtualization & Containers)** $\to$ **Part 4 (Data Center & Disaster Recovery)** $\to$ **Part 5 (Cloud & Distributed Architecture)**।

---

## Part 1: Server Fundamentals, Hardware & Storage (RAID) (10)

<span style="color: #1D4ED8;">**Q1. What type of architecture does Skype use while conversation? / Server machine is connected to--**</span> *[35. Janata Bank — AEO-(IT) - 2015 & 33. Bangladesh Bank (AP) - 2016]*
* A. Client Server Architecture (Server connects to Client)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Peer To Peer Architecture (for Skype conversation; Client in Client-Server)**</span>
* C. Service oriented architecture
* D. MVC architecture

> **ব্যাখ্যা:** **Client-Server** মডেলে একটি কেন্দ্রীয় শক্তিশালী **Server** একাধিক **Client** (ব্যবহারকারীর পিসি/ফোন)-কে সেবা দেয়। কিন্তু ক্লাসিক **Skype** অডিও/ভিডিও কলের সময় সরাসরি একটি ডিভাইসকে আরেকটি ডিভাইসের সাথে যুক্ত করত (**Peer-to-Peer বা P2P Architecture**), যাতে কেন্দ্রীয় সার্ভারের ওপর চাপ না পড়ে। **উদাহরণ:** ব্যাংকের অ্যাপ থেকে ব্যালেন্স দেখা হলো **Client-Server** (ফোন হলো Client, ব্যাংকের কম্পিউটার হলো Server); আর দুই বন্ধুর ফোনে সরাসরি ফাইল শেয়ার (যেমন ShareIt/Torrent) হলো **P2P**।

> **অন্যান্য অপশনের কাজ:**
> * **Client Server Architecture:** কেন্দ্রীয় সার্ভার রিকোয়েস্ট গ্রহণ করে ও রেসপন্স পাঠায় (যেমন ওয়েবসাইট ব্রাউজ করা)।
> * **Service Oriented Architecture (SOA):** সফটওয়্যারকে আলাদা আলাদা পুনঃব্যবহারযোগ্য সার্ভিসে ভাগ করে নেটওয়ার্কের মাধ্যমে যুক্ত করার নকশা (যেমন পেমেন্ট সার্ভিস, এসএমএস সার্ভিস)।
> * **MVC (Model-View-Controller) Architecture:** সফটওয়্যারের কোডকে ৩ ভাগে সাজানোর পদ্ধতি—Model (ডেটা), View (ইউজার ইন্টারফেস/স্ক্রিন) এবং Controller (লজিক)।

---

<span style="color: #1D4ED8;">**Q2. Which memory type is commonly used in servers to detect and correct memory errors?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. SRAM
* B. SDRAM
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. ECC RAM**</span>
* D. VRAM

> **ব্যাখ্যা:** **ECC (Error-Correcting Code) RAM** হলো সার্ভারের জন্য তৈরি বিশেষ মেমোরি, যা ডেটা সংরক্ষণের সময় কোনো বিট (`0` থেকে `1` বা `1` থেকে `0`) ভুলবশত উল্টে গেলে তা স্বয়ংক্রিয়ভাবে ধরে ফেলে এবং ঠিক করে দেয়। **উদাহরণ:** ব্যাংকের কোর সার্ভারে ১ কোটির বদলে ভুল বিটের কারণে হিসাব নষ্ট হওয়া বা সার্ভার ক্র্যাশ হওয়া ঠেকাতে ECC RAM ব্যবহার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **SRAM (Static RAM):** অত্যন্ত দ্রুতগতির ও দামি মেমোরি, যা সাধারণত CPU-এর ভেতরে **Cache Memory** হিসেবে থাকে (রিফ্রেশ করার দরকার হয় না)।
> * **SDRAM (Synchronous DRAM):** সাধারণ ডেস্কটপ/ল্যাপটপের মেইন মেমোরি, যা সিস্টেম ক্লকের সাথে তাল মিলিয়ে চলে (কিন্তু নিজে এরর ঠিক করতে পারে না)।
> * **VRAM (Video RAM):** গ্রাফিক্স কার্ড (GPU)-এর নিজস্ব মেমোরি, যা স্ক্রিনে ছবি, গেম বা ভিডিও দ্রুত রেন্ডার করতে ব্যবহৃত হয়।

---

<span style="color: #1D4ED8;">**Q3. What is the primary advantage of hot-swappable server drives?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Increased CPU speed
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Drive replacement without shutting down**</span>
* C. Automatic encryption
* D. Reduced RAM usage

> **ব্যাখ্যা:** **Hot-swappable** ড্রাইভের সুবিধা হলো সার্ভার **চালু থাকা অবস্থাতেই** (Shutdown না করে) নষ্ট হওয়া হার্ডড্রাইভ খুলে নতুন ড্রাইভ লাগানো যায়। **উদাহরণ:** রাত ১২টায় ব্যাংকের ATM/মোবাইল ব্যাংকিং সার্ভার চালু আছে—এই অবস্থায় একটি ডিস্ক নষ্ট হলে পুরো ব্যাংকিং সেবা বন্ধ না করেই টেকনিশিয়ান শুধু নষ্ট ডিস্কটি টেনে বের করে নতুন ডিস্ক ঢুকিয়ে দিতে পারেন (যেমন ফোনের সিম ট্রে বা পেনড্রাইভ প্লাগ-অ্যান্ড-প্লে)।

> **অন্যান্য অপশনের কাজ:**
> * **Increased CPU speed:** প্রসেসরের ক্লক স্পিড বা কোর বাড়ালে বাড়ে, হার্ডড্রাইভ বদলালে নয়।
> * **Automatic encryption:** ডেটা গোপন রাখার কাজ করে BitLocker বা Hardware Encryption, Hot-swap নয়।
> * **Reduced RAM usage:** প্রোগ্রাম কম মেমোরি নিলে RAM-এর চাপ কমে, এর সাথে ডিস্ক খোলার সম্পর্ক নেই।

---

<span style="color: #1D4ED8;">**Q4. What does SMART primarily monitor in storage devices?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Network speed
* B. CPU utilization
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Storage health indicators**</span>
* D. RAM capacity

> **ব্যাখ্যা:** **S.M.A.R.T. (Self-Monitoring, Analysis, and Reporting Technology)** হার্ডডিস্ক বা SSD-এর ভেতরের স্বাস্থ্য পরীক্ষা করে—যেমন তাপমাত্রা, ব্যাড সেক্টর ও রিড/রাইট ত্রুটি—এবং ডিস্ক পুরোপুরি নষ্ট হওয়ার আগেই সতর্ক করে। **উদাহরণ:** গাড়ির ড্যাশবোর্ডে ইঞ্জিন ওয়ার্নিং লাইট জ্বলে ওঠার মতো, SMART-ও আগেভাগে বলে দেয় "এই ডিস্ক শিগগিরই নষ্ট হতে পারে, ডেটা ব্যাকআপ নিন"।

> **অন্যান্য অপশনের কাজ:**
> * **Network speed:** নেটওয়ার্ক কার্ড (NIC) ও ইন্টারনেট ব্যান্ডউইথ মনিটরিং টুল (যেমন `iperf`, Task Manager Network)।
> * **CPU utilization:** প্রসেসর কত শতাংশ ব্যস্ত আছে তা দেখায় OS টুল (যেমন Linux `top` বা Windows Task Manager)।
> * **RAM capacity:** সিস্টেমে মোট কত GB মেমোরি আছে তা BIOS বা OS দেখায়।

---

<span style="color: #1D4ED8;">**Q5. Why RAID is used in database storage?**</span> *[18. ADS - Sonali Bank - 2020 & 22. AE(IT) - 2020]*
* A. Improve performance
* B. Reduce cost
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Both a & b**</span>
* D. None

> **ব্যাখ্যা:** **RAID (Redundant Array of Independent Disks)** হলো একাধিক সাধারণ ও তুলনামূলক কম দামের হার্ডডিস্ককে একসাথে যুক্ত করে একটি শক্তিশালী স্টোরেজ ইউনিট বানানোর প্রযুক্তি। এর ফলে **পারফরম্যান্স বাড়ে** (একসাথে একাধিক ডিস্কে ডেটা পড়া/লেখা হয়) এবং একটি বিশাল দামি এন্টারপ্রাইজ ডিস্কের বদলে সাধারণ ডিস্ক ব্যবহার করে **খরচও কমে**। **উদাহরণ:** ১টি খুব দামি সুপার-ফাস্ট ডিস্ক না কিনে ৪টি সাধারণ ডিস্ক একসাথে RAID করলে কম খরচে বেশি গতি ও নিরাপত্তা মেলে।

> **অন্যান্য অপশনের কাজ:**
> * **Improve performance (A) ও Reduce cost (B):** দুটিই RAID ব্যবহারের অন্যতম মূল কারণ বলে উত্তর **Both a & b**।

---

<span style="color: #1D4ED8;">**Q6. Which of the following is the RAID configuration for achieving the highest-speed disk access at the cost of reliability?**</span> *[9. Senior Officer IT - Octber’2025]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. RAID 0**</span>
* B. RAID 1
* C. RAID 5
* D. RAID 6

> **ব্যাখ্যা:** **RAID 0 (Striping)** ডেটাকে ছোট ছোট অংশে ভাগ করে সব ডিস্কে সমান্তরালভাবে লেখে। এতে কোনো কপি বা ব্যাকআপ থাকে না বলে স্টোরেজ ১০০% ব্যবহার হয় এবং **সর্বোচ্চ গতি** পাওয়া যায়; কিন্তু **নিরাপত্তা (Reliability) শূন্য**—১টি ডিস্ক নষ্ট হলেই পুরো ডেটা হারিয়ে যায়। **উদাহরণ:** ভিডিও এডিটিং বা গেমিংয়ের টেম্পোরারি কাজের জন্য এটি দারুণ, কিন্তু ব্যাংকের গ্রাহক ডেটার জন্য এটি ঝুঁকিপূর্ণ।

> **অন্যান্য অপশনের কাজ:**
> * **RAID 1:** ডেটা হুবহু ২টি ডিস্কে কপি (Mirroring) করে রাখে; গতি সাধারণ, কিন্তু ১টি ডিস্ক নষ্ট হলেও ডেটা নিরাপদ।
> * **RAID 5:** অন্তত ৩টি ডিস্কে ডেটার পাশাপাশি **Parity** (পুনরুদ্ধারের হিসাব) রাখে; ১টি ডিস্ক নষ্ট হলেও ডেটা বাঁচে।
> * **RAID 6:** ডাবল প্যারিটি রাখে (অন্তত ৪টি ডিস্ক লাগে); একসাথে **২টি ডিস্ক নষ্ট হলেও** ডেটা নষ্ট হয় না।

---

<span style="color: #1D4ED8;">**Q7. Which RAID level provides fault tolerance through disk mirroring without parity? / allows data recovery if one disk fails?**</span> *[Latest: AME (Combined Bank - 27.11.2026) & 9. Senior Officer IT - Octber’2025]*
* A. RAID 0
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. RAID 1**</span>
* C. RAID 5
* D. RAID 10

> **ব্যাখ্যা:** **RAID 1 (Mirroring)** কোনো Parity হিসাব ছাড়াই একটি ডিস্কের হুবহু কপি দ্বিতীয় ডিস্কে তৈরি করে। একটি ডিস্ক নষ্ট হলেও দ্বিতীয় ডিস্কে সম্পূর্ণ ডেটা অক্ষত থাকে। **উদাহরণ:** জরুরি পরীক্ষার নোটস ২টি আলাদা খাতায় হুবহু লিখে রাখার মতো—একটি খাতা হারিয়ে গেলেও অন্যটি থেকে সব পড়া যাবে।

> **অন্যান্য অপশনের কাজ:**
> * **RAID 0:** শুধু গতি বাড়ায় (Striping), কোনো ব্যাকআপ বা ফল্ট টলারেন্স নেই।
> * **RAID 5:** এতে Mirroring নয়, বরং **Distributed Parity** দিয়ে ১টি ডিস্ক ব্যর্থতা সামলানো হয়।
> * **RAID 10:** এটি Mirroring + Striping-এর সমন্বয় (কমপক্ষে ৪টি ডিস্ক লাগে)।

---

<span style="color: #1D4ED8;">**Q8. Which RAID level uses block-level striping with distributed parity and can tolerate one disk failure?**</span> *[1. Combined Bank (AP)-31.10.2026 & 9. Senior Officer IT - Octber’2025]*
* A. RAID 0
* B. RAID 1
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. RAID 5**</span>
* D. RAID 6

> **ব্যাখ্যা:** **RAID 5**-এ কমপক্ষে ৩টি ডিস্ক লাগে এবং এটি ডেটাকে ব্লক আকারে সব ডিস্কে ভাগ করে (**Block-level Striping**) ও পুনরুদ্ধারের জন্য **Parity** তথ্য সব ডিস্কে ছড়িয়ে রাখে (**Distributed Parity**)। ফলে যেকোনো ১টি ডিস্ক নষ্ট হলেও বাকি ডিস্কের ডেটা ও প্যারিটি থেকে হারানো ডেটা তৈরি করে নেওয়া যায়। **উদাহরণ:** অফিসের ফাইল সার্ভারে কম খরচে ভালো স্পেস ও ১-ডিস্ক ব্যাকআপ চাইলে RAID 5 সেরা।

> **অন্যান্য অপশনের কাজ:**
> * **RAID 0:** কোনো Parity বা Fault Tolerance নেই।
> * **RAID 1:** Mirroring করে, Striping বা Parity করে না।
> * **RAID 6:** ১টি নয়, একসাথে **২টি ডিস্ক** নষ্ট হওয়া সহ্য করতে পারে (Dual Parity)।

---

<span style="color: #1D4ED8;">**Q9. What is RAID 10?**</span> *[5. Senior Officer (IT)-22.05.2026]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. A combination of RAID 0 and RAID 1 (Striping + Mirroring)**</span>
* B. A combination of RAID 1 and RAID 5
* C. A single disk storage technology
* D. A backup software system

> **ব্যাখ্যা:** **RAID 10 (বা RAID 1+0)** হলো প্রথমে জোড়ায় জোড়ায় ডিস্ক **Mirror (RAID 1)** করা এবং তারপর সেই জোড়াগুলোর মধ্যে ডেটা **Stripe (RAID 0)** করা। এতে RAID 0-এর মতো প্রচণ্ড গতি এবং RAID 1-এর মতো উচ্চ নিরাপত্তা—দুটিই পাওয়া যায়। **উদাহরণ:** ব্যাংকের কোর ট্রানজ্যাকশন ডেটাবেজে যেখানে গতি ও নিরাপত্তা দুটোই চরম জরুরি, সেখানে RAID 10 ব্যবহার হয়।

> **অন্যান্য অপশনের কাজ:**
> * **RAID 1 + RAID 5:** এমন সংমিশ্রণকে RAID 10 বলে না (প্রকৃতপক্ষে RAID 50 হলো RAID 5 + RAID 0)।
> * **Single disk / Backup software:** RAID সবসময় একাধিক ডিস্ক নিয়ে হার্ডওয়্যার/অ্যারে লেভেলে কাজ করে, কেবল একটি ডিস্ক বা সাধারণ ব্যাকআপ সফটওয়্যার নয়।

---

<span style="color: #1D4ED8;">**Q10. A server has four 2 TB disks configured in RAID 10. What is the approximate usable capacity?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. 8 TB
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 4 TB**</span>
* C. 6 TB
* D. 2 TB

> **ব্যাখ্যা:** RAID 10-এ অর্ধেক ডিস্ক স্পেস মূল ডেটার কপি (**Mirroring**) রাখতে ব্যবহৃত হয়। তাই ব্যবহারযোগ্য ক্ষমতা = $\frac{\text{মোট ডিস্ক সংখ্যা} \times \text{প্রতি ডিস্কের আকার}}{2}$। **উদাহরণ:** ৪টি `2 TB` ডিস্কে মোট কাঁচা স্পেস `8 TB`, কিন্তু অর্ধেক Mirroring-এ চলে যাওয়ায় ব্যবহার করা যাবে $8 \div 2 = \mathbf{4\text{ TB}}$।

> **অন্যান্য অপশনের কাজ:**
> * **8 TB:** এটি **RAID 0**-এর ক্ষেত্রে পাওয়া যেত (কোনো ব্যাকআপ ছাড়া সব স্পেস ব্যবহার)।
> * **6 TB:** এটি **RAID 5**-এর ক্ষেত্রে পাওয়া যেত (১টি ডিস্ক সমপরিমাণ অর্থাৎ `2 TB` Parity-তে যেত)।
> * **2 TB:** এটি ২টি `2 TB` ডিস্কের **RAID 1**-এ পাওয়া যেত।

---

## Part 2: Server Services, Networking, Cluster & Remote Administration (12)

<span style="color: #1D4ED8;">**Q11. Which server can you use to dynamically assign IP addresses to the PCs in a LAN?**</span> *[26. Combined Bank — Sonali & Janata Officer (IT/ICT) - 2019]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. DHCP Server**</span>
* B. Web Server
* C. DNS Server
* D. FTP Server

> **ব্যাখ্যা:** **DHCP (Dynamic Host Configuration Protocol) Server** নেটওয়ার্কে নতুন কোনো কম্পিউটার বা ফোন যুক্ত হলেই স্বয়ংক্রিয়ভাবে একটি খালি **IP Address**, Subnet Mask ও Gateway দিয়ে দেয়। **উদাহরণ:** অফিসে বা ক্যাফেতে Wi-Fi পাসওয়ার্ড দিয়ে কানেক্ট করলেই আপনি যে সাথে সাথে ইন্টারনেট পান, তা রাউটারের DHCP সার্ভার স্বয়ংক্রিয়ভাবে IP দেওয়ার কারণেই হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Web Server:** ওয়েবসাইটের পেজ, ছবি ও ডেটা ব্রাউজারে পাঠায় (যেমন Apache, Nginx)।
> * **DNS Server:** ওয়েবসাইটের নাম (যেমন `google.com`) থেকে তার IP ঠিকানা খুঁজে দেয়।
> * **FTP Server:** নেটওয়ার্কের মাধ্যমে বড় ফাইল আপলোড ও ডাউনলোড করতে ব্যবহৃত হয়।

---

<span style="color: #1D4ED8;">**Q12. Domain name to IP address mapping is done by ....**</span> *[18. ADS - Sonali Bank / Combined Bank - 2020]*
* A. Web server
* B. Database server
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. DNS server**</span>
* D. Proxy Server

> **ব্যাখ্যা:** মানুষ সংখ্যার IP ঠিকানা (যেমন `142.250.190.78`) মনে রাখতে পারে না, তাই নাম (`google.com`) লেখে। **DNS (Domain Name System) Server** সেই নামকে কম্পিউটারের বোঝার মতো IP ঠিকানায় অনুবাদ করে দেয়। **উদাহরণ:** ফোনের কনট্যাক্ট লিস্টে "Abbu" নামে সেভ করা থাকলে কল করার সময় ফোন যেমন আসল নম্বর ডায়াল করে, DNS-ও তেমনি ডোমেইন নামের বিপরীতে আসল IP খুঁজে দেয়।

> **অন্যান্য অপশনের কাজ:**
> * **Web server:** ওয়েবপেজ ও HTTP রিকোয়েস্ট পরিবেশন করে।
> * **Database server:** ডেটা সংরক্ষণ ও SQL কুয়েরির উত্তর দেয় (যেমন Oracle, MySQL)।
> * **Proxy Server:** ইউজার ও ইন্টারনেটের মাঝখানে বসে রিকোয়েস্ট ফরওয়ার্ড, ক্যাশিং বা ওয়েবসাইট ফিল্টারিং করে।

---

<span style="color: #1D4ED8;">**Q13. Which server commonly serves web pages and acts as a reverse proxy?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. MySQL
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Nginx**</span>
* C. DHCP
* D. Redis

> **ব্যাখ্যা:** **Nginx** (উচ্চারণ: ইঞ্জিন-এক্স) একটি জনপ্রিয় ও দ্রুতগতির ওয়েব সার্ভার, যা **Reverse Proxy** হিসেবেও কাজ করে। Reverse Proxy মানে হলো—বাইরের ইউজাররা সরাসরি ভেতরের মূল অ্যাপ্লিকেশন সার্ভারে না ঢুকে প্রথমে Nginx-এর কাছে আসে, এবং Nginx নিরাপদভাবে সেই রিকোয়েস্ট ভেতরের সার্ভারে পৌঁছে দেয়। **উদাহরণ:** অফিসের রিসেপশন ডেস্ক (Nginx) যেমন সবার আগে ভিজিটরকে চেক করে ভেতরের সঠিক ডিপার্টমেন্টে পাঠায়, তেমনি।

> **অন্যান্য অপশনের কাজ:**
> * **MySQL:** রিলেশনাল ডেটাবেজ সার্ভার (ডেটা টেবিলে সংরক্ষণ করে)।
> * **DHCP:** ডিভাইসগুলোকে স্বয়ংক্রিয়ভাবে IP ঠিকানা দেয়।
> * **Redis:** অত্যন্ত দ্রুতগতির ইন-মেমোরি ক্যাশ ও Key-Value স্টোর (RAM-এ ডেটা রাখে)।

---

<span style="color: #1D4ED8;">**Q14. Which of the following is not a web server?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*
* A. Apache tomcat
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. PHP**</span>
* C. Jetty
* D. Tornado

> **ব্যাখ্যা:** **PHP** হলো একটি **প্রোগ্রামিং/স্ক্রিপ্টিং ভাষা** (যার মাধ্যমে ওয়েবসাইটের ব্যাকএন্ড কোড লেখা হয়), এটি কোনো ওয়েব সার্ভার সফটওয়্যার নয়। **উদাহরণ:** PHP কোড রান করার জন্য Apache বা Nginx-এর মতো একটি ওয়েব সার্ভারের প্রয়োজন হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Apache Tomcat:** Java Servlet ও JSP-ভিত্তিক ওয়েব অ্যাপ্লিকেশন চালানোর জনপ্রিয় ওয়েব সার্ভার/কন্টেইনার।
> * **Jetty:** হালকা ওজনের (Lightweight) Java ওয়েব সার্ভার ও কন্টেইনার।
> * **Tornado:** Python ভাষায় তৈরি অ্যাসিঙ্ক্রোনাস ওয়েব সার্ভার ও ওয়েব ফ্রেমওয়ার্ক।

---

<span style="color: #1D4ED8;">**Q15. Which technology delivers content and applications through geographically distributed servers?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. DHCP
* B. VLAN
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. CDN**</span>
* D. RAID

> **ব্যাখ্যা:** **CDN (Content Delivery Network)** পৃথিবীর বিভিন্ন শহরে ছড়িয়ে থাকা **Edge Server**-এ ওয়েবসাইটের ছবি, ভিডিও ও স্ট্যাটিক ফাইল কপি করে রাখে। এতে ইউজার দূরের মূল সার্ভারের বদলে নিজের সবচেয়ে কাছের সার্ভার থেকে দ্রুত কনটেন্ট পায়। **উদাহরণ:** YouTube বা Netflix-এর মূল সার্ভার আমেরিকায় হলেও ঢাকার ইউজার সিঙ্গাপুর বা ঢাকার CDN সার্ভার থেকে বাফারিং ছাড়াই ভিডিও দেখতে পায়।

> **অন্যান্য অপশনের কাজ:**
> * **DHCP:** LAN-এ স্বয়ংক্রিয় IP ঠিকানা বরাদ্দ দেয়।
> * **VLAN (Virtual LAN):** সুইচ লেভেলে একটি ফিজিক্যাল নেটওয়ার্ককে লজিক্যালি কয়েকটি আলাদা নেটওয়ার্কে ভাগ করে।
> * **RAID:** একাধিক হার্ডডিস্ক মিলিয়ে গতি ও নিরাপত্তা বাড়ায়।

---

<span style="color: #1D4ED8;">**Q16. What is the primary purpose of a "Demilitarized Zone" (DMZ)?**</span> *[8. Officer IT-2026]*
* A. To store the core database
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. To host public-facing services (Web, Email) separate from the Internal LAN**</span>
* C. To connect the CEO's computer to the internet
* D. To test viruses safely

> **ব্যাখ্যা:** **DMZ** হলো নেটওয়ার্কের এমন একটি মধ্যবর্তী সুরক্ষিত জোন, যেখানে ইন্টারনেট থেকে সবার জন্য উন্মুক্ত **Web Server বা Email Server** রাখা হয়, যাতে কোনো হ্যাকার ওয়েব সার্ভার হ্যাক করলেও সরাসরি ব্যাংকের ভেতরের **Internal LAN** ও মূল ডেটাবেজে ঢুকতে না পারে। **উদাহরণ:** বাড়ির প্রধান গেটের বাইরে গেস্ট রুম (DMZ) রাখার মতো—অতিথি গেস্ট রুমেই থাকবে, সরাসরি শোয়ার ঘরে বা ভল্টে (Core DB) ঢুকতে পারবে না।

> **অন্যান্য অপশনের কাজ:**
> * **Store core database:** মূল ডেটাবেজ কখনো DMZ-এ রাখা হয় না, এটি সবচেয়ে ভেতরের **Internal LAN**-এ থাকে।
> * **Test viruses safely:** ভাইরাস বা ম্যালওয়্যার পরীক্ষা করার জন্য বিচ্ছিন্ন **Sandbox** বা আলাদা VM ব্যবহৃত হয়।

---

<span style="color: #1D4ED8;">**Q17. Which protocol is commonly used to securely access and manage a remote Linux server?**</span> *[Latest: AME (Combined Bank - 27.11.2026) & 2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. Telnet
* B. FTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SSH**</span>
* D. HTTP

> **ব্যাখ্যা:** **SSH (Secure Shell)** পোর্ট **22** ব্যবহার করে সম্পূর্ণ **Encrypted** (গোপন কোডে রূপান্তরিত) সংযোগের মাধ্যমে দূরবর্তী Linux সার্ভারের কমান্ড-লাইন নিরাপদভাবে নিয়ন্ত্রণ করে। **উদাহরণ:** অ্যাডমিন ঢাকায় বসে লন্ডনের ক্লাউড সার্ভারে `ssh user@server-ip` লিখে নিরাপদভাবে কাজ করেন।

> **অন্যান্য অপশনের কাজ:**
> * **Telnet:** রিমোট লগইনের পুরোনো প্রোটোকল (পোর্ট 23), কিন্তু পাসওয়ার্ড ও ডেটা প্লেইনটেক্সটে পাঠায় বলে হ্যাকাররা সহজেই চুরি করতে পারে।
> * **FTP (File Transfer Protocol):** ফাইল আদান-প্রদানের প্রোটোকল (পোর্ট 20/21), সার্ভার ম্যানেজমেন্ট শেল নয়।
> * **HTTP:** ওয়েব ব্রাউজারে ওয়েবপেজ লোড করার প্রোটোকল (পোর্ট 80)।

---

<span style="color: #1D4ED8;">**Q18. Which of the following is the most secure method for remote administration of a Linux server?**</span> *[8. Officer IT-2026]*
* A. Telnet using root account
* B. SSH using password authentication
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SSH using key-based authentication**</span>
* D. VNC without encryption

> **ব্যাখ্যা:** SSH-এ পাসওয়ার্ডের বদলে **Public/Private Key-based Authentication** ব্যবহার করা সবচেয়ে নিরাপদ, কারণ পাসওয়ার্ড অনুমান করে (Brute-force) ঢোকার কোনো সুযোগ থাকে না—কেবল আসল Private Key যার কাছে আছে সেই ঢুকতে পারবে। **উদাহরণ:** ৪ ডিজিটের পিনের চেয়ে কেবল আপনার ফোনে থাকা ডিজিটাল ক্রিপ্টোগ্রাফিক চাবি দিয়ে তালা খোলা যেমন বহুগুণ নিরাপদ।

> **অন্যান্য অপশনের কাজ:**
> * **Telnet using root:** প্লেইনটেক্সট + সরাসরি `root` (সুপার-অ্যাডমিন) ব্যবহার করা চরম ঝুঁকিপূর্ণ।
> * **SSH using password:** এনক্রিপ্টেড হলেও দুর্বল পাসওয়ার্ড হলে Brute-force আক্রমণে ভাঙা সম্ভব।
> * **VNC without encryption:** রিমোট ডেস্কটপ স্ক্রিন শেয়ারিং প্রোটোকল; এনক্রিপশন না থাকলে পুরো স্ক্রিনের ডেটা ফাঁস হয়ে যায়।

---

<span style="color: #1D4ED8;">**Q19. Which Windows Server feature manages users and computers through centralized policies?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Group Policy**</span>
* B. Disk Cleanup
* C. Windows Defender
* D. Task Scheduler

> **ব্যাখ্যা:** **Group Policy (GPO)** হলো Windows Server (Active Directory)-এর একটি কেন্দ্রীয় নিয়ন্ত্রণ ব্যবস্থা, যার মাধ্যমে অ্যাডমিন একবার নিয়ম সেট করে দিলে অফিসের সব ইউজার ও কম্পিউটারে তা স্বয়ংক্রিয়ভাবে কার্যকর হয়। **উদাহরণ:** একটি ব্যাংকের ৫০০টি শাখার সব কম্পিউটারে USB পেনড্রাইভ বন্ধ করতে বা ৫ মিনিট পর স্ক্রিন লক করতে প্রতিটি পিসিতে না গিয়েই সার্ভার থেকে Group Policy দিয়ে দেওয়া হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Disk Cleanup:** পিসির অপ্রয়োজনীয় টেম্পোরারি ফাইল মুছে জায়গা খালি করে।
> * **Windows Defender:** Windows-এর বিল্ট-ইন অ্যান্টিভাইরাস ও ম্যালওয়্যার সুরক্ষা।
> * **Task Scheduler:** নির্দিষ্ট সময় পরপর স্বয়ংক্রিয়ভাবে কোনো প্রোগ্রাম বা ব্যাকআপ স্ক্রিপ্ট রান করায়।

---

<span style="color: #1D4ED8;">**Q20. Which of the following is the appropriate concept of a thin client?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. A workstation that stores all programs locally.
* B. A terminal that performs most processing locally.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. A computer that relies on a server to execute applications and store data.**</span>
* D. A computer equipped with high-end graphics and storage for standalone use

> **ব্যাখ্যা:** **Thin Client** হলো এমন একটি হালকা ও কম ক্ষমতার কম্পিউটার বা টার্মিনাল, যার নিজের শক্তিশালী হার্ডডিস্ক বা প্রসেসর থাকে না—সব সফটওয়্যার চলে ও ডেটা সেভ হয় কেন্দ্রীয় সার্ভারে (VDI)। **উদাহরণ:** ব্যাংকের কাউন্টারে থাকা ছোট বক্স, যেটি শুধু মনিটর-কিবোর্ড যুক্ত করে হেড অফিসের সার্ভারে থাকা সফটওয়্যার স্ক্রিনে দেখায়।

> **অন্যান্য অপশনের কাজ:**
> * **অপশন A, B ও D:** এগুলো **Fat Client / Thick Client** বা সাধারণ শক্তিশালী ডেস্কটপ/ওয়ার্কস্টেশনের বৈশিষ্ট্য, যারা নিজের হার্ডওয়্যারেই সব কাজ করে।

---

<span style="color: #1D4ED8;">**Q21. Which device is most dependent on network connectivity to function properly?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. A standalone desktop with installed software
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. A thin client accessing virtual desktops**</span>
* C. A gaming console with offline mode
* D. A digital camera with internal memory

> **ব্যাখ্যা:** যেহেতু **Thin Client** নিজে কোনো প্রোগ্রাম চালায় না বরং নেটওয়ার্ক দিয়ে সার্ভারের ভার্চুয়াল ডেস্কটপে যুক্ত থাকে, তাই নেটওয়ার্ক বন্ধ হলেই এটি কাজ করা বন্ধ করে দেয়।

> **অন্যান্য অপশনের কাজ:**
> * **Standalone desktop / Offline gaming console / Digital camera:** এগুলোর নিজের স্টোরেজ ও প্রসেসর থাকায় ইন্টারনেট বা নেটওয়ার্ক ছাড়াও কাজ করতে পারে।

---

<span style="color: #1D4ED8;">**Q22. Which approach is used in the client server model of the cluster?**</span> *[35. Janata Bank — AEO-(IT) - 2015]*
* A. Load configuration
* B. FIFO
* C. LIFO
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Round robin**</span>

> **ব্যাখ্যা:** যখন একাধিক সার্ভার একসাথে মিলে একটি **Cluster** তৈরি করে, তখন আসা ট্রাফিক সব সার্ভারে সমানভাবে ভাগ করার (Load Balancing) জন্য **Round Robin** পদ্ধতি ব্যবহার হয়। **উদাহরণ:** ব্যাংকে ৩টি সার্ভিস কাউন্টার থাকলে লাইনের ১ম জন কাউন্টার-১, ২য় জন কাউন্টার-২, ৩য় জন কাউন্টার-৩ এবং ৪র্থ জন আবার কাউন্টার-১-এ যান—যাতে কোনো একজনের ওপর চাপ না পড়ে।

> **অন্যান্য অপশনের কাজ:**
> * **FIFO (First-In, First-Out):** Queue ডেটা স্ট্রাকচার বা CPU শিডিউলিং নীতি (আগে আসলে আগে পাবে)।
> * **LIFO (Last-In, First-Out):** Stack ডেটা স্ট্রাকচারের নীতি (সবার শেষে যা ঢুকবে, সবার আগে তা বের হবে)।
> * **Load configuration:** এটি কোনো ক্লাস্টার লোড-ব্যালেন্সিং অ্যালগরিদম নয়।

---

## Part 3: Virtualization & Containerization (6)

<span style="color: #1D4ED8;">**Q23. What is a hypervisor?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. Database engine
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Virtual machine manager**</span>
* C. Web browser
* D. Network cable

> **ব্যাখ্যা:** **Hypervisor** হলো এমন একটি সফটওয়্যার লেয়ার, যা একটি শক্তিশালী ফিজিক্যাল সার্ভারের CPU, RAM ও স্টোরেজকে ভাগ করে তার ভেতরে একাধিক আলাদা **Virtual Machine (VM)** চালায়। **উদাহরণ:** ১টি বড় অফিস ফ্লোরে পার্টিশন দিয়ে যেমন ৫টি আলাদা দোকান তৈরি করা হয়, Hypervisor (যেমন VMware ESXi, KVM, VirtualBox) তেমনি ১টি সার্ভারে ৫টি আলাদা Windows/Linux কম্পিউটার চালায়।

> **অন্যান্য অপশনের কাজ:**
> * **Database engine:** ডেটাবেজ সংরক্ষণ ও SQL কুয়েরি প্রসেস করে (যেমন InnoDB, PostgreSQL)।
> * **Web browser:** ওয়েবসাইট দেখার ক্লায়েন্ট সফটওয়্যার (যেমন Chrome, Firefox)।
> * **Network cable:** ডিভাইসগুলোর মধ্যে ফিজিক্যাল নেটওয়ার্ক সংযোগ দেয় (যেমন Cat6 UTP, Fiber)।

---

<span style="color: #1D4ED8;">**Q24. Which software is mostly used for virtualization?**</span> *[28. Combined Bank — AME - 30-11-2018 & 32. Sonali Bank AE - 2016]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. VMWare**</span>
* B. Oracle DBMS
* C. Windows XP
* D. Linux

> **ব্যাখ্যা:** এন্টারপ্রাইজ সার্ভার ও ডেটা সেন্টারে ভার্চুয়ালাইজেশনের জন্য **VMware** (যেমন VMware vSphere / ESXi / Workstation) বিশ্বব্যাপী সবচেয়ে বহুল ব্যবহৃত সফটওয়্যার।

> **অন্যান্য অপশনের কাজ:**
> * **Oracle DBMS:** একটি এন্টারপ্রাইজ রিলেশনাল ডেটাবেজ ম্যানেজমেন্ট সিস্টেম।
> * **Windows XP & Linux:** এগুলো অপারেটিং সিস্টেম (OS), ভার্চুয়ালাইজেশন সফটওয়্যার নয় (যদিও Linux-এ KVM ফিচার থাকে)।

---

<span style="color: #1D4ED8;">**Q25. Java Virtual Machine (JVM) —**</span> *[16. SO (IT) - September’2021]*
* A. Acts as a full-fledged hypervisor
* B. Converts byte codes to Operating System dependent code
* C. Is known as the Compiler of Java programming language
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Manages system memory and provides a portable execution environment for Java-based applications**</span>

> **ব্যাখ্যা:** **JVM** কোনো পুরো কম্পিউটার বা হার্ডওয়্যার Hypervisor নয়, বরং এটি একটি **Application/Process Virtual Machine**। এটি মেমোরি (Garbage Collection) ম্যানেজ করে এবং Java Bytecode-কে Windows, Linux বা Mac যেকোনো OS-এ চালানোর পোর্টেবল পরিবেশ দেয়। **উদাহরণ:** একই `.class` বা `.jar` ফাইল আপনি Windows ল্যাপটপে তৈরি করে কোনো পরিবর্তন ছাড়াই Linux সার্ভারে চালাতে পারেন।

> **অন্যান্য অপশনের কাজ:**
> * **Full-fledged hypervisor:** VMware/KVM হলো পূর্ণাঙ্গ Hypervisor যারা পুরো OS চালায়, JVM শুধু Java অ্যাপ চালায়।
> * **Compiler of Java:** Java কোডকে Bytecode-এ রূপান্তর করে `javac` (Compiler), JVM নয়।

---

<span style="color: #1D4ED8;">**Q26. What is Docker Hub and Docker?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Docker is a container platform, and Docker Hub is a cloud repository for Docker images**</span>
* B. Docker is a virtual machine software, and Docker Hub is a database
* C. Docker is a programming language, and Docker Hub is a code editor
* D. Docker is a firewall, and Docker Hub is a security tool

> **ব্যাখ্যা:** VM-এ প্রতিটি অ্যাপের জন্য আলাদা ভারী OS লাগে, কিন্তু **Docker** একই হোস্ট OS-এর Kernel শেয়ার করে হালকা **Container**-এর ভেতরে অ্যাপ ও তার প্রয়োজনীয় লাইব্রেরি প্যাকেজ করে। আর **Docker Hub** হলো সেই তৈরি করা কন্টেইনার ইমেজ রাখার ক্লাউড স্টোর (যেমন কোডের জন্য GitHub)। **উদাহরণ:** "আমার পিসিতে চলে কিন্তু সার্ভারে চলে না"—এই সমস্যা দূর করতে Docker দিয়ে অ্যাপ প্যাকেজ করে Docker Hub-এ রাখা হয়, সেখান থেকে সার্ভার `docker pull` করে চালিয়ে দেয়।

> **অন্যান্য অপশনের কাজ:**
> * **Virtual machine vs Container:** VM পুরো হার্ডওয়্যার ও আলাদা OS ভার্চুয়ালাইজ করে; Docker শুধু অ্যাপ ও তার পরিবেশকে আলাদা (Isolate) করে।
> * **Programming language / Firewall:** Docker কোনো প্রোগ্রামিং ভাষা বা ফায়ারওয়াল নয়।

---

<span style="color: #1D4ED8;">**Q27. What is the primary purpose of Kubernetes?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Database normalization
* B. Source code compilation
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Container orchestration**</span>
* D. Network encryption

> **ব্যাখ্যা:** ১-২টি Docker কন্টেইনার হাতে চালানো সহজ, কিন্তু যখন শত শত কন্টেইনার একাধিক সার্ভারে চলে, তখন সেগুলোকে স্বয়ংক্রিয়ভাবে চালু, বন্ধ, স্কেল ও মনিটর করার জন্য **Kubernetes (K8s)** ব্যবহৃত হয়—একে **Container Orchestration** বলে। **উদাহরণ:** অর্কেস্ট্রার কন্ডাক্টর যেমন সব বাদ্যযন্ত্রীর মধ্যে সমন্বয় করেন, Kubernetes তেমনি ট্রাফিক বাড়লে কন্টেইনার সংখ্যা বাড়ায় এবং কোনো কন্টেইনার ক্র্যাশ করলে নিজেই নতুনটি চালু করে।

> **অন্যান্য অপশনের কাজ:**
> * **Database normalization:** ডেটা ডুপ্লিকেসি কমাতে DBMS-এ টেবিল ডিজাইন করার নিয়ম।
> * **Source code compilation:** প্রোগ্রামিং কোডকে মেশিন কোডে রূপান্তর করা (যেমন `gcc`)।
> * **Network encryption:** নেটওয়ার্কের ডেটা গোপন করা (যেমন TLS/IPsec)।

---

<span style="color: #1D4ED8;">**Q28. .NET can be used in the following:**</span> *[16. SO (IT) - September’2021]*
* A. Development of Desktop Applications
* B. Development of Micro services and containers
* C. Development of Cloud Applications
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. All of the above statements are true**</span>

> **ব্যাখ্যা:** আধুনিক **.NET** (ক্রস-প্ল্যাটফর্ম) দিয়ে Windows ডেস্কটপ সফটওয়্যার (WPF/MAUI), Docker-ভিত্তিক **Microservices & Containers** এবং **Cloud Applications** (যেমন Azure App Service/Functions)—সব ধরনের সফটওয়্যারই তৈরি করা যায়।

---

## Part 4: Data Center, High Availability, Fail-Over & Disaster Recovery (8)

<span style="color: #1D4ED8;">**Q29. Which one of the following is an example of redundancy?**</span> *[28. Combined Bank — Assistant Maintenance Engineer - 2018]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Data center**</span>
* B. Aero plane
* C. Motor Car
* D. None of this

> **ব্যাখ্যা:** **Redundancy** মানে হলো একটি গুরুত্বপূর্ণ অংশ নষ্ট হলে যেন কাজ বন্ধ না হয় সেজন্য অতিরিক্ত ব্যাকআপ ব্যবস্থা রাখা। **Data Center** এর উৎকৃষ্ট উদাহরণ—এখানে ডুয়াল পাওয়ার সাপ্লাই (UPS + জেনারেটর), একাধিক ISP ইন্টারনেট, ব্যাকআপ কুলিং ও রিডান্ড্যান্ট সার্ভার থাকে। **উদাহরণ:** ডেটা সেন্টারের মূল বিদ্যুৎ চলে গেলে সাথে সাথে UPS ও জেনারেটর চালু হয়ে সার্ভার সচল রাখে।

---

<span style="color: #1D4ED8;">**Q30. What are the physical security measures in a data center to prevent data hacking?**</span> *[4. Senior Officer (IT)-25.07.2026]*
* A. Encryption and Firewall
* B. Data backup and RAID configuration
* C. Antivirus and Password policy
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Fingerprint-based access control and CCTV surveillance**</span>

> **ব্যাখ্যা:** **Physical Security** বলতে সার্ভার রুম বা ডেটা সেন্টারে সরাসরি মানুষ প্রবেশ করে যেন সার্ভার চুরি বা পেনড্রাইভ লাগিয়ে ডেটা হ্যাক করতে না পারে, সেজন্য বায়োমেট্রিক লক (Fingerprint), নিরাপত্তা প্রহরী ও CCTV ক্যামেরা বসানো বোঝায়।

> **অন্যান্য অপশনের কাজ:**
> * **Encryption & Firewall / Antivirus & Password policy:** এগুলো ডিজিটাল বা **Logical/Technical Security** (সফটওয়্যার ও নেটওয়ার্ক লেভেলের সুরক্ষা)।
> * **Data backup & RAID:** এগুলো ডেটা হারানো ঠেকাতে **Availability / Fault Tolerance** ব্যবস্থা।

---

<span style="color: #1D4ED8;">**Q31. A system connects a server, two clients and printer via LAN. Only one of the two clients needs to be in operation and LAN availability is 1. If server, each client, and printer availability are $a$, $b$, and $c$ respectively, what is the system availability?**</span> *[23. AME(IT)- Sonali, Janata & RAKUB- 2020]*
* A. $abc$
* B. $ab^2c$
* C. $a(1-b)^2c$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. $a(1-(1-b)^2)c$**</span>

> **ব্যাখ্যা:** এখানে **Server ($a$)** ও **Printer ($c$)** একটাই করে আছে (Series), তাই দুটিই সচল থাকতে হবে ($a \times c$)। কিন্তু **Client** ২টি সমান্তরালে (Parallel/Redundant) আছে—যেকোনো ১টি চালু থাকলেই চলবে। ১টি ক্লায়েন্ট নষ্ট থাকার সম্ভাবনা $(1-b)$, তাই দুটিই একসাথে নষ্ট থাকার সম্ভাবনা $(1-b)^2$। অতএব অন্তত ১টি ক্লায়েন্ট সচল থাকার সম্ভাবনা $1-(1-b)^2$। সুতরাং মোট সিস্টেম অ্যাভেইলেবিলিটি = $a(1-(1-b)^2)c$। **উদাহরণ:** প্রতিটি ক্লায়েন্ট $90\%$ ($0.9$) সময় ভালো থাকলে, দুটি একসাথে নষ্ট থাকার সম্ভাবনা $0.1^2 = 0.01$, অর্থাৎ রিডান্ড্যান্সির কারণে ক্লায়েন্ট অংশের সচলতা বেড়ে $99\%$ ($0.99$) হয়ে যায়!

> **অন্যান্য অপশনের কাজ:**
> * **$abc$:** যদি মাত্র ১টি ক্লায়েন্ট থাকত।
> * **$ab^2c$:** যদি কাজ করার জন্য দুটি ক্লায়েন্টই **একসাথে** সচল থাকা বাধ্যতামূলক হতো।

---

<span style="color: #1D4ED8;">**Q32. Which of the following is an example of a fail-safe concept for improving the security and reliability of an information system?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. Even when the user performs an incorrect operation, a problem does not occur in the system.
* B. Even when there is a partial system fault, the required functions of the overall system are maintained.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. When a device configuring the system fails, damage can be minimized by enabling the system to stop safely.**</span>
* D. When a system failure occurs, processing is continued by switching to a standby system.

> **ব্যাখ্যা:** **Fail-safe** নীতি অনুযায়ী সিস্টেমে কোনো ত্রুটি হলে বড় ক্ষতি বা নিরাপত্তাহীনতা ঠেকাতে সিস্টেমটি নিরাপদভাবে বন্ধ (Safe State) হয়ে যায়। **উদাহরণ:** ফায়ারওয়াল ক্র্যাশ করলে বাইরের সব ট্রাফিক খোলা না রেখে বরং সব ট্রাফিক ব্লক করে দেওয়া (Fail-close), অথবা ট্রাফিক সিগন্যাল নষ্ট হলে সব দিকে লাল বাতি জ্বলে থাকা।

> **অন্যান্য অপশনের কাজ:**
> * **অপশন A (Fool-proof):** ইউজার ভুল বাটন চাপলেও সিস্টেম যেন ক্র্যাশ না করে (যেমন ডিলিটের আগে "Are you sure?" জিজ্ঞাসা করা)।
> * **অপশন B (Fail-soft):** একটি অংশ নষ্ট হলেও গতি বা সুবিধা কিছুটা কমিয়ে মূল কাজ চালু রাখা।
> * **অপশন D (Fail-over):** মূল সার্ভার নষ্ট হলে সাথে সাথে ব্যাকআপ সার্ভারে সুইচ করা।

---

<span style="color: #1D4ED8;">**Q33. Which of the following describes a fail-over system?**</span> *[9. Senior Officer IT - Octber’2025]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. When a device fails, the system automatically switches to another standby system.**</span>
* B. The system can detect and correct single-bit memory errors.
* C. The system can perform rollback recovery after transaction failure
* D. The system stops safely to avoid further damage.

> **ব্যাখ্যা:** **Fail-over** হলো এমন একটি ব্যবস্থা যেখানে মূল সার্ভার বা নেটওয়ার্ক লিংক হঠাৎ বিকল হলে মানুষের হস্তক্ষেপ ছাড়াই স্বয়ংক্রিয়ভাবে ব্যাকআপ/স্ট্যান্ডবাই সিস্টেম দায়িত্ব নিয়ে নেয়। **উদাহরণ:** ব্যাংকের প্রাইমারি ডেটাবেজ সার্ভার বন্ধ হলে কয়েক সেকেন্ডের মধ্যে স্ট্যান্ডবাই সার্ভারে কানেকশন চলে যাওয়া।

> **অন্যান্য অপশনের কাজ:**
> * **Single-bit memory errors (B):** এটি **ECC RAM**-এর কাজ।
> * **Rollback recovery (C):** এটি ডেটাবেজের **ACID (Atomicity)** প্রোপার্টির কাজ।
> * **Stops safely (D):** এটি **Fail-safe** ডিজাইনের কাজ।

---

<span style="color: #1D4ED8;">**Q34. Which disaster recovery site is ready to operate with minimal delay? / appropriate description of a hot site?**</span> *[Latest: AME (Combined Bank - 27.11.2026) & 9. Senior Officer IT - Octber’2025]*
* A. A shared site prepared for loading backup data and programs after failure (Cold/Shared)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. A standby site updated in real time via network, allowing immediate resumption (Hot site)**</span>
* C. A spare site prepared beforehand where hardware and backups are loaded manually
* D. A spare site with hardware only, backups restored when failure occurs (Warm site)

> **ব্যাখ্যা:** **Hot Site** হলো একটি পূর্ণাঙ্গ ডুপ্লিকেট ডেটা সেন্টার, যেখানে সার্ভার, সফটওয়্যার ও মূল ডেটাবেজের রিয়েল-টাইম কপি সবসময় চালু থাকে। ভূমিকম্প বা আগুনে মূল ডেটা সেন্টার নষ্ট হলে ন্যূনতম সময়ে (Minimal Delay) Hot Site থেকে পুরো ব্যাংকিং কার্যক্রম চালানো যায়। **উদাহরণ:** ঢাকার মূল ডেটা সেন্টারের পাশাপাশি যশোরে রিয়েল-টাইম সিংক করা Hot Site রাখা।

> **অন্যান্য অপশনের কাজ:**
> * **Cold Site (অপশন A/C):** শুধু ফাঁকা ঘর, বিদ্যুৎ ও এসি থাকে; দুর্যোগের পর সার্ভার কিনে এনে বসাতে দিন বা সপ্তাহ লেগে যায়।
> * **Warm Site (অপশন D):** সার্ভার ও নেটওয়ার্ক বসানো থাকে, তবে সর্বশেষ ব্যাকআপ ডেটা রিস্টোর করতে কয়েক ঘণ্টা সময় লাগে।

---

<span style="color: #1D4ED8;">**Q35. Which type of backup can preserve a point-in-time view of a system or data?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. Differential Backup
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Snapshot**</span>
* C. Incremental Backup
* D. Full Backup

> **ব্যাখ্যা:** **Snapshot** হলো একটি ভার্চুয়াল মেশিন বা স্টোরেজের কোনো **নির্দিষ্ট মুহূর্তের (Point-in-time)** হুবহু প্রতিচ্ছবি। সার্ভার আপডেট করার আগে Snapshot নিয়ে রাখলে আপডেটে কোনো সমস্যা হলে কয়েক সেকেন্ডেই আগের অবস্থায় ফিরে আসা যায়। **উদাহরণ:** গেম খেলার সময় বস ফাইটের আগে "Quick Save" দেওয়ার মতো!

> **অন্যান্য অপশনের কাজ:**
> * **Full Backup:** সব ফাইলের সম্পূর্ণ কপি নেওয়া (সময় ও স্পেস বেশি লাগে)।
> * **Incremental Backup:** শেষ যেকোনো ব্যাকআপের পর শুধু নতুন/পরিবর্তিত ফাইল নেওয়া।
> * **Differential Backup:** শেষ Full ব্যাকআপের পর থেকে সব পরিবর্তিত ফাইল নেওয়া।

---

<span style="color: #1D4ED8;">**Q36. Among different types of backup methods, which of the following is incremental backup?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. All files are backed up regardless of update information, and that information is left unchanged
* B. All files are backed up regardless of update information, and that information is reset
* C. Only files marked as updated are backed up, and the update information is left unchanged
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Only files marked as updated are backed up, and the update information is reset.**</span>

> **ব্যাখ্যা:** **Incremental Backup**-এ কেবল শেষ ব্যাকআপের পর থেকে পরিবর্তিত ফাইলগুলোই ব্যাকআপ নেওয়া হয় এবং "পরিবর্তিত" চিহ্নটি (Archive bit) রিসেট করে দেওয়া হয়, যাতে পরের দিন আর ওই একই ফাইল ব্যাকআপ নিতে না হয়। **উদাহরণ:** রবিবার Full Backup নেওয়ার পর সোমবার শুধু সোমবারের নতুন ফাইল, আর মঙ্গলবার শুধু মঙ্গলবারের নতুন ফাইল নেওয়া হয়।

> **অন্যান্য অপশনের কাজ:**
> * **অপশন B (Full Backup):** সব ফাইল ব্যাকআপ নেয় এবং update bit রিসেট করে।
> * **অপশন C (Differential Backup):** শেষ Full ব্যাকআপের পর পরিবর্তিত সব ফাইল নেয় কিন্তু bit রিসেট করে না (তাই মঙ্গলবার সোমবার+মঙ্গলবার দুটোই নেয়)।
> * **অপশন A (Copy Backup):** সব ফাইল কপি করে, তবে নিয়মিত ব্যাকআপের bit পরিবর্তন করে না।

---

## Part 5: Cloud Computing, Migration & Distributed Architecture (15)

<span style="color: #1D4ED8;">**Q37. What is "Cloud Storage"?**</span> *[8. Officer IT-2026]*
* A. Storing data on your local hard drive
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Storing data on the internet servers managed by a provider**</span>
* C. Storing data on a CD-ROM
* D. Printing data on paper

> **ব্যাখ্যা:** নিজের কম্পিউটার বা পেনড্রাইভে ফাইল না রেখে ইন্টারনেটের মাধ্যমে কোনো সার্ভিস প্রোভাইডারের নিরাপদ ডেটা সেন্টারে ফাইল সংরক্ষণ করাকে **Cloud Storage** বলে—যাতে যেকোনো জায়গা থেকে যেকোনো ডিভাইসে ফাইল পাওয়া যায়। **উদাহরণ:** Google Drive, Microsoft OneDrive, Dropbox, Amazon S3।

> **অন্যান্য অপশনের কাজ:**
> * **Local hard drive / CD-ROM:** এগুলো Local বা Offline স্টোরেজ (ডিভাইস নষ্ট হলে বা সাথে না থাকলে পাওয়া যায় না)।

---

<span style="color: #1D4ED8;">**Q38. Which service(s) is/are related with Cloud Computing?**</span> *[35. Janata Bank — AEO-(IT) - 2015]*
* A. SaaS
* B. PaaS
* C. IaaS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. All of these**</span>

> **ব্যাখ্যা:** ক্লাউড কম্পিউটিংয়ের তিনটি মূল স্তর বা সার্ভিস মডেল হলো **IaaS** (Infrastructure), **PaaS** (Platform) ও **SaaS** (Software)। **উদাহরণ (গাড়ি ভাড়ার সাথে তুলনা):** নিজের গাড়ি কেনা = On-premise; গাড়ি ভাড়া করে নিজে চালানো = **IaaS**; ট্যাক্সি ভাড়া করে গন্তব্যে যাওয়া = **PaaS**; আর বাসের টিকিট কেটে সিটে বসে যাওয়া = **SaaS**।

---

<span style="color: #1D4ED8;">**Q39. Which one is not a layer of cloud computing?**</span> *[21. AE(IT)- Sonali, Janata & RAKUB- 2020 & 24. Officer(IT) - 2020]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Computing as a service (CaaS)**</span>
* B. Infrastructure as a service (IaaS)
* C. Platform as a service (PaaS)
* D. Software as a service (SaaS)

> **ব্যাখ্যা:** ক্লাউড কম্পিউটিংয়ের স্বীকৃত তিনটি সার্ভিস লেয়ার হলো **IaaS, PaaS ও SaaS**; **Computing as a Service (CaaS)** কোনো স্ট্যান্ডার্ড ক্লাউড লেয়ার নয় (যদিও কখনো কখনো Containers as a Service বোঝাতে CaaS ব্যবহৃত হয়)।

---

<span style="color: #1D4ED8;">**Q40. Which cloud service model provides virtual machines, storage, and networking resources on demand?**</span> *[1. Combined Bank (AP)-31.10.2026 & 2. ANE/ANSE-25109 (BSCS)-16.10.2026 & 3. Officer (IT)-27.07.2026]*
* A. Software as a Service (SaaS)
* B. Platform as a Service (PaaS)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Infrastructure as a Service (IaaS)**</span>
* D. Database as a Service (DBaaS)

> **ব্যাখ্যা:** **IaaS** মডেলে ক্লাউড প্রোভাইডার শুধু ভার্চুয়াল হার্ডওয়্যার (VM, ডিস্ক, নেটওয়ার্ক) ভাড়া দেয়; ইউজার নিজেই তাতে OS, সফটওয়্যার ও সিকিউরিটি কনফিগার করে। **উদাহরণ:** AWS EC2, Azure Virtual Machines, Google Compute Engine।

> **অন্যান্য অপশনের কাজ:**
> * **PaaS:** শুধু ডেভেলপারকে কোড চালানোর পরিবেশ দেয়, OS বা সার্ভার সামলাতে হয় না (যেমন Heroku, Google App Engine)।
> * **SaaS:** সরাসরি ব্যবহারযোগ্য সফটওয়্যার (যেমন Gmail, Zoom)।
> * **DBaaS:** সার্ভার ম্যানেজ করা ছাড়াই রেডিমেড ম্যানেজড ডেটাবেজ সেবা (যেমন Amazon RDS)।

---

<span style="color: #1D4ED8;">**Q41. Which of the following is an example of Software as a Service (SaaS)?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Amazon EC2
* B. Azure Virtual Machines
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Microsoft 365**</span>
* D. Physical server hosting

> **ব্যাখ্যা:** **Microsoft 365** (অনলাইন Word, Excel, Outlook, Teams) ব্রাউজার বা অ্যাপ দিয়ে কোনো সার্ভার ম্যানেজ করা ছাড়াই সরাসরি সাবস্ক্রিপশনে ব্যবহার করা যায়—তাই এটি **SaaS**।

> **অন্যান্য অপশনের কাজ:**
> * **Amazon EC2 & Azure Virtual Machines:** এগুলো ভার্চুয়াল সার্ভার দেয়, অর্থাৎ **IaaS**।
> * **Physical server hosting:** ক্লাউডের আগের যুগের ডেডিকেটেড হার্ডওয়্যার ভাড়া।

---

<span style="color: #1D4ED8;">**Q42. Which of the following will not be treated as a cloud service?**</span> *[13. Nuclear Power Plant (NPCBL) - 2022/2023]*
* A. VM rented from OpenStack-based organization
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. A mobile connecting to weather and map services**</span>
* C. A LMS service taken from a free service provider
* D. A web portal hosted for Public Service Commission

> **ব্যাখ্যা:** **OpenStack VM** (IaaS), অনলাইন **LMS** (SaaS) ও হোস্টেড ওয়েব পোর্টাল ক্লাউড সার্ভিস; কিন্তু মোবাইলে আবহাওয়া বা ম্যাপ দেখা হলো সাধারণ এন্ড-ইউজার অ্যাপ ব্যবহার করা, যা কোনো এন্টারপ্রাইজ ক্লাউড রিসোর্স প্রোভিশনিং সার্ভিস হিসেবে গণ্য হয় না।

---

<span style="color: #1D4ED8;">**Q43. Which of the following is Cloud Platform by Microsoft?**</span> *[35. Janata Bank — AEO-(IT) - 2015]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Azure**</span>
* B. AWS
* C. Cloudera
* D. OpenStack

> **ব্যাখ্যা:** **Microsoft Azure** হলো মাইক্রোসফটের পাবলিক ক্লাউড প্ল্যাটফর্ম।

> **অন্যান্য অপশনের কাজ:**
> * **AWS (Amazon Web Services):** Amazon-এর ক্লাউড প্ল্যাটফর্ম।
> * **Cloudera:** Big Data ও Hadoop বিশ্লেষণের এন্টারপ্রাইজ প্ল্যাটফর্ম।
> * **OpenStack:** নিজস্ব ডেটা সেন্টারে প্রাইভেট ক্লাউড (IaaS) বানানোর ওপেন-সোর্স সফটওয়্যার।

---

<span style="color: #1D4ED8;">**Q44. Which of the following web service can be controlled by AWS Manager cloud app from an iPhone?**</span> *[25. AP- Probashi Kallyan Bank-September'2019]*
* A. EC2
* B. ELB
* C. SQS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. All of these**</span>

> **ব্যাখ্যা:** AWS মোবাইল কনসোল অ্যাপের মাধ্যমে ক্লাউডের প্রধান সার্ভিসগুলো পরিচালনা করা যায়: **EC2** (Elastic Compute Cloud — ভার্চুয়াল সার্ভার), **ELB** (Elastic Load Balancer — ট্রাফিক বণ্টনকারী) এবং **SQS** (Simple Queue Service — মেসেজ কিউ সার্ভিস)। **উদাহরণ:** অফিসে না থেকেও ফোন থেকে ট্রাফিক বেড়ে যাওয়া দেখে নতুন EC2 সার্ভার চালু করা বা ELB হেলথ-চেক করা।

---

<span style="color: #1D4ED8;">**Q45. Machine learning is a feature of cloud computing? True or False.**</span> *[12. BCC-AP - 2023]*
<span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**Answer: True**</span>

> **ব্যাখ্যা:** বর্তমান সব বড় ক্লাউড প্রোভাইডার **MLaaS (Machine Learning as a Service)** দেয়—যেখানে নিজের দামী GPU না কিনেই ক্লাউডে AI/ML মডেল ট্রেন ও রান করা যায়। **উদাহরণ:** AWS SageMaker, Google Cloud Vertex AI, Azure ML।

---

<span style="color: #1D4ED8;">**Q46. The main threat of Cloud based provisioning is:**</span> *[30. ICB (AP) - 2017 & 32. Sonali Bank AE - 2016]*
* A. Cost
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Security**</span>
* C. Virtualization
* D. All of the above

> **ব্যাখ্যা:** ক্লাউডে ডেটা ও সার্ভার অন্য প্রোভাইডারের ডেটা সেন্টারে থাকে বলে ব্যাংক ও প্রতিষ্ঠানের জন্য সবচেয়ে বড় উদ্বেগ হলো **Security** (ডেটা ফাঁস, ভুল অ্যাক্সেস কনফিগারেশন, বা শেয়ার্ড এনভায়রনমেন্ট ঝুঁকি)।

> **অন্যান্য অপশনের কাজ:**
> * **Cost:** ক্লাউডে সাধারণত খরচ কমে (Pay-as-you-go), এটি মূল নিরাপত্তা হুমকি নয়।
> * **Virtualization:** এটি ক্লাউডের মূল ভিত্তি প্রযুক্তি, কোনো হুমকি নয়।

---

<span style="color: #1D4ED8;">**Q47. Which concept refers to the ability to move applications between cloud environments with minimal modification?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Scalability
* B. Availability
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Portability**</span>
* D. Observability

> **ব্যাখ্যা:** **Cloud Portability** মানে কোনো একটি ক্লাউড ভেন্ডরের কাছে আটকে না পড়ে (Vendor Lock-in এড়িয়ে) ন্যূনতম পরিবর্তনে অ্যাপকে AWS থেকে Azure বা নিজস্ব সার্ভারে সরিয়ে নেওয়ার সক্ষমতা। **উদাহরণ:** Docker ও Kubernetes ব্যবহার করলে একই অ্যাপ সহজেই যেকোনো ক্লাউডে নেওয়া যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Scalability:** ইউজার বাড়লে রিসোর্স বাড়ানো বা কমানো।
> * **Availability:** সিস্টেম ডাউন না হয়ে সচল থাকা।
> * **Observability:** লগ ও মেট্রিক দেখে সিস্টেমের ত্রুটি বা স্বাস্থ্য বোঝা।

---

<span style="color: #1D4ED8;">**Q48. A bank wants to migrate an existing application with minimal code changes. Which migration strategy is most appropriate?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Refactoring
* B. Rebuilding
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Rehosting**</span>
* D. Replacing

> **ব্যাখ্যা:** **Rehosting ("Lift and Shift")** হলো পুরোনো অ্যাপের কোড প্রায় না বদলেই সরাসরি ক্লাউডের ভার্চুয়াল সার্ভারে (VM) তুলে দেওয়া—এটি সবচেয়ে দ্রুত ও কম ঝুঁকিপূর্ণ মাইগ্রেশন কৌশল।

> **অন্যান্য অপশনের কাজ:**
> * **Refactoring:** ক্লাউডের পূর্ণ সুবিধা পেতে অ্যাপের কোড ও আর্কিটেকচার বদলে ফেলা (যেমন Microservices করা)।
> * **Rebuilding:** পুরোনো অ্যাপ ফেলে দিয়ে নতুন করে কোড লেখা।
> * **Replacing:** নিজস্ব অ্যাপ বাদ দিয়ে রেডিমেড **SaaS** সফটওয়্যার কেনা।

---

<span style="color: #1D4ED8;">**Q49. Which architecture allows application components to scale independently? / decomposes an application into small, independently deployable services?**</span> *[Latest: AME (Combined Bank - 27.11.2026) & 1. Combined Bank (AP)-31.10.2026 & 2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. Monolithic architecture
* B. Two-tier architecture
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Microservices architecture**</span>
* D. Multi-tier architecture

> **ব্যাখ্যা:** **Microservices Architecture**-এ বড় একটি সফটওয়্যারকে ছোট ছোট আলাদা সার্ভিসে ভাগ করা হয় (যেমন User, Cart, Payment), ফলে যে সার্ভিসে চাপ বেশি শুধু সেটিকে আলাদাভাবে স্কেল ও আপডেট করা যায়। **উদাহরণ:** ঈদের কেনাকাটায় Payment ও Order অংশে চাপ বাড়লে শুধু ওই দুটি মাইক্রোসার্ভিসের সার্ভার বাড়ানো যায়, পুরো অ্যাপ বদলাতে হয় না।

> **অন্যান্য অপশনের কাজ:**
> * **Monolithic architecture:** সব ফিচার একটাই বড় কোড ও প্রসেসে থাকে; স্কেল করতে হলে পুরো অ্যাপই ডুপ্লিকেট করতে হয়।
> * **Two-tier / Multi-tier:** ক্লায়েন্ট-সার্ভার বা Presentation-Logic-Database স্তরে ভাগ করা, কিন্তু সার্ভিসগুলো সাধারণত একত্রেই ডিপ্লয় হয়।

---

<span style="color: #1D4ED8;">**Q50. Which technique distributes database data across multiple nodes?**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. Normalization
* B. Caching
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Sharding**</span>
* D. Indexing

> **ব্যাখ্যা:** **Sharding** (Horizontal Partitioning) হলো বিশাল ডেটাবেজের সারি (rows) ভাগ করে একাধিক আলাদা সার্ভারে (Nodes) রাখা, যাতে একটি সার্ভারের ওপর চাপ না পড়ে। **উদাহরণ:** দেশের ১০ কোটি মোবাইল ব্যাংকিং গ্রাহকের মধ্যে A–M নামের গ্রাহকদের Server-1-এ এবং N–Z গ্রাহকদের Server-2-এ রাখা।

> **অন্যান্য অপশনের কাজ:**
> * **Normalization:** ডেটার পুনরাবৃত্তি (redundancy) কমাতে টেবিলকে নিয়ম মেনে ভাগ করা।
> * **Caching:** দ্রুত পাওয়ার জন্য ঘনঘন পড়া ডেটা RAM-এ (যেমন Redis) রাখা।
> * **Indexing:** বইয়ের সূচিপত্রের মতো ডেটাবেজে দ্রুত রেকর্ড খুঁজে পেতে সাহায্য করে।

---

<span style="color: #1D4ED8;">**Q51. A distributed store keeps serving requests on both sides of a network partition. According to the CAP theorem, which property is sacrificed?**</span> *[1. Combined Bank (AP)-31.10.2026]*
* A. Partition tolerance
* B. Availability
* C. Latency
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Consistency**</span>

> **ব্যাখ্যা:** **CAP Theorem** বলে—একটি ডিস্ট্রিবিউটেড ডেটাবেজে **Consistency (সব নোডে একই সর্বশেষ ডেটা)**, **Availability (সবসময় উত্তর দেওয়া)** এবং **Partition Tolerance (নেটওয়ার্ক ভাগ হলেও চলা)**—এই ৩টির মধ্যে নেটওয়ার্ক বিচ্ছিন্ন (**P**) হলে একসাথে **C** অথবা **A** যেকোনো একটিই রাখা যায়। এখানে উভয় দিক রিকোয়েস্ট নিচ্ছে (**A** বজায় আছে), তাই **Consistency (C)** ত্যাগ করতে হবে। **উদাহরণ:** ঢাকা ও চট্টগ্রামের ডেটাবেজ সার্ভারের মাঝের লিংক কেটে গেলে দুটিই কাজ চালিয়ে যাবে (Available), কিন্তু ঢাকার আপডেট সাথে সাথে চট্টগ্রামে না পৌঁছানোয় সাময়িক ডেটা অমিল হতে পারে।

> **অন্যান্য অপশনের কাজ:**
> * **Partition tolerance:** নেটওয়ার্ক বিচ্ছিন্ন হলেও সিস্টেম ভেঙে না পড়া (ডিস্ট্রিবিউটেড সিস্টেমে এটি ছাড়া উপায় নেই)।
> * **Availability:** প্রতিটি রিকোয়েস্টের একটি উত্তর পাওয়া।
> * **Latency:** রিকোয়েস্টের উত্তর পেতে যে সময় লাগে (এটি CAP-এর ৩টি মূল অক্ষরের অংশ নয়)।

---

## Quick Exam Revision Summary (একনজরে সব Server, Virtualization, Data Center & Cloud Concept)

---

### 1. Server Hardware, RAID & Storage Architecture
| Concept / RAID | Core Mechanism & Rule | Practical Example |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**Server Hardware & Bus**</span> | **ECC RAM** = বিট ত্রুটি ধরে ও ঠিক করে; **Hot-swap** = সার্ভার চালু রেখে ডিস্ক বদল; **SMART** = ডিস্ক নষ্টের আগাম সতর্কতা; **SAS** (Serial Attached SCSI) = এন্টারপ্রাইজ সার্ভার স্টোরেজ (SATA/IDE-এর চেয়ে দ্রুত ও নির্ভরযোগ্য)। | কোর ব্যাংকিং সার্ভারে **ECC RAM**, **SAS** ড্রাইভ ও জিরো-ডাউনটাইমে **Hot-swap** SSD। |
| <span style="color: #1D4ED8;">**RAID 0 vs RAID 1**</span> | **RAID 0** = Striping (সর্বোচ্চ গতি, জিরো ব্যাকআপ); **RAID 1** = Mirroring (১ ডিস্ক নষ্ট হলেও সেফ, ৫০% স্পেস)। | গেমিং/টেম্প কাজে **RAID 0**; গুরুত্বপূর্ণ OS/লগ ডিস্কে **RAID 1**। |
| <span style="color: #1D4ED8;">**RAID 5 vs RAID 6**</span> | **RAID 5** = Distributed Parity (ন্যূনতম ৩ ডিস্ক, **১ ডিস্ক সেফ**); **RAID 6** = Dual Parity (ন্যূনতম ৪ ডিস্ক, **২ ডিস্ক সেফ**)। | ফাইল সার্ভারে কম খরচে নিরাপত্তা ও স্পেসের জন্য **RAID 5**। |
| <span style="color: #1D4ED8;">**RAID 10 (1+0)**</span> | Striping + Mirroring (দ্রুত গতি + উচ্চ নিরাপত্তা); Usable = $(N \times \text{Size})/2$। | ৪টি `2 TB` ডিস্কে **RAID 10** করলে Usable Capacity = $8/2 = \mathbf{4\text{ TB}}$। |

---

### 2. Server Services, Virtualization & Containers
| Technology | Key Function & Distinction | Practical Example |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**DHCP & Mail Protocols**</span> | **DHCP (UDP 67/68)** = অটো IP + **Lease Time**; **DORA** = *Discover (Broadcast) $\to$ Offer $\to$ Request $\to$ Acknowledge*; **Relay Agent** = ভিন্ন নেটওয়ার্কে DHCP পাঠানো; **SMTP (25)** = মেইল পাঠানো; **POP3/IMAP** = মেইল পড়া। | রাউটার/সার্ভার **DORA** প্রক্রিয়ায় পিসিকে ২৪ ঘণ্টার জন্য IP লিজ দেয়। |
| <span style="color: #1D4ED8;">**DNS & Web Servers**</span> | **DNS (Port 53)** = Lookup: *Resolver $\to$ Root $\to$ TLD $\to$ Authoritative*; **TTL** = ক্যাশ সময়; Records: **`A`** (IPv4), **`MX`** (Mail), **`CNAME`** (Alias), **`PTR`** (Reverse); **Nginx** = Web + Reverse Proxy; **DMZ** = Perimeter Network; **CDN** = Edge Server। | `www.psc.gov.bd` খুলতে ব্রাউজার আগে **DNS** থেকে **`A`** রেকর্ডে IP নেয়। |
| <span style="color: #1D4ED8;">**Active Directory & Admin**</span> | **Active Directory (Microsoft)** = Authentication + Authorization; **Domain Controller (DC)** = AD ডেটাবেজ রাখে; **Kerberos** = নিরাপদ লগইন; **Forest** = শীর্ষ স্তর; **Group Policy** = কেন্দ্রীয় নিয়ম; **SSH (Key-based)** = Linux CLI। | ব্যাংকের সব ইউজার লগইন ও পারমিশন **Domain Controller** ও **Kerberos** নিয়ন্ত্রণ করে। |
| <span style="color: #1D4ED8;">**Hypervisor (Type 1 vs 2)**</span> | **VMM / Hypervisor:** **Type 1 (Bare-metal)** = সরাসরি হার্ডওয়্যারে (VMware ESXi, Hyper-V, Xen); **Type 2 (Hosted)** = OS-এর ওপর (VirtualBox, VMware Workstation); **VDI** = Desktop Virtualization; **SDN/VLAN** = Network Virtualization। | ডেটা সেন্টারে **ESXi (Type 1)**; নিজের ল্যাপটপে ল্যাব করতে **VirtualBox (Type 2)**। |
| <span style="color: #1D4ED8;">**Docker, JVM & Kubernetes**</span> | **Docker** = OS-level Virtualization (সব কন্টেইনার **একই OS Kernel** শেয়ার করে); **Kubernetes** = Container Orchestration; **JVM** = Java পোর্টেবল পরিবেশ। | Docker Hub থেকে ইমেজ নিয়ে **Kubernetes** দিয়ে অটো-স্কেলিং চালানো। |

---

### 3. Data Center, Disaster Recovery & Cloud Computing
| Concept | Key Rule & Comparison | Practical Example |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**Data Center Tiers & Infra**</span> | **Tier 1** (`99.671%`), **Tier 2** (`99.741%`), **Tier 3** (`99.982%`, *Concurrently Maintainable*), **Tier 4** (`99.995%`, সর্বোচ্চ Uptime); **Ideal PUE** = `1.0`; **1U** = `1.75 inch`; **DCIM** = ইনফ্রা ম্যানেজমেন্ট; **UPS** = পাওয়ার ব্যাকআপ; **Colocation** = ভাড়া করা র‍্যাক স্পেস। | ব্যাংকের Tier-3/4 ডেটা সেন্টারে ডুয়াল পাওয়ার ও **UPS** থাকে, যেখানে `1U` র‍্যাক সার্ভার বসে। |
| <span style="color: #1D4ED8;">**Scaling & Availability**</span> | **Vertical Scaling (Scale-Up)** = একই সার্ভারে RAM/CPU বাড়ানো; **Horizontal Scaling (Scale-Out)** = নতুন সার্ভার যোগ করা; **Parallel Availability** = $1-(1-b)^n$। | ১টি সার্ভারে RAM 16$\to$64 GB করা **Vertical**; ১টির বদলে ৪টি সার্ভার বসানো **Horizontal**। |
| <span style="color: #1D4ED8;">**Fail-safe, Fail-over & DR**</span> | **Fail-safe** = নিরাপদে বন্ধ; **Fail-over** = স্ট্যান্ডবাই সুইচ; **Hot Site** = রিয়েল-টাইম DR; **Snapshot** = Point-in-time কপি; **Incremental** = পরিবর্তিত ফাইল + bit reset। | প্রাইমারি ডাউনে **Hot Site**-এ **Fail-over**; আপডেটের আগে **Snapshot**। |
| <span style="color: #1D4ED8;">**Cloud Models & Hybrid**</span> | **IaaS** (EC2/VM), **PaaS** (OpenShift/Azure App), **SaaS** (M365); **Hybrid Cloud** = Public + Private Cloud; প্রধান সুবিধা **Cost Saving**, প্রধান সীমাবদ্ধতা **Good Internet**; ভিত্তি হলো **Virtualization**। | গোপন কোর ডেটা **Private Cloud**-এ ও পাবলিক ওয়েবসাইট **Public Cloud**-এ রাখা = **Hybrid Cloud**। |
| <span style="color: #1D4ED8;">**Migration & Distributed**</span> | **Rehosting** = Lift & Shift; **Portability** = ক্লাউড বদলের ক্ষমতা; **Microservices** = স্বাধীন সার্ভিস; **Sharding** = ডেটাবেজ নোডে ভাগ; **CAP Theorem** = পার্টিশনে **AP** রাখলে **Consistency** ছাড়। | পেমেন্ট সার্ভিস আলাদা স্কেল (**Microservices**); গ্রাহক ডেটা ২ সার্ভারে ভাগ (**Sharding**)। |




---

# Mock Test (Q1–Q60)

### Mock Part A: Virtualization, Hypervisors & Containers (Q1–Q14)

<span style="color: #1D4ED8;">**Q1. A virtual machine runs on top of a**</span> *[Mock Test]*
* A. router
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. hypervisor**</span>
* C. switch
* D. firewall

> **ব্যাখ্যা:** একটি ফিজিক্যাল সার্ভারের ভেতরে একাধিক **Virtual Machine (VM)** চালাতে হলে মাঝখানে **Hypervisor** সফটওয়্যার থাকতে হয়, যা CPU, RAM ও ডিস্ক ভাগ করে VM-গুলোকে চালায়। **উদাহরণ:** আপনার ল্যাপটপে VirtualBox (Hypervisor) ইনস্টল করে তার ওপর Ubuntu বা Windows 11 ভার্চুয়াল মেশিন চালানো।


> **অন্যান্য অপশনের কাজ:**
> * **Router:** এক নেটওয়ার্ক থেকে অন্য নেটওয়ার্কে (যেমন বাসা থেকে ইন্টারনেটে) ডেটা প্যাকেট পাঠায়।
> * **Switch:** একই LAN-এর ভেতরে একাধিক কম্পিউটার ও সার্ভারকে যুক্ত করে।
> * **Firewall:** নেটওয়ার্ক ট্রাফিক ফিল্টার করে অননুমোদিত প্রবেশ আটকায়।

---

<span style="color: #1D4ED8;">**Q2. Another name of hypervisor is**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. VMM**</span>
* B. DNS
* C. BMS
* D. DMZ

> **ব্যাখ্যা:** **Hypervisor**-এর আরেক নাম **VMM (Virtual Machine Monitor)**, কারণ এটি সব ভার্চুয়াল মেশিনের রিসোর্স ও চলাচল মনিটর এবং নিয়ন্ত্রণ করে।

> **অন্যান্য অপশনের কাজ:**
> * **DNS (Domain Name System):** ডোমেইন নামকে IP ঠিকানায় রূপান্তর করে।
> * **BMS (Building/Battery Management System):** ডেটা সেন্টার বা ভবনের পাওয়ার/ব্যাটারি/কুলিং মনিটর করে।
> * **DMZ (Demilitarized Zone):** পাবলিক সার্ভার রাখার জন্য LAN ও ইন্টারনেটের মাঝের সুরক্ষিত নেটওয়ার্ক জোন।

---

<span style="color: #1D4ED8;">**Q3. A bare-metal hypervisor is also called**</span> *[Mock Test]*
* A. Type 2 hypervisor
* B. Hosted hypervisor
* C. Guest hypervisor
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Type 1 hypervisor**</span>

> **ব্যাখ্যা:** **Type 1 (Bare-metal) Hypervisor** কোনো মাঝের OS (যেমন Windows) ছাড়াই সরাসরি ফিজিক্যাল সার্ভারের হার্ডওয়্যারের ওপর ইনস্টল হয়, ফলে গতি ও নিরাপত্তা সর্বোচ্চ থাকে। **উদাহরণ:** ব্যাংকের ডেটা সেন্টারে সরাসরি সার্ভারে **VMware ESXi** বা **KVM** বসানো।

> **অন্যান্য অপশনের কাজ:**
> * **Type 2 / Hosted hypervisor:** এটি Windows বা Linux OS-এর ওপর সাধারণ অ্যাপের মতো ইনস্টল হয় (যেমন VirtualBox)।
> * **Guest hypervisor:** এটি কোনো স্ট্যান্ডার্ড শ্রেণিবিভাগ নয় (ভেতরে চলা OS-কে **Guest OS** বলে)।

---

<span style="color: #1D4ED8;">**Q4. Which one is a Type 2 hypervisor?**</span> *[Mock Test]*
* A. VMware ESXi
* B. Microsoft Hyper-V
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Oracle VirtualBox**</span>
* D. Xen

> **ব্যাখ্যা:** **Oracle VirtualBox** একটি **Type 2 (Hosted) Hypervisor**, কারণ এটি চালাতে আগে আপনার পিসিতে Windows, macOS বা Linux অপারেটিং সিস্টেম থাকতে হয়। **উদাহরণ:** শিক্ষার্থী বা ডেভেলপাররা নিজের Windows ল্যাপটপে VirtualBox ইনস্টল করে Linux প্র্যাকটিস করেন।


> **অন্যান্য অপশনের কাজ:**
> * **VMware ESXi, Microsoft Hyper-V & Xen:** এগুলো সব **Type 1 (Bare-metal)** এন্টারপ্রাইজ হাইপারভাইজর, যা সরাসরি সার্ভার হার্ডওয়্যারে চলে।

---

<span style="color: #1D4ED8;">**Q5. Which one is a Type 1 hypervisor?**</span> *[Mock Test]*
* A. VirtualBox
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. VMware ESXi**</span>
* C. VMware Workstation
* D. Parallels

> **ব্যাখ্যা:** **VMware ESXi** সরাসরি সার্ভার হার্ডওয়্যারে ইনস্টল হয় বলে এটি **Type 1 (Bare-metal)** হাইপারভাইজর এবং বড় ডেটা সেন্টারে বহুল ব্যবহৃত।

> **অন্যান্য অপশনের কাজ:**
> * **VirtualBox, VMware Workstation & Parallels:** এগুলো সব **Type 2 (Hosted)** হাইপারভাইজর, যা ডেস্কটপ/ম্যাক OS-এর ওপর চলে।

---

<span style="color: #1D4ED8;">**Q6. The real physical machine in virtualization is called the**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. host**</span>
* B. guest
* C. client
* D. node

> **ব্যাখ্যা:** ভার্চুয়ালাইজেশনে আসল ফিজিক্যাল সার্ভারকে **Host** বলে এবং তার ভেতরে তৈরি হওয়া ভার্চুয়াল মেশিনগুলোকে **Guest** বলে। **উদাহরণ:** একটি বাড়ি হলো **Host**, আর সেই বাড়ির ভেতরে থাকা ভাড়াটিয়া রুমগুলো হলো **Guest**।

> **অন্যান্য অপশনের কাজ:**
> * **Guest:** Host-এর ভেতরে চলা ভার্চুয়াল মেশিন বা Virtual OS।
> * **Client:** যে ডিভাইস সার্ভারের কাছে সেবা চায়।
> * **Node:** নেটওয়ার্ক বা ক্লাস্টারে যুক্ত যেকোনো একটি কম্পিউটার/সার্ভার।

---

<span style="color: #1D4ED8;">**Q7. The main benefit of server virtualization is**</span> *[Mock Test]*
* A. more power use
* B. more cables
* C. bigger rooms
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. better use of hardware**</span>

> **ব্যাখ্যা:** আগে একটি কাজের জন্য আলাদা ফিজিক্যাল সার্ভার রাখলে CPU/RAM-এর মাত্র ১০–১৫% ব্যবহার হতো। ভার্চুয়ালাইজেশন করে ১টি শক্তিশালী সার্ভারে ১০টি VM চালালে হার্ডওয়্যারের সর্বোচ্চ ব্যবহার (**Better use of hardware**) হয় এবং জায়গা, কেবল ও বিদ্যুৎ বাঁচে।

> **অন্যান্য অপশনের কাজ:**
> * **More power use / more cables / bigger rooms:** ভার্চুয়ালাইজেশন বরং সার্ভার সংখ্যা কমিয়ে এগুলো **হ্রাস** করে।

---

<span style="color: #1D4ED8;">**Q8. Combining many storage devices into one pool is**</span> *[Mock Test]*
* A. server virtualization
* B. desktop virtualization
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. storage virtualization**</span>
* D. application virtualization

> **ব্যাখ্যা:** ডেটা সেন্টারে থাকা বিভিন্ন হার্ডডিস্ক বা SAN/NAS স্টোরেজ ডিভাইসকে একত্রিত করে একটি বড় লজিক্যাল স্টোরেজ পুল হিসেবে ব্যবহার করাকে **Storage Virtualization** বলে। **উদাহরণ:** ১০টি `10 TB` স্টোরেজ বক্সকে যুক্ত করে অ্যাডমিনের কাছে একটি `100 TB` ডিস্ক পুল হিসেবে দেখানো।

> **অন্যান্য অপশনের কাজ:**
> * **Server virtualization:** ১টি ফিজিক্যাল সার্ভারকে ভাগ করে একাধিক ভার্চুয়াল সার্ভার বানানো।
> * **Desktop virtualization (VDI):** সার্ভার থেকে ইউজারদের ডেস্কটপ স্ক্রিন সরবরাহ করা।
> * **Application virtualization:** ইউজারের পিসিতে ইনস্টল না করেই সার্ভার থেকে অ্যাপ চালানো।

---

<span style="color: #1D4ED8;">**Q9. Docker is an example of**</span> *[Mock Test]*
* A. Type 1 hypervisor
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. OS-level virtualization (container)**</span>
* C. storage virtualization
* D. network device

> **ব্যাখ্যা:** **Docker** প্রতিটি অ্যাপের জন্য আলাদা ভারী OS না বানিয়ে হোস্ট OS-এর Kernel শেয়ার করে হালকা কন্টেইনার তৈরি করে—একে **OS-level Virtualization (Container)** বলে। **উদাহরণ:** একই ফ্ল্যাটের রান্নাঘর (OS Kernel) শেয়ার করে আলাদা আলাদা টিফিন বক্সে (Container) খাবার প্যাকেজ করা।

> **অন্যান্য অপশনের কাজ:**
> * **Type 1 hypervisor:** সরাসরি হার্ডওয়্যারে পুরো VM চালায় (যেমন ESXi)।
> * **Storage virtualization:** একাধিক স্টোরেজ একত্র করে।
> * **Network device:** রাউটার বা সুইচের মতো হার্ডওয়্যার।

---

<span style="color: #1D4ED8;">**Q10. VLAN and SDN are examples of**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. network virtualization**</span>
* B. server virtualization
* C. storage virtualization
* D. desktop virtualization

> **ব্যাখ্যা:** **VLAN (Virtual LAN)** এবং **SDN (Software-Defined Networking)** ফিজিক্যাল কেবল ও সুইচ না বদলেই সফটওয়্যারের মাধ্যমে নেটওয়ার্ককে লজিক্যালি ভাগ ও নিয়ন্ত্রণ করে—তাই এগুলো **Network Virtualization**। **উদাহরণ:** ব্যাংকের এক ফ্লোরের সুইচেই সফটওয়্যার দিয়ে HR আর Accounts বিভাগের জন্য আলাদা নিরাপদ নেটওয়ার্ক (VLAN) বানানো।

> **অন্যান্য অপশনের কাজ:**
> * **Server / Storage / Desktop virtualization:** এগুলো যথাক্রমে কম্পিউট (VM), ডিস্ক পুল ও ডেস্কটপ স্ক্রিন ভার্চুয়ালাইজ করে।

---

<span style="color: #1D4ED8;">**Q11. VDI means**</span> *[Mock Test]*
* A. storage pooling
* B. email service
* C. power backup
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. desktop virtualization**</span>

> **ব্যাখ্যা:** **VDI (Virtual Desktop Infrastructure)** হলো ডেটা সেন্টারের সার্ভারে Windows/Linux ডেস্কটপ চালিয়ে নেটওয়ার্কের মাধ্যমে Thin Client বা ল্যাপটপে স্ক্রিন পৌঁছে দেওয়া—অর্থাৎ **Desktop Virtualization**। **উদাহরণ:** ব্যাংকের কর্মীরা বাড়ি থেকে ল্যাপটপে লগইন করে অফিসের নিরাপদ ভার্চুয়াল ডেস্কটপে কাজ করেন, ফলে কোনো ডেটা ব্যক্তিগত পিসিতে সেভ হয় না।

> **অন্যান্য অপশনের কাজ:**
> * **Storage pooling:** Storage virtualization-এর কাজ।
> * **Email service:** Mail server (SMTP/IMAP)-এর কাজ।
> * **Power backup:** UPS ও জেনারেটরের কাজ।

---

<span style="color: #1D4ED8;">**Q12. In OS-level virtualization all virtual servers must use**</span> *[Mock Test]*
* A. different OS
* B. a hypervisor
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. the same OS**</span>
* D. a SAN

> **ব্যাখ্যা:** **OS-level Virtualization (যেমন Docker)**-এ সব কন্টেইনার হোস্টের একই **OS Kernel** শেয়ার করে, তাই সব কন্টেইনারকে একই ধরনের OS (যেমন Linux-এর ওপর Linux কন্টেইনার) ব্যবহার করতে হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Different OS & Hypervisor:** Hypervisor-ভিত্তিক VM-এ (যেমন ESXi) একই সাথে Windows ও Linux আলাদা OS চালানো যায়।
> * **SAN (Storage Area Network):** হাই-স্পিড স্টোরেজ নেটওয়ার্ক, কন্টেইনারের জন্য বাধ্যতামূলক নয়।

---

<span style="color: #1D4ED8;">**Q13. A physical server is best for**</span> *[Mock Test]*
* A. small test labs only
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. heavy dedicated workloads like big databases**</span>
* C. sharing one CPU with many users
* D. low-cost web hosting only

> **ব্যাখ্যা:** যেসব কাজে বিশাল CPU, RAM ও দ্রুতগতির ডিস্ক I/O এককভাবে দরকার হয় (যেমন ব্যাংকের কোর ট্রানজ্যাকশন ডেটাবেজ বা হাই-পারফরম্যান্স কম্পিউটিং), সেখানে **Physical (Bare-metal) Server** সেরা, কারণ Hypervisor-এর কোনো ওভারহেড থাকে না।

> **অন্যান্য অপশনের কাজ:**
> * **Small test labs / Sharing CPU / Low-cost hosting:** এগুলোর জন্য পুরো ফিজিক্যাল সার্ভার না নিয়ে **VM** বা **Container** ব্যবহার করাই সাশ্রয়ী।

---

<span style="color: #1D4ED8;">**Q14. Using physical and virtual servers together is called**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. hybrid approach**</span>
* B. cluster approach
* C. backup approach
* D. mirror approach

> **ব্যাখ্যা:** ভারী ডেটাবেজের জন্য **Physical Server** এবং ওয়েব/অ্যাপ্লিকেশন সার্ভিসের জন্য **Virtual Server** একসাথে ব্যবহার করাকে **Hybrid Approach** বলে। **উদাহরণ:** ব্যাংকের কোর ডেটাবেজ ফিজিক্যাল সার্ভারে রেখে বাকি ৫০টি ইন্টারনাল অ্যাপ VM-এ চালানো।

> **অন্যান্য অপশনের কাজ:**
> * **Cluster approach:** একাধিক সার্ভারকে যুক্ত করে একসাথে কাজ করানো (High Availability)।
> * **Backup / Mirror approach:** ডেটা সুরক্ষা ও কপি রাখার পদ্ধতি।

---

### Mock Part B: Mail, Database, DHCP & DNS Servers (Q15–Q31)

<span style="color: #1D4ED8;">**Q15. Which server manages emails?**</span> *[Mock Test]*
* A. Print server
* B. Fax server
* C. File server
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Mail server**</span>

> **ব্যাখ্যা:** **Mail Server** ইমেইল পাঠানো, গ্রহণ করা ও ইনবক্সে জমা রাখার কাজ করে (যেমন Microsoft Exchange, Postfix)।

> **অন্যান্য অপশনের কাজ:**
> * **Print server:** নেটওয়ার্কের একাধিক প্রিন্টারের প্রিন্ট কিউ ম্যানেজ করে।
> * **Fax server:** নেটওয়ার্কের মাধ্যমে ফ্যাক্স পাঠানো ও গ্রহণ করে।
> * **File server:** শেয়ারড ফোল্ডার ও ফাইল সংরক্ষণ করে।

---

<span style="color: #1D4ED8;">**Q16. Which server answers SQL queries?**</span> *[Mock Test]*
* A. Print server
* B. Web server
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Database server**</span>
* D. Mail server

> **ব্যাখ্যা:** **Database Server** (যেমন Oracle, MySQL, PostgreSQL, SQL Server) `SELECT`, `INSERT`, `UPDATE`-এর মতো SQL কুয়েরি প্রসেস করে ডেটা সরবরাহ করে।

> **অন্যান্য অপশনের কাজ:**
> * **Print / Web / Mail server:** এগুলো যথাক্রমে প্রিন্টিং, ওয়েবপেজ ও ইমেইল সেবা দেয়—SQL কুয়েরি প্রসেস করে না।

---

<span style="color: #1D4ED8;">**Q17. Which protocol is used to send email?**</span> *[Mock Test]*
* A. DHCP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SMTP**</span>
* C. DNS
* D. FTP

> **ব্যাখ্যা:** **SMTP (Simple Mail Transfer Protocol)** হলো ইন্টারনেটে ইমেইল পাঠানোর (Outbox $\to$ Mail Server $\to$ Recipient Server) স্ট্যান্ডার্ড প্রোটোকল।

> **অন্যান্য অপশনের কাজ:**
> * **DHCP:** স্বয়ংক্রিয়ভাবে IP ঠিকানা দেয়।
> * **DNS:** ডোমেইন নামকে IP ঠিকানায় রূপান্তর করে।
> * **FTP:** ফাইল আপলোড ও ডাউনলোড করে।

---

<span style="color: #1D4ED8;">**Q18. Default SMTP port for server-to-server mail is**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 25**</span>
* B. 53
* C. 67
* D. 110

> **ব্যাখ্যা:** এক মেইল সার্ভার থেকে অন্য মেইল সার্ভারে ইমেইল পাঠাতে **SMTP Port 25** ব্যবহৃত হয় (আর ক্লায়েন্ট থেকে নিরাপদ সাবমিশনে Port 587/465 ব্যবহৃত হয়)।

> **অন্যান্য অপশনের কাজ:**
> * **53:** DNS-এর পোর্ট।
> * **67:** DHCP সার্ভারের পোর্ট।
> * **110:** POP3 (ইমেইল রিসিভ করার)-এর পোর্ট।

---

<span style="color: #1D4ED8;">**Q19. Which protocols are used to receive/read email?**</span> *[Mock Test]*
* A. SMTP and DNS
* B. DHCP and FTP
* C. HTTP and SMTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. POP3 and IMAP**</span>

> **ব্যাখ্যা:** **POP3 (Post Office Protocol v3)** ও **IMAP (Internet Message Access Protocol)** ব্যবহার করে ইউজার মেইল সার্ভার থেকে ইমেইল ডাউনলোড বা সিংক করে পড়েন। **উদাহরণ:** ফোনে ও ল্যাপটপে একসাথে মেইল সিংক রাখতে **IMAP** (Port 143/993) আর অফলাইনে ডাউনলোড করে রাখতে **POP3** (Port 110/995) ব্যবহার হয়।

> **অন্যান্য অপশনের কাজ:**
> * **SMTP:** মেইল পাঠাতে ব্যবহৃত হয় (রিসিভ নয়)। **DNS / DHCP / FTP / HTTP:** যথাক্রমে নাম অনুবাদ, IP বরাদ্দ, ফাইল ট্রান্সফার ও ওয়েব ব্রাউজিংয়ের প্রোটোকল।

---

<span style="color: #1D4ED8;">**Q20. DHCP automatically gives**</span> *[Mock Test]*
* A. email address
* B. MAC address
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. IP address**</span>
* D. domain name

> **ব্যাখ্যা:** **DHCP** নেটওয়ার্কে যুক্ত প্রতিটি ডিভাইসকে স্বয়ংক্রিয়ভাবে একটি **IP Address** (সাথে Subnet Mask ও Default Gateway) বরাদ্দ দেয়।

> **অন্যান্য অপশনের কাজ:**
> * **Email address:** মেইল অ্যাডমিন বা ইউজার তৈরি করেন।
> * **MAC address:** নেটওয়ার্ক কার্ডের (NIC) গায়ে কারখানা থেকে স্থায়ীভাবে বসানো থাকে (DHCP দেয় না)।
> * **Domain name:** রেজিস্ট্রার থেকে কিনতে হয় ও DNS-এ সেট করা থাকে।

---

<span style="color: #1D4ED8;">**Q21. DORA stands for**</span> *[Mock Test]*
* A. Detect, Open, Reply, Accept
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Discover, Offer, Request, Acknowledge**</span>
* C. Discover, Offer, Reply, Allow
* D. Deliver, Offer, Request, Accept

> **ব্যাখ্যা:** DHCP যে ৪টি ধাপে ক্লায়েন্টকে IP দেয় তাকে **DORA** বলে: **1. Discover** (ক্লায়েন্ট IP খোঁজে) $\to$ **2. Offer** (সার্ভার একটি IP প্রস্তাব করে) $\to$ **3. Request** (ক্লায়েন্ট ওই IP চায়) $\to$ **4. Acknowledge** (সার্ভার চূড়ান্ত অনুমোদন দেয়)।

> **অন্যান্য অপশনের কাজ:**
> * **অপশন A, C, D:** এগুলো পরীক্ষার বিভ্রান্তিকর (Distractor) অপশন; DHCP-এর সঠিক ৪ ধাপ কেবল **Discover, Offer, Request, Acknowledge**।

---

<span style="color: #1D4ED8;">**Q22. DHCP Discover message is a**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. broadcast**</span>
* B. unicast to router
* C. email
* D. DNS query

> **ব্যাখ্যা:** নতুন কম্পিউটার যখন নেটওয়ার্কে ঢোকে তখন তার কাছে নিজের বা DHCP সার্ভারের কোনো IP থাকে না। তাই সে পুরো LAN-এ চিৎকার করে (**Broadcast** `255.255.255.255`) জিজ্ঞাসা করে "এখানে কোনো DHCP সার্ভার আছেন?"।

> **অন্যান্য অপশনের কাজ:**
> * **Unicast to router:** Unicast করতে হলে আগে গন্তব্যের IP জানতে হয়, যা Discover-এর সময় ক্লায়েন্টের জানা থাকে না।
> * **Email / DNS query:** এগুলো সম্পূর্ণ ভিন্ন অ্যাপ্লিকেশন-লেয়ার কাজ।

---

<span style="color: #1D4ED8;">**Q23. DHCP server uses UDP port**</span> *[Mock Test]*
* A. 53
* B. 25
* C. 80
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 67**</span>

> **ব্যাখ্যা:** **DHCP Server** শোনে **UDP Port 67**-এ এবং **DHCP Client** ব্যবহার করে **UDP Port 68**।

> **অন্যান্য অপশনের কাজ:**
> * **53:** DNS-এর পোর্ট।
> * **25:** SMTP-এর পোর্ট।
> * **80:** HTTP ওয়েব ট্রাফিকের পোর্ট।

---

<span style="color: #1D4ED8;">**Q24. Lease time in DHCP means**</span> *[Mock Test]*
* A. time to boot
* B. cable length
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. time for which an IP is given**</span>
* D. backup time

> **ব্যাখ্যা:** **DHCP Lease Time** হলো একটি ডিভাইস কত সময়ের জন্য (যেমন ২৪ ঘণ্টা) ওই IP ঠিকানা ব্যবহার করতে পারবে তার মেয়াদ। মেয়াদ শেষ হওয়ার আগে ডিভাইস ব্যবহারে থাকলে IP নবায়ন (Renew) হয়, আর চলে গেলে অন্য ডিভাইসকে দেওয়া যায়। **উদাহরণ:** হোটেলের রুম ভাড়া নেওয়ার মতো—চেক-আউট সময় শেষে রুম অন্য অতিথিকে দেওয়া যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Time to boot:** কম্পিউটার চালু হওয়ার সময় (Boot time)।
> * **Cable length / Backup time:** নেটওয়ার্ক কেবল বা ডেটা ব্যাকআপের সাথে DHCP লিজের সম্পর্ক নেই।

---

<span style="color: #1D4ED8;">**Q25. DHCP relay agent is used to**</span> *[Mock Test]*
* A. store emails
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. forward DHCP requests across networks**</span>
* C. cache DNS
* D. block viruses

> **ব্যাখ্যা:** রাউটার সাধারণত Broadcast (যেমন DHCP Discover) অন্য সাবনেটে যেতে দেয় না। তাই এক নেটওয়ার্ক থেকে অন্য নেটওয়ার্কে থাকা কেন্দ্রীয় DHCP সার্ভারে রিকোয়েস্ট পৌঁছে দেওয়ার জন্য **DHCP Relay Agent** (IP Helper) ব্যবহৃত হয়। **উদাহরণ:** ব্যাংকের প্রধান সার্ভার রুমে একটি DHCP সার্ভার রেখে সব ফ্লোরের আলাদা সাবনেটে IP বিতরণ করা।

> **অন্যান্য অপশনের কাজ:**
> * **Store emails:** Mail server-এর কাজ। **Cache DNS:** DNS resolver-এর কাজ। **Block viruses:** Antivirus/Firewall-এর কাজ।

---

<span style="color: #1D4ED8;">**Q26. DNS converts**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. domain name to IP address**</span>
* B. IP to MAC
* C. MAC to IP
* D. email to phone

> **ব্যাখ্যা:** **DNS** মানুষের মনে রাখার সহজ ডোমেইন নামকে (যেমন `bb.org.bd`) মেশিনের বোঝার IP ঠিকানায় রূপান্তর করে।

> **অন্যান্য অপশনের কাজ:**
> * **IP to MAC:** এটি **ARP (Address Resolution Protocol)**-এর কাজ।
> * **MAC to IP:** এটি **RARP (Reverse ARP)**-এর কাজ।

---

<span style="color: #1D4ED8;">**Q27. DNS uses port**</span> *[Mock Test]*
* A. 25
* B. 67
* C. 443
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 53**</span>

> **ব্যাখ্যা:** **DNS** সাধারণ কুয়েরির জন্য **UDP Port 53** এবং বড় রেসপন্স বা জোন ট্রান্সফারের জন্য **TCP Port 53** ব্যবহার করে।

> **অন্যান্য অপশনের কাজ:**
> * **25:** SMTP। **67:** DHCP Server। **443:** HTTPS।

---

<span style="color: #1D4ED8;">**Q28. The correct order of DNS lookup is**</span> *[Mock Test]*
* A. Root, Resolver, Authoritative, TLD
* B. TLD, Root, Resolver, Authoritative
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Resolver, Root, TLD, Authoritative**</span>
* D. Authoritative, TLD, Root, Resolver

> **ব্যাখ্যা:** ব্রাউজারে `www.example.com` লিখলে DNS খোঁজার ধাপ: **1. Recursive Resolver** (ISP/8.8.8.8) $\to$ **2. Root Server** (`.` ডট সার্ভার বলে দেয় `.com` কোথায়) $\to$ **3. TLD Server** (`.com` সার্ভার বলে দেয় `example.com`-এর সার্ভার কোথায়) $\to$ **4. Authoritative Server** (আসল IP দেয়)।

> **অন্যান্য অপশনের কাজ:**
> * **অপশন A, B, D:** এগুলো ধাপের ভুল ক্রম।

---

<span style="color: #1D4ED8;">**Q29. TTL in DNS means**</span> *[Mock Test]*
* A. total traffic limit
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. how long an answer is cached**</span>
* C. top-level link
* D. transfer time of line

> **ব্যাখ্যা:** **TTL (Time to Live)** নির্ধারণ করে একটি DNS উত্তর (যেমন ডোমেইনের IP) কত সেকেন্ড/মিনিট ক্যাশে জমা থাকবে; সময় শেষ হলে আবার নতুন করে DNS সার্ভার থেকে জিজ্ঞাসা করে আনতে হয়। **উদাহরণ:** সার্ভার মাইগ্রেশনের আগে TTL কমিয়ে `300` সেকেন্ড (৫ মিনিট) করে দেওয়া হয় যেন নতুন IP দ্রুত সবার কাছে আপডেট হয়।

> **অন্যান্য অপশনের কাজ:**
> * **অপশন A, C, D:** এগুলো TTL-এর সঠিক পূর্ণরূপ বা অর্থ নয়।

---

<span style="color: #1D4ED8;">**Q30. Which DNS record gives the mail server?**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. MX**</span>
* B. A
* C. NS
* D. PTR

> **ব্যাখ্যা:** **MX (Mail Exchange)** রেকর্ড বলে দেয় কোনো ডোমেইনের (যেমন `@bb.org.bd`) ইমেইল কোন মেইল সার্ভারে পাঠাতে হবে।

> **অন্যান্য অপশনের কাজ:**
> * **A (Address):** ডোমেইন নামকে **IPv4** ঠিকানায় ম্যাপ করে।
> * **NS (Name Server):** ডোমেইনের Authoritative DNS সার্ভারের নাম জানায়।
> * **PTR (Pointer):** Reverse DNS lookup-এ **IP থেকে ডোমেইন নাম** খুঁজে দেয়।

---

<span style="color: #1D4ED8;">**Q31. Which DNS record maps a name to an IPv4 address?**</span> *[Mock Test]*
* A. MX
* B. CNAME
* C. NS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. A**</span>

> **ব্যাখ্যা:** **A (Address)** রেকর্ড একটি হোস্টনেমকে **32-bit IPv4** ঠিকানায় ম্যাপ করে (আর IPv6-এর জন্য **AAAA** রেকর্ড ব্যবহৃত হয়)।

> **অন্যান্য অপশনের কাজ:**
> * **MX:** মেইল সার্ভারের ঠিকানা দেয়।
> * **CNAME (Canonical Name):** একটি ডোমেইনকে আরেকটি ডোমেইনের উপনাম (Alias) হিসেবে ম্যাপ করে (যেমন `www.site.com` $\to$ `site.com`)।
> * **NS:** ডোমেইনের Name Server নির্দেশ করে।

---

### Mock Part C: Active Directory & DMZ Security (Q32–Q38)

<span style="color: #1D4ED8;">**Q32. Active Directory is developed by**</span> *[Mock Test]*
* A. Cisco
* B. Oracle
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Microsoft**</span>
* D. Google

> **ব্যাখ্যা:** **Active Directory (AD)** হলো **Microsoft**-এর তৈরি একটি ডিরেক্টরি সার্ভিস, যা Windows Server-এ অফিসের সব ইউজার অ্যাকাউন্ট, পিসি, প্রিন্টার ও সিকিউরিটি পলিসি কেন্দ্রীয়ভাবে পরিচালনা করে।

> **অন্যান্য অপশনের কাজ:**
> * **Cisco:** রাউটার, সুইচ ও নেটওয়ার্ক হার্ডওয়্যারের জন্য বিখ্যাত।
> * **Oracle:** Oracle Database ও Java-র জন্য পরিচিত।
> * **Google:** Google Cloud (GCP) ও Workspace-এর নির্মাতা।

---

<span style="color: #1D4ED8;">**Q33. The server that holds the Active Directory database is a**</span> *[Mock Test]*
* A. Print server
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Domain Controller**</span>
* C. DHCP relay
* D. Proxy server

> **ব্যাখ্যা:** যে Windows Server-এর মধ্যে Active Directory-র সব ইউজার, পাসওয়ার্ড ও গ্রুপের ডেটাবেজ (`NTDS.dit`) থাকে এবং লগইন যাচাই করে, তাকে **Domain Controller (DC)** বলে।

> **অন্যান্য অপশনের কাজ:**
> * **Print server:** প্রিন্টার শেয়ারিং ও প্রিন্ট জব পরিচালনা করে।
> * **DHCP relay:** ভিন্ন সাবনেটে DHCP রিকোয়েস্ট ফরওয়ার্ড করে।
> * **Proxy server:** ক্লায়েন্ট ও ইন্টারনেটের মাঝখানে ক্যাশিং ও ওয়েব ফিল্টারিং করে।

---

<span style="color: #1D4ED8;">**Q34. Active Directory uses which protocol for secure login?**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Kerberos**</span>
* B. SMTP
* C. DHCP
* D. FTP

> **ব্যাখ্যা:** Active Directory পরিবেশে ইউজারের পাসওয়ার্ড সরাসরি নেটওয়ার্কে না পাঠিয়ে **Ticket-based** নিরাপদ অথেনটিকেশনের জন্য **Kerberos** (Port 88) প্রোটোকল ব্যবহৃত হয়। **উদাহরণ:** একবার অফিস পিসিতে লগইন করলে Kerberos টিকিট পাওয়া যায়, যা দিয়ে আর পাসওয়ার্ড না লিখেই ফাইল সার্ভার বা ইমেইলে ঢোকা যায়।

> **অন্যান্য অপশনের কাজ:**
> * **SMTP:** ইমেইল পাঠানোর প্রোটোকল। **DHCP:** অটো IP দেয়। **FTP:** ফাইল ট্রান্সফার করে।

---

<span style="color: #1D4ED8;">**Q35. The top-level group in Active Directory is a**</span> *[Mock Test]*
* A. tree
* B. OU
* C. site
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. forest**</span>

> **ব্যাখ্যা:** Active Directory কাঠামোর স্তরবিন্যাস (ছোট থেকে বড়): **Object/User $\to$ OU (Organizational Unit) $\to$ Domain $\to$ Tree $\to$ Forest**। অর্থাৎ **Forest** হলো সর্বোচ্চ বা Top-level সীমানা, যার ভেতর একাধিক ডোমেইন ও ট্রি থাকতে পারে।

> **অন্যান্য অপশনের কাজ:**
> * **Tree:** একই নামস্পেস (যেমন `bank.bd` ও `hr.bank.bd`) শেয়ার করা একাধিক ডোমেইনের সমষ্টি।
> * **OU (Organizational Unit):** একটি ডোমেইনের ভেতর ডিপার্টমেন্ট অনুযায়ী ইউজার/পিসি সাজানোর ফোল্ডার।
> * **Site:** ফিজিক্যাল অবস্থান/অফিস শাখা অনুযায়ী নেটওয়ার্ক টপোলজি বোঝায়।

---

<span style="color: #1D4ED8;">**Q36. A DMZ is placed between**</span> *[Mock Test]*
* A. two servers
* B. CPU and RAM
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. the LAN and the Internet**</span>
* D. client and printer

> **ব্যাখ্যা:** **DMZ (Demilitarized Zone)** অভ্যন্তরীণ নিরাপদ **LAN** এবং বাইরের অনিরাপদ **Internet**-এর মাঝখানে বাফার জোন হিসেবে বসানো হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Two servers / CPU and RAM / Client and printer:** এগুলো DMZ নেটওয়ার্ক আর্কিটেকচারের সঠিক অবস্থান নয়।

---

<span style="color: #1D4ED8;">**Q37. Which server is commonly kept in a DMZ?**</span> *[Mock Test]*
* A. Domain database
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Web server**</span>
* C. Payroll database
* D. Staff PC

> **ব্যাখ্যা:** **Web Server** (বা Public Mail/DNS Server) যেগুলো ইন্টারনেটের বাইরের ইউজারদের অ্যাক্সেস করতে হয়, সেগুলো **DMZ**-এ রাখা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Domain database / Payroll database / Staff PC:** এগুলো অতি সংবেদনশীল অভ্যন্তরীণ সম্পদ, তাই এগুলো সুরক্ষিত **Internal LAN**-এ থাকে—DMZ-এ নয়।

---

<span style="color: #1D4ED8;">**Q38. Another name for DMZ is**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. perimeter network**</span>
* B. backbone network
* C. storage network
* D. wireless network

> **ব্যাখ্যা:** নেটওয়ার্কের বাইরের সীমানায় (Perimeter) থাকায় DMZ-কে **Perimeter Network** (বা Screened Subnet)-ও বলা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Backbone network:** বিভিন্ন সাবনেট বা বিল্ডিংকে যুক্ত করা মূল হাই-স্পিড নেটওয়ার্ক।
> * **Storage network (SAN):** সার্ভার ও স্টোরেজ অ্যারে যুক্ত করার নেটওয়ার্ক।
> * **Wireless network:** Wi-Fi-ভিত্তিক তারবিহীন নেটওয়ার্ক।

---

### Mock Part D: Data Center Tiers, Power, Scaling & Storage (Q39–Q49)

<span style="color: #1D4ED8;">**Q39. Which Tier data center has the highest uptime?**</span> *[Mock Test]*
* A. Tier 1
* B. Tier 2
* C. Tier 3
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Tier 4**</span>

> **ব্যাখ্যা:** Uptime Institute-এর মানদণ্ডে **Tier 4** হলো সর্বোচ্চ মানের **Fault-tolerant** ডেটা সেন্টার, যার বার্ষিক Uptime **99.995%** (বছরে মাত্র ~২৬ মিনিট ডাউনটাইম হতে পারে)।

> **অন্যান্য অপশনের কাজ:**
> * **Tier 1:** বেসিক (99.671%)। **Tier 2:** আংশিক রিডান্ড্যান্ট (99.741%)। **Tier 3:** Concurrently Maintainable (99.982%)।

---

<span style="color: #1D4ED8;">**Q40. Uptime of a Tier 1 data center is**</span> *[Mock Test]*
* A. 99.741%
* B. 99.982%
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 99.671%**</span>
* D. 99.995%

> **ব্যাখ্যা:** **Tier 1** ডেটা সেন্টারে কোনো রিডান্ড্যান্সি থাকে না, তাই এর Uptime **99.671%** (বছরে প্রায় ২৮.৮ ঘণ্টা ডাউনটাইম)।

> **অন্যান্য অপশনের কাজ:**
> * **99.741%:** Tier 2। **99.982%:** Tier 3। **99.995%:** Tier 4।

---

<span style="color: #1D4ED8;">**Q41. Tier 3 data center is**</span> *[Mock Test]*
* A. non-redundant
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. concurrently maintainable**</span>
* C. single path only
* D. not tested

> **ব্যাখ্যা:** **Tier 3** ডেটা সেন্টারের মূল বৈশিষ্ট্য হলো **Concurrently Maintainable**—অর্থাৎ বিদ্যুৎ, কুলিং বা কোনো যন্ত্রাংশ মেরামত/বদল করার সময় সার্ভার বন্ধ করতে হয় না (একাধিক পাথ থাকে)। **উদাহরণ:** ব্যাংকের প্রাইমারি ডেটা সেন্টারে এসি সার্ভিসিং করার সময় বিকল্প এসি ও পাওয়ার লাইনে সার্ভার চলতে থাকে।

> **অন্যান্য অপশনের কাজ:**
> * **Non-redundant & Single path only:** এগুলো **Tier 1** ডেটা সেন্টারের বৈশিষ্ট্য।

---

<span style="color: #1D4ED8;">**Q42. UPS is used for**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. backup power during outage**</span>
* B. cooling
* C. networking
* D. fire alarm

> **ব্যাখ্যা:** **UPS (Uninterruptible Power Supply)** মেইন বিদ্যুৎ চলে যাওয়ার সাথে সাথেই (০ মিলিসেকেন্ড বিরতিতে) ব্যাটারি থেকে তাৎক্ষণিক বিদ্যুৎ দিয়ে সার্ভার চালু রাখে, যতক্ষণ না জেনারেটর চালু হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Cooling:** Precision AC / CRAC ইউনিটের কাজ। **Networking:** Switch/Router-এর কাজ। **Fire alarm:** FM-200 / Smoke detector সিস্টেমের কাজ।

---

<span style="color: #1D4ED8;">**Q43. The ideal PUE value is**</span> *[Mock Test]*
* A. 0
* B. 2.0
* C. 10
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 1.0**</span>

> **ব্যাখ্যা:** **PUE (Power Usage Effectiveness)** = $\frac{\text{মোট ডেটা সেন্টারের বিদ্যুৎ খরচ}}{\text{শুধু IT যন্ত্রপাতির (সার্ভার) বিদ্যুৎ খরচ}}$। আদর্শ মান হলো **1.0**, যার অর্থ ১০০% বিদ্যুৎই কেবল সার্ভার চালাতে কাজে লেগেছে (কুলিং বা লাইটিংয়ে অপচয় হয়নি; বাস্তবে ভালো ডেটা সেন্টারে ১.২–১.৫ থাকে)।

> **অন্যান্য অপশনের কাজ:**
> * **0:** অসম্ভব (মোট বিদ্যুৎ IT বিদ্যুতের চেয়ে কম হতে পারে না)। **2.0 / 10:** যত বড় সংখ্যা, বিদ্যুৎ অপচয় তত বেশি।

---

<span style="color: #1D4ED8;">**Q44. DCIM stands for**</span> *[Mock Test]*
* A. Data Center Internet Monitor
* B. Digital Cable Infrastructure Map
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Data Center Infrastructure Management**</span>
* D. Direct Cooling Infra Method

> **ব্যাখ্যা:** **DCIM (Data Center Infrastructure Management)** হলো সফটওয়্যার ও সেন্সরের সমন্বিত ব্যবস্থা, যা ডেটা সেন্টারের র‍্যাক স্পেস, বিদ্যুৎ খরচ, তাপমাত্রা ও সম্পদ কেন্দ্রীয়ভাবে মনিটর করে।

> **অন্যান্য অপশনের কাজ:**
> * **অপশন A, B, D:** এগুলো ভুল পূর্ণরূপ।

---

<span style="color: #1D4ED8;">**Q45. 1U in a rack equals**</span> *[Mock Test]*
* A. 1 inch
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 1.75 inch**</span>
* C. 2.5 inch
* D. 4 inch

> **ব্যাখ্যা:** সার্ভার র‍্যাকের উচ্চতা মাপার স্ট্যান্ডার্ড একক হলো **Rack Unit (U)**, যেখানে **1U = 1.75 inch** (৪৪.৪৫ মিমি)। **উদাহরণ:** একটি 42U সার্ভার র‍্যাকে `1U` উচ্চতার সর্বোচ্চ ৪২টি পাতলা সার্ভার বা `2U` উচ্চতার ২১টি সার্ভার বসানো যায়।

> **অন্যান্য অপশনের কাজ:**
> * **1 inch / 2.5 inch / 4 inch:** ভুল মাপ (যদিও ল্যাপটপের সাধারণ SSD-এর আকার 2.5 inch হয়, র‍্যাক ইউনিট নয়)।

---

<span style="color: #1D4ED8;">**Q46. Adding more RAM and CPU to the same server is**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. vertical scaling**</span>
* B. horizontal scaling
* C. load balancing
* D. mirroring

> **ব্যাখ্যা:** একই সার্ভারের ভেতরে আরও বেশি RAM, দ্রুতগতির CPU বা স্টোরেজ যোগ করে ক্ষমতা বাড়ানোকে **Vertical Scaling (Scale-Up)** বলে। **উদাহরণ:** একটি 16 GB RAM-এর সার্ভারকে আপগ্রেড করে 64 GB RAM-এ নিয়ে যাওয়া।

> **অন্যান্য অপশনের কাজ:**
> * **Horizontal scaling (Scale-Out):** একই সার্ভারে না বাড়িয়ে পাশাপাশি আরও নতুন সার্ভার যোগ করা।
> * **Load balancing:** একাধিক সার্ভারের মধ্যে ট্রাফিক ভাগ করে দেওয়া।
> * **Mirroring:** ডিস্ক বা ডেটার হুবহু কপি রাখা।

---

<span style="color: #1D4ED8;">**Q47. Adding more servers to share the load is**</span> *[Mock Test]*
* A. vertical scaling
* B. partitioning
* C. caching
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. horizontal scaling**</span>

> **ব্যাখ্যা:** কাজের চাপ সামলাতে একটি সার্ভারের বদলে একাধিক সার্ভার পাশাপাশি যুক্ত করে লোড ভাগ করে নেওয়াকে **Horizontal Scaling (Scale-Out)** বলে। **উদাহরণ:** ব্যাংকের মোবাইল অ্যাপে ঈদের সময় ইউজার ১০ গুণ বাড়লে ২টি সার্ভারের সাথে আরও ৮টি নতুন সার্ভার যোগ করা।

> **অন্যান্য অপশনের কাজ:**
> * **Vertical scaling:** একই সার্ভারের RAM/CPU বাড়ানো।
> * **Partitioning:** বড় ডেটাবেজ বা ডিস্ককে ছোট অংশে ভাগ করা।
> * **Caching:** দ্রুত অ্যাক্সেসের জন্য ডেটা RAM-এ রাখা।

---

<span style="color: #1D4ED8;">**Q48. Which is best for server storage?**</span> *[Mock Test]*
* A. SATA
* B. IDE
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. SAS**</span>
* D. Floppy

> **ব্যাখ্যা:** **SAS (Serial Attached SCSI)** এন্টারপ্রাইজ সার্ভারের জন্য তৈরি—এটি **Full-duplex**, দ্রুতগতির, দীর্ঘমেয়াদি (24/7 চলার উপযোগী) এবং উচ্চ নির্ভরযোগ্যতা সম্পন্ন।

> **অন্যান্য অপশনের কাজ:**
> * **SATA:** সাধারণ ডেস্কটপ ও বাজেট স্টোরেজের জন্য (SAS-এর তুলনায় কম টেকসই ও Half-duplex)।
> * **IDE (PATA):** অনেক পুরোনো ও ধীরগতির কেবল ইন্টারফেস, আধুনিক সার্ভারে ব্যবহৃত হয় না।
> * **Floppy:** অপ্রচলিত ১.৪৪ MB স্টোরেজ।

---

<span style="color: #1D4ED8;">**Q49. Renting space in a data center to keep your own servers is**</span> *[Mock Test]*
* A. enterprise data center
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. colocation**</span>
* C. edge data center
* D. private cloud

> **ব্যাখ্যা:** নিজস্ব কেনা সার্ভারগুলো অফিসে না রেখে নিরাপদ পাওয়ার, কুলিং ও ইন্টারনেট সুবিধাসহ কোনো থার্ড-পার্টি ডেটা সেন্টারের র‍্যাক স্পেস ভাড়া নিয়ে সেখানে রাখাকে **Colocation (Colo)** বলে।

> **অন্যান্য অপশনের কাজ:**
> * **Enterprise data center:** কোনো বড় প্রতিষ্ঠানের নিজের মালিকানাধীন ও নিজস্ব ভবনে তৈরি ডেটা সেন্টার।
> * **Edge data center:** ইউজারের খুব কাছাকাছি শহরে স্থাপিত ছোট ডেটা সেন্টার (কম লেটেন্সির জন্য)।
> * **Private cloud:** একটি মাত্র প্রতিষ্ঠানের জন্য নিবেদিত ক্লাউড অবকাঠামো।

---

### Mock Part E: Cloud Models, Protocols & Core Concepts (Q50–Q60)

<span style="color: #1D4ED8;">**Q50. Which model gives ready-to-use software in a browser?**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. SaaS**</span>
* B. PaaS
* C. IaaS
* D. DaaS

> **ব্যাখ্যা:** **SaaS (Software as a Service)** মডেলে কোনো ইনস্টলেশন ছাড়াই সরাসরি ব্রাউজারে রেডিমেড সফটওয়্যার ব্যবহার করা যায় (যেমন Gmail, Google Docs, Microsoft 365)।

> **অন্যান্য অপশনের কাজ:**
> * **PaaS:** অ্যাপ ডিপ্লয় করার প্ল্যাটফর্ম। **IaaS:** ভার্চুয়াল সার্ভার ও নেটওয়ার্ক। **DaaS:** Desktop/Data as a Service।

---

<span style="color: #1D4ED8;">**Q51. AWS EC2 is an example of**</span> *[Mock Test]*
* A. SaaS
* B. PaaS
* C. VDI
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. IaaS**</span>

> **ব্যাখ্যা:** **Amazon EC2 (Elastic Compute Cloud)** ক্লাউডে ভার্চুয়াল মেশিন (সার্ভার হার্ডওয়্যার) ভাড়া দেয়, তাই এটি **IaaS**-এর আদর্শ উদাহরণ।

> **অন্যান্য অপশনের কাজ:**
> * **SaaS:** রেডিমেড সফটওয়্যার। **PaaS:** কোড রান করার প্ল্যাটফর্ম (যেমন AWS Elastic Beanstalk)। **VDI:** ভার্চুয়াল ডেস্কটপ।

---

<span style="color: #1D4ED8;">**Q52. Windows Azure and OpenShift are examples of**</span> *[Mock Test]*
* A. SaaS
* B. IaaS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. PaaS**</span>
* D. DMZ

> **ব্যাখ্যা:** **OpenShift** ও **Azure (App Service)** ডেভেলপারদেরকে সার্ভার/OS ম্যানেজ করার ঝামেলা ছাড়াই সরাসরি অ্যাপ কোড ডিপ্লয় ও স্কেল করার প্ল্যাটফর্ম দেয়, তাই এখানে সঠিক উত্তর **PaaS** (যদিও Azure IaaS সেবাও দেয়)।

> **অন্যান্য অপশনের কাজ:**
> * **SaaS:** এন্ড-ইউজার সফটওয়্যার। **IaaS:** ভার্চুয়াল হার্ডওয়্যার ভাড়া। **DMZ:** নেটওয়ার্ক নিরাপত্তা জোন।

---

<span style="color: #1D4ED8;">**Q53. A mix of public and private cloud is**</span> *[Mock Test]*
* A. community cloud
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. hybrid cloud**</span>
* C. personal cloud
* D. closed cloud

> **ব্যাখ্যা:** **Hybrid Cloud** হলো Private Cloud (যেমন ব্যাংকের নিজস্ব সার্ভার) এবং Public Cloud (যেমন AWS/Azure)-এর সমন্বয়, যেখানে ডেটা ও অ্যাপ প্রয়োজন অনুযায়ী উভয় স্থানে চলে। **উদাহরণ:** গ্রাহকের গোপন হিসাব Private Cloud-এ রেখে পাবলিক মার্কেটিং ওয়েবসাইট Public Cloud-এ চালানো।

> **অন্যান্য অপশনের কাজ:**
> * **Community cloud:** একই ধরনের একাধিক প্রতিষ্ঠান (যেমন কয়েকটি ব্যাংক মিলে) একটি ক্লাউড শেয়ার করলে তাকে Community Cloud বলে।
> * **Personal / Closed cloud:** এগুলো সাধারণত প্রাইভেট বা ব্যক্তিগত স্টোরেজ বোঝায়, স্ট্যান্ডার্ড NIST ডিপ্লয়মেন্ট মডেল নয়।

---

<span style="color: #1D4ED8;">**Q54. The biggest benefit of cloud computing is**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. cost saving**</span>
* B. more hardware cost
* C. more staff
* D. less speed

> **ব্যাখ্যা:** ক্লাউড কম্পিউটিংয়ে শুরুতেই বিশাল টাকা দিয়ে সার্ভার কেনা (CapEx) লাগে না, বরং যতটুকু ব্যবহার ততটুকু ভাড়া (**Pay-as-you-go / OpEx**) দিতে হয়—তাই **Cost Saving** এর সবচেয়ে বড় সুবিধা।

> **অন্যান্য অপশনের কাজ:**
> * **More hardware cost / more staff / less speed:** ক্লাউড এগুলো বাড়ায় না, বরং কমায় ও গতিশীলতা আনে।

---

<span style="color: #1D4ED8;">**Q55. Which is a disadvantage of cloud computing?**</span> *[Mock Test]*
* A. unlimited storage
* B. easy backup
* C. quick deployment
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. needs good Internet connection**</span>

> **ব্যাখ্যা:** ক্লাউডের সব সার্ভিস রিমোট ডেটা সেন্টার থেকে চলে বলে **ভালো ও নিরবচ্ছিন্ন ইন্টারনেট সংযোগ** ছাড়া কাজ করা যায় না—এটি এর অন্যতম প্রধান সীমাবদ্ধতা।

> **অন্যান্য অপশনের কাজ:**
> * **Unlimited storage, Easy backup & Quick deployment:** এগুলো ক্লাউড কম্পিউটিংয়ের বড় **সুবিধা (Advantages)**।

---

<span style="color: #1D4ED8;">**Q56. HTTPS uses port**</span> *[Mock Test]*
* A. 80
* B. 25
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 443**</span>
* D. 53

> **ব্যাখ্যা:** **HTTPS (HTTP Secure)** TLS/SSL এনক্রিপশনসহ নিরাপদ ওয়েব ব্রাউজিংয়ের জন্য **TCP Port 443** ব্যবহার করে।

> **অন্যান্য অপশনের কাজ:**
> * **80:** সাধারণ এনক্রিপশনবিহীন HTTP। **25:** SMTP। **53:** DNS।

---

<span style="color: #1D4ED8;">**Q57. When you enter www.psc.gov.bd, the browser first needs**</span> *[Mock Test]*
* A. a DHCP lease
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. the IP address from DNS**</span>
* C. an SMTP server
* D. an AD ticket

> **ব্যাখ্যা:** ব্রাউজারে কোনো ওয়েব ঠিকানা (`www.psc.gov.bd`) লিখলে ওয়েব সার্ভারে কানেক্ট করার আগে সবার প্রথমে **DNS** থেকে ওই ডোমেইনের **IP Address** জেনে নিতে হয়।

> **অন্যান্য অপশনের কাজ:**
> * **DHCP lease:** এটি কম্পিউটার নেটওয়ার্কে যুক্ত হওয়ার সময়ই আগেই নিয়ে নেয়, প্রতি ওয়েবসাইট ভিজিটে নয়।
> * **SMTP server:** ইমেইল পাঠাতে লাগে। **AD ticket:** অফিস নেটওয়ার্কে লগইনের জন্য লাগে।

---

<span style="color: #1D4ED8;">**Q58. The base technology of cloud computing is**</span> *[Mock Test]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. virtualization**</span>
* B. fax
* C. cabling
* D. tape backup

> **ব্যাখ্যা:** **Virtualization** হলো ক্লাউড কম্পিউটিংয়ের মূল ভিত্তি—কারণ একটি ফিজিক্যাল সার্ভারকে ভাগ করে অনেক গ্রাহককে আলাদা VM, স্টোরেজ ও নেটওয়ার্ক দেওয়ার কাজটি ভার্চুয়ালাইজেশনের মাধ্যমেই সম্ভব হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Fax / Cabling / Tape backup:** এগুলো সাধারণ অফিস বা প্রচলিত ব্যাকআপ মাধ্যম, ক্লাউডের মূল ভিত্তি নয়।

---

<span style="color: #1D4ED8;">**Q59. After receiving a DHCP Offer, the client sends a DHCP**</span> *[Mock Test]*
* A. Discover
* B. Release
* C. Inform
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Request**</span>

> **ব্যাখ্যা:** DORA প্রক্রিয়ার ৩য় ধাপ অনুযায়ী সার্ভার থেকে **Offer** পাওয়ার পর ক্লায়েন্ট ওই প্রস্তাবিত IP গ্রহণ করতে চাইলে **DHCP Request** পাঠায়।

> **অন্যান্য অপশনের কাজ:**
> * **Discover:** ১ম ধাপ (সার্ভার খোঁজা)।
> * **Release:** ব্যবহার শেষে IP ছেড়ে দেওয়া।
> * **Inform:** ক্লায়েন্টের আগে থেকেই স্ট্যাটিক IP থাকলে শুধু DNS/Gateway তথ্য চাওয়ার মেসেজ।

---

<span style="color: #1D4ED8;">**Q60. Active Directory does authentication and**</span> *[Mock Test]*
* A. encryption only
* B. printing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. authorization**</span>
* D. cooling

> **ব্যাখ্যা:** **Active Directory** প্রথমে ইউজারের পরিচয় যাচাই করে (**Authentication** — পাসওয়ার্ড ঠিক আছে কি না) এবং তারপর ওই ইউজার কোন ফোল্ডার, প্রিন্টার বা সার্ভারে ঢুকতে পারবে তার অনুমতি দেয় (**Authorization**)।

> **অন্যান্য অপশনের কাজ:**
> * **Encryption only / Printing / Cooling:** এগুলো AD-এর মূল পরিচয় ও অ্যাক্সেস নিয়ন্ত্রণ কাজের পূর্ণ বর্ণনা নয়।



<br><br><br>

# Prompt
Analyse "Preliminary Analysis- Cloud IT Solution .md" (DO NOT modify anything in this source file).

1. **Extract & Deduplicate:**
   - Separate all questions related to: **[INSERT TOPIC NAME, e.g., Operating Systems & Linux/Windows Admin]**.
   - Merge duplicate questions across exams and combine their exam tags with `&` (e.g., `*[Exam A & Exam B]*`).
   - Create a new `.md` file in the same directory named: `**[INSERT TOPIC NAME].md**`.

2. **Logical Step-by-Step Sequence:**
   - Organize all questions into numbered Parts arranged in a **Zero-to-Hero, step-by-step learning sequence** (Foundations → Core Concepts → Tools/Commands → Advanced/Calculations) so a beginner builds understanding progressively.

3. **Exact Formatting:**
   - **Question:** `<span style="color: #1D4ED8;">**Q1. [Question text]**</span> *[Exam Tag]*`
   - **Options:** Separate `* A.`, `* B.`, `* C.`, `* D.` bullet lines (no standalone `Answer:` line for MCQs).
   - **Correct Answer Highlight:** `* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**X. [Correct Option]**</span>`
   - **Explanation Blockquote:**
     > **ব্যাখ্যা:** [Beginner-friendly Bangla explanation of the core concept + a practical/real-life or banking **উদাহরণ:**]
     
> **অন্যান্য অপশনের কাজ:**
     > * **[Option Name]:** [Clear, beginner-friendly Bangla explanation of every remaining incorrect option with examples where helpful.]

4. **Quick Exam Revision Summary:**
   - Add a `## Quick Exam Revision Summary` section at the end with concise comparison tables (Concept/Mechanism, Key Rule/Distinction, and Practical Example) for last-minute exam review.