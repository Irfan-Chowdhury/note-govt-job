### Q1–Q50: Organized Questions with Detailed Bangla Explanations

<span style="color: #1D4ED8;">**Q1. Which transport layer protocol operates in a connection-oriented, connection-based, reliable, real-time streaming environment, typically associated with live communications?**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Transmission Control Protocol (TCP)**</span>
* B. User Datagram Protocol (UDP)
* C. Internet Control Message Protocol (ICMP)
* D. Address Resolution Protocol (ARP)

> **ব্যাখ্যা:** প্রশ্নের বিবৃতি ও প্রদত্ত উত্তরপত্র অনুযায়ী **TCP (Transmission Control Protocol)** একটি connection-oriented (সংযোগ-ভিত্তিক) এবং reliable (নির্ভরযোগ্য) transport layer প্রোটোকল, যা ডেটার ক্রম ঠিক রাখে, হারানো প্যাকেট পুনরায় পাঠায় এবং ডেটা ডেলিভারির নিশ্চয়তা দেয়। (যদিও বাস্তবে ultra-low-latency live streaming-এ UDP বেশি ব্যবহৃত হয়, তবে প্রদত্ত প্রশ্ন ও PDF key অনুযায়ী এখানে TCP-কে সঠিক ধরা হয়েছে।)
> **অন্যান্য অপশনের কাজ:**
> * **UDP:** Connection-less ও দ্রুত প্রোটোকল, যা live streaming, VoIP বা online gaming-এ ব্যবহৃত হয় তবে delivery guarantee দেয় না।
> * **ICMP:** নেটওয়ার্ক ডায়াগনস্টিকস ও error reporting-এ ব্যবহৃত হয় (যেমন `ping` কমান্ডে)।
> * **ARP:** পরিচিত IP address-এর বিপরীতে স্থানীয় নেটওয়ার্কে MAC address খুঁজে বের করে।
> 
> 

<span style="color: #1D4ED8;">**Q2. Which of the following does Domain Name to IP mapping?**</span>

* A. HTTP
* B. SMTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. DNS**</span>
* D. Telnet

> **ব্যাখ্যা:** **DNS (Domain Name System)** মানুষের পড়ার উপযোগী ডোমেইন নামকে (যেমন `google.com`) মেশিনের বোঝার উপযোগী IP address-এ রূপান্তর করে। এটিকে ইন্টারনেটের ফোনবুকও বলা হয়।
> **অন্যান্য অপশনের কাজ:**
> * **HTTP:** ওয়েব ব্রাউজার ও ওয়েব সার্ভারের মধ্যে ওয়েবপেজ আদান-প্রদানের প্রোটোকল।
> * **SMTP:** ইমেইল পাঠানোর (send/relay) স্ট্যান্ডার্ড প্রোটোকল।
> * **Telnet:** রিমোট কম্পিউটারে টেক্সট-ভিত্তিক কমান্ড লাইন সংযোগ স্থাপনের পুরনো প্রোটোকল।
> 
> 

<span style="color: #1D4ED8;">**Q3. The ______ OSI layer establishes, manages and terminates logical connections between applications.**</span>

* A. Transport
* B. Network
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Session**</span>
* D. Data link

> **ব্যাখ্যা:** OSI মডেলের **Session layer (Layer 5)** দুটি ডিভাইসের অ্যাপ্লিকেশনের মধ্যে সেশন বা logical সংযোগ তৈরি (establish), পরিচালনা (manage/synchronize) এবং শেষ (terminate) করে।
> **অন্যান্য অপশনের কাজ:**
> * **Transport (Layer 4):** End-to-end ডেটা ডেলিভারি, segmentation ও flow/error control করে।
> * **Network (Layer 3):** Logical addressing (IP) ও ভিন্ন নেটওয়ার্কের মধ্যে routing করে।
> * **Data link (Layer 2):** একই লিংকে physical addressing (MAC) ও framing/error detection করে।
> 
> 

<span style="color: #1D4ED8;">**Q4. In a network, the response and transit time is used to assess**</span>

* A. Reliability
* B. Longevity
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Performance**</span>
* D. Security

> **ব্যাখ্যা:** নেটওয়ার্কে কোনো অনুরোধ পাঠালে সাড়া আসতে কত সময় লাগে (**response time**) এবং ডেটা এক প্রান্ত থেকে অন্য প্রান্তে যেতে কত সময় নেয় (**transit time**), তা দিয়ে মূলত নেটওয়ার্কের **Performance** (কর্মক্ষমতা/গতি) মূল্যায়ন করা হয়। এর সাথে throughput ও latency-ও যুক্ত থাকে।

<span style="color: #1D4ED8;">**Q5. Which Routing Protocol Uses Hop Count as a Metric?**</span>

* A. OSPF
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. RIP**</span>
* C. BGP
* D. EIGRP

> **ব্যাখ্যা:** **RIP (Routing Information Protocol)** পাথ নির্বাচনের মেট্রিক হিসেবে **Hop Count** ব্যবহার করে (সর্বোচ্চ ১৫ hop অনুমোদিত; ১৬ hop মানে unreachable)।
> **অন্যান্য অপশনের কাজ:**
> * **OSPF:** Link-state প্রোটোকল, যা মেট্রিক হিসেবে **Cost** (bandwidth-এর ওপর ভিত্তি করে) ব্যবহার করে।
> * **BGP:** Autonomous system-গুলোর মধ্যে ইন্টারনেট-স্কেল path-vector রাউটিং প্রোটোকল।
> * **EIGRP:** Cisco-র hybrid/advanced distance-vector প্রোটোকল, যা bandwidth, delay, load ও reliability বিবেচনা করে।
> 
> 

<span style="color: #1D4ED8;">**Q6. Elaboration of VIRUS is ------------**</span>

* A. Versatile Information Research Under Seize
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Vital Information Resources Under Seize.**</span>
* C. Volume of information Resource under Seize
* D. Video Information Resource Under Seize

> **ব্যাখ্যা:** কম্পিউটার বিজ্ঞানে **VIRUS**-এর প্রচলিত পূর্ণরূপ হলো **Vital Information Resources Under Seize**। এটি এমন এক ধরনের ক্ষতিকর প্রোগ্রাম যা অন্য ফাইলের সাথে যুক্ত হয়ে ছড়ায় এবং ব্যবহারকারীর অনুমতি ছাড়াই সিস্টেম বা ডেটার ক্ষতি করতে পারে।

<span style="color: #1D4ED8;">**Q7. Which of the following best describes the CIA Triad in information security?**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Confidentiality, Integrity, Availability**</span>
* B. Confidentiality, Internet, Authentication
* C. Communication, Integrity, Access
* D. Cryptography, Identification, Authorization

> **ব্যাখ্যা:** ইনফরমেশন সিকিউরিটির মূল ভিত্তি **CIA Triad** বলতে বোঝায়:
> * **Confidentiality:** অনুমোদিত ব্যক্তি ছাড়া অন্য কারও কাছে তথ্য প্রকাশ না হওয়া (গোপনীয়তা)।
> * **Integrity:** তথ্য যেন অননুমোদিতভাবে পরিবর্তিত বা বিকৃত না হয় (অখণ্ডতা)।
> * **Availability:** প্রয়োজনীয় সময়ে অনুমোদিত ব্যবহারকারীর কাছে তথ্য ও সিস্টেম সহজলভ্য থাকা (প্রাপ্যতা)।
> 
> 

<span style="color: #1D4ED8;">**Q8. Which network device connects multiple computers within a Local Area Network (LAN)?**</span>

* A. Modem
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Switch**</span>
* C. Scanner
* D. Printer

> **ব্যাখ্যা:** **Switch** একটি LAN (Local Area Network)-এর ভেতরে একাধিক কম্পিউটার, প্রিন্টার বা অন্যান্য ডিভাইসকে যুক্ত করে এবং MAC address দেখে নির্দিষ্ট গন্তব্যে ফ্রেম পাঠায়।
> **অন্যান্য অপশনের কাজ:**
> * **Modem:** ডিজিটাল সিগন্যালকে অ্যানালগ সিগন্যালে (Modulation) এবং অ্যানালগকে ডিজিটালে (Demodulation) রূপান্তর করে।
> * **Scanner ও Printer:** যথাক্রমে হার্ডকপি স্ক্যান করে ডিজিটাল করা এবং ডিজিটাল ডকুমেন্ট প্রিন্ট করার peripheral ডিভাইস।
> 
> 

<span style="color: #1D4ED8;">**Q9. 12 : 144 :: 15 : ?**</span>

* A. 215
* B. 250
* C. 195
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 225**</span>

> **ব্যাখ্যা:** এটি একটি সংখ্যার বর্গ (square) সম্পর্কিত অ্যানালজি। প্রথম সংখ্যাটিকে বর্গ করলে দ্বিতীয় সংখ্যা পাওয়া যায়: `12^2 = 144`। একই নিয়মে `15^2 = 225`।

<span style="color: #1D4ED8;">**Q10. Which of the following is not antivirus software?**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Win-pro**</span>
* B. AVG
* C. MeAfee
* D. Symantec

> **ব্যাখ্যা:** **Win-pro** কোনো স্বীকৃত অ্যান্টিভাইরাস সফটওয়্যার নয় (সাধারণত এটি কোনো অ্যান্টিভাইরাস স্যুট হিসেবে পরিচিত নয়)। অন্যদিকে **AVG**, **McAfee** (প্রশ্নে MeAfee লেখা) এবং **Symantec** হলো পরিচিত অ্যান্টিভাইরাস ও সিকিউরিটি সফটওয়্যার।

<span style="color: #1D4ED8;">**Q11. Which cryptographic algorithm is asymmetric?**</span>

* A. DES
* B. AES
* C. Triple DES
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. RSA**</span>

> **ব্যাখ্যা:** **RSA** হলো একটি **asymmetric cryptography** অ্যালগরিদম, যেখানে এনক্রিপশন ও ডিক্রিপশনের জন্য আলাদা দুটি কি (Public Key ও Private Key) ব্যবহৃত হয়।
> **অন্যান্য অপশন:** **DES**, **AES** এবং **Triple DES (3DES)**—এই তিনটিই হলো **symmetric** ব্লক সাইফার অ্যালগরিদম, যেখানে একই কি দিয়ে এনক্রিপ্ট ও ডিক্রিপ্ট করা হয়।

<span style="color: #1D4ED8;">**Q12. Which is a Layer 2 Device?**</span>

* A. Router
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Switch**</span>
* C. Gateway
* D. Repeater

> **ব্যাখ্যা:** **Switch** কাজ করে OSI মডেলের **Layer 2 (Data Link Layer)**-এ এবং MAC address-এর ভিত্তিতে ডেটা ফরওয়ার্ড করে।
> **অন্যান্য অপশনের কাজ:**
> * **Repeater:** Layer 1 (Physical Layer) ডিভাইস, যা দুর্বল সিগন্যালকে পুনরায় শক্তিশালী (regenerate) করে।
> * **Router:** Layer 3 (Network Layer) ডিভাইস, যা ভিন্ন নেটওয়ার্কের মধ্যে IP রাউটিং করে।
> * **Gateway:** ভিন্ন প্রোটোকল বা আর্কিটেকচারের নেটওয়ার্কের মধ্যে অনুবাদ/সংযোগ (অনেক সময় উচ্চতর লেয়ারেও) ঘটায়।
> 
> 

<span style="color: #1D4ED8;">**Q13. HTTP stands for**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Hyper Text Transfer Protocol**</span>
* B. HighText Transfer Program
* C. Hyper Transfer Text Process
* D. Hyper Tool Transfer Protocol

> **ব্যাখ্যা:** **HTTP**-এর পূর্ণরূপ হলো **Hyper Text Transfer Protocol**। এটি ওয়েব ক্লায়েন্ট (যেমন ব্রাউজার) এবং ওয়েব সার্ভারের মধ্যে হাইপারটেক্সট, ছবি, ভিডিও ও অন্যান্য ওয়েব রিসোর্স আদান-প্রদানের application-layer প্রোটোকল।

<span style="color: #1D4ED8;">**Q14. Which command is used to test connectivity between devices?**</span>

* A. ipconfig
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. ping**</span>
* C. tracert
* D. nslookup

> **ব্যাখ্যা:** **ping** কমান্ড গন্তব্য হোস্টে ICMP Echo Request পাঠিয়ে এবং Echo Reply গ্রহণ করে দুটি ডিভাইসের মধ্যে নেটওয়ার্ক সংযোগ (reachability) ও round-trip সময় যাচাই করে।
> **অন্যান্য কমান্ডের কাজ:**
> * **ipconfig:** Windows-এ বর্তমান IP address, subnet mask ও default gateway দেখায়।
> * **tracert:** প্যাকেট গন্তব্যে পৌঁছাতে কোন কোন router/hop অতিক্রম করে তার পথ (route) দেখায়।
> * **nslookup:** DNS সার্ভার কুয়েরি করে ডোমেইন নাম বা IP রেকর্ড যাচাই করে।
> 
> 

<span style="color: #1D4ED8;">**Q15. The full form of Malware is ________**</span>

* A. Malfunctioned Software
* B. Multipurpose Software
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Malicious Software**</span>
* D. Malfunctioning of Security

> **ব্যাখ্যা:** **Malware**-এর পূর্ণরূপ হলো **Malicious Software**। এটি এমন যেকোনো সফটওয়্যার বা কোড যা সিস্টেমের ক্ষতি করতে, অননুমোদিত প্রবেশ ঘটাতে বা তথ্য চুরি করতে তৈরি করা হয় (যেমন Virus, Worm, Trojan, Ransomware, Spyware)।

<span style="color: #1D4ED8;">**Q16. What are computer crimes conducted using the Internet called?**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Cyber Crimes**</span>
* B. Computer Hardware Crimes
* C. Software Errors
* D. Network Maintenance

> **ব্যাখ্যা:** ইন্টারনেট, কম্পিউটার সিস্টেম বা ডিজিটাল নেটওয়ার্ক ব্যবহার করে সংঘটিত অপরাধমূলক কর্মকাণ্ডকে **Cyber Crimes** (সাইবার অপরাধ) বলা হয়—যেমন ফিশিং, ডেটা চুরি, হ্যাকিং ও অনলাইন প্রতারণা। সফটওয়্যার ত্রুটি বা নেটওয়ার্ক রক্ষণাবেক্ষণ এর অন্তর্ভুক্ত নয়।

<span style="color: #1D4ED8;">**Q17. What is DHCP?**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Dynamic Host Configuration Protocol**</span>
* B. Data Host Control Protocol
* C. Digital Hypertext Configuration Protocol
* D. Dynamic Hardware Communication Protocol

> **ব্যাখ্যা:** **DHCP**-এর পূর্ণরূপ হলো **Dynamic Host Configuration Protocol**। এটি একটি নেটওয়ার্কে যুক্ত ডিভাইসগুলোকে স্বয়ংক্রিয়ভাবে IP address, subnet mask, default gateway এবং DNS সার্ভারের ঠিকানা বরাদ্দ দেয়, যাতে ম্যানুয়ালি প্রতিটি ডিভাইসে IP বসাতে না হয়।

<span style="color: #1D4ED8;">**Q18. What is Two-Factor Authentication?**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. A security process that requires two different methods of verification**</span>
* B. A method of creating two user accounts
* C. A technique used to store two copies of data
* D. A process of using two passwords only

> **ব্যাখ্যা:** **Two-Factor Authentication (2FA)** হলো এমন একটি নিরাপত্তা ব্যবস্থা যেখানে ব্যবহারকারীর পরিচয় নিশ্চিত করতে ভিন্ন শ্রেণির **দুটি যাচাইকরণ মাধ্যম (factors)** প্রয়োজন হয়—যেমন জানা কিছু (পাসওয়ার্ড/PIN) এবং থাকা কিছু বা বায়োমেট্রিক (OTP, authenticator app বা fingerprint)। শুধু দুটি পাসওয়ার্ড ব্যবহার করলে তা 2FA হয় না।

<span style="color: #1D4ED8;">**Q19. By what other name is the Sequence Control Register known?**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Program Counter**</span>
* B. Instruction Counter
* C. Sequence Register
* D. Controlling Register

> **ব্যাখ্যা:** CPU-তে **Sequence Control Register**-এর অপর নাম হলো **Program Counter (PC)**। এটি মেমোরিতে থাকা পরবর্তী যে নির্দেশটি (instruction) execute হবে, তার মেমোরি ঠিকানা ধরে রাখে।

<span style="color: #1D4ED8;">**Q20. Routing is performed at which layer of the OSI model?**</span>

* A. Physical Layer
* B. Data Link Layer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Network Layer**</span>
* D. Transport Layer

> **ব্যাখ্যা:** OSI মডেলের **Network Layer (Layer 3)** logical IP address ব্যবহার করে একাধিক নেটওয়ার্কের মধ্যে প্যাকেটের সেরা পথ নির্ধারণ করে এবং **Routing** সম্পন্ন করে।

<span style="color: #1D4ED8;">**Q21. Which protocol is used to send an email over the Internet?**</span>

* A. FTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SMTP**</span>
* C. HTTP
* D. SNMP

> **ব্যাখ্যা:** ইন্টারনেটে ইমেইল পাঠানোর মূল প্রোটোকল হলো **SMTP (Simple Mail Transfer Protocol)**।
> **অন্যান্য প্রোটোকলের কাজ:**
> * **FTP:** ফাইল আপলোড ও ডাউনলোড করার প্রোটোকল।
> * **HTTP:** ওয়েব ডেটা আদান-প্রদানের প্রোটোকল।
> * **SNMP:** নেটওয়ার্ক ডিভাইস মনিটর ও ম্যানেজ করার প্রোটোকল।
> 
> 

<span style="color: #1D4ED8;">**Q22. Book : Cover :: Painting : ?**</span>

* A. Example
* B. Wall
* C. Color
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Frame**</span>

> **ব্যাখ্যা:** যেমন একটি বইয়ের বাইরের আবরণ বা সুরক্ষা হিসেবে **Cover** থাকে, তেমনি একটি ছবির চারপাশে সীমানা ও সুরক্ষা হিসেবে **Frame** ব্যবহৃত হয়। তাই সঠিক সম্পর্ক হলো **Frame**।

<span style="color: #1D4ED8;">**Q23. Which is a Class A IP Address?**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 10.25.16.5**</span>
* B. 172.16.10.1
* C. 192.168.1.10
* D. 224.0.0.5

> **ব্যাখ্যা:** Classful IPv4 addressing অনুযায়ী Class A-এর প্রথম octet সাধারণত **1 থেকে 126** (বা 0–127) রেঞ্জে থাকে; তাই **10.25.16.5** একটি Class A IP address (যা private IP রেঞ্জ `10.0.0.0/8`-এর অন্তর্ভুক্ত)।
> **অন্যান্য অপশনের শ্রেণি:**
> * **172.16.10.1:** Class B (128–191 প্রথম octet)।
> * **192.168.1.10:** Class C (192–223 প্রথম octet)।
> * **224.0.0.5:** Class D (224–239 প্রথম octet, multicast-এর জন্য)।
> 
> 

<span style="color: #1D4ED8;">**Q24. Which of the following is an Administrative Control?**</span>

* A. Security Guards
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. User Training Program**</span>
* C. Smart Cards
* D. Encryption

> **ব্যাখ্যা:** **Administrative Control** হলো নীতিমালা, নির্দেশিকা, প্রক্রিয়া ও সচেতনতামূলক কার্যক্রম—যেমন **User Training Program**।
> **অন্যান্য অপশনের ধরন:**
> * **Security Guards:** Physical control (ভৌত নিরাপত্তা)।
> * **Smart Cards:** সাধারণত Physical/access token বা logical/technical authentication মাধ্যম।
> * **Encryption:** Technical/cryptographic control (প্রযুক্তিগত নিরাপত্তা)।
> 
> 

<span style="color: #1D4ED8;">**Q25. Which of the following is the most secure practice for protecting a computer system?**</span>

* A. Share passwords with colleagues.
* B. Disable antivirus software.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Regularly update the operating system.**</span>
* D. Use the same password for every account.

> **ব্যাখ্যা:** নিয়মিত **Operating System আপডেট** করলে পরিচিত নিরাপত্তা দুর্বলতা বা বাগগুলোর জন্য নির্মাতার পাঠানো security patch ইনস্টল হয়, ফলে আক্রমণকারীরা পুরনো ত্রুটি কাজে লাগাতে পারে না। পাসওয়ার্ড শেয়ার করা, একই পাসওয়ার্ড সব জায়গায় ব্যবহার করা বা অ্যান্টিভাইরাস বন্ধ রাখা নিরাপত্তার জন্য ক্ষতিকর।

<span style="color: #1D4ED8;">**Q26. What is Firewall?**</span>

* A. A device used for printing documents
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. A network security system that filters network traffic**</span>
* C. A software used for creating presentations
* D. A device used for storing data

> **ব্যাখ্যা:** **Firewall** হলো একটি হার্ডওয়্যার বা সফটওয়্যারভিত্তিক নেটওয়ার্ক নিরাপত্তা ব্যবস্থা, যা পূর্বনির্ধারিত নিরাপত্তা নিয়ম অনুযায়ী ইনকামিং ও আউটগোয়িং নেটওয়ার্ক ট্রাফিক **filter** (অনুমতি বা ব্লক) করে অননুমোদিত প্রবেশ ঠেকায়।

<span style="color: #1D4ED8;">**Q27. ------- is a means of regaining access to a compromised system by installing software or configuring existing software to enable remote access under attacker-defined conditions.**</span>

* A. Spyware
* B. Ransomware
* C. Cross-site Scripting
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Backdoor**</span>

> **ব্যাখ্যা:** **Backdoor** হলো এমন একটি গোপন প্রবেশপথ বা পদ্ধতি, যা দিয়ে আক্রমণকারী সাধারণ authentication বাইপাস করে আগে থেকেই আক্রান্ত সিস্টেমে দূর থেকে (remotely) পুনরায় প্রবেশ করতে পারে।
> **অন্যান্য অপশনের কাজ:**
> * **Spyware:** গোপনে ব্যবহারকারীর কার্যক্রম বা তথ্য সংগ্রহ করে।
> * **Ransomware:** ফাইল বা সিস্টেম এনক্রিপ্ট করে মুক্তিপণ দাবি করে।
> * **Cross-site Scripting (XSS):** ওয়েবপেজে ক্ষতিকর স্ক্রিপ্ট ঢুকিয়ে অন্য ব্যবহারকারীর ব্রাউজারে চালায়।
> 
> 

<span style="color: #1D4ED8;">**Q28. Router processes packets at 1 Gbps; if 10 packets (1200 bytes each) arrive at once, queuing delay for the 10th packet (in µs) is:**</span>

* A. 96
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 86.4**</span>
* C. 115.2
* D. 120

> **ব্যাখ্যা:** প্রতিটি প্যাকেটের আকার `1200 bytes = 1200 × 8 = 9600 bits`।
> ট্রান্সমিশন/প্রসেসিং হার `1 Gbps = 10^9 bits/sec`।
> একটি প্যাকেট প্রসেস করতে সময় লাগে:
> `9600 / 10^9 sec = 9.6 × 10^-6 sec = 9.6 µs`।
> ১০ম প্যাকেটটি শুরু হওয়ার আগে আগের ৯টি প্যাকেট (১ম থেকে ৯ম) প্রসেস হতে হবে। তাই ১০ম প্যাকেটের queuing delay হলো:
> `9 × 9.6 µs = 86.4 µs`।

<span style="color: #1D4ED8;">**Q29. Which of the items listed below is the least strong security protocol?**</span>

* A. SFTP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SMTP**</span>
* C. SSL
* D. HTTPS

> **ব্যাখ্যা:** সাধারণ **SMTP** প্রোটোকলে নিজস্বভাবে কোনো এনক্রিপশন বা শক্তিশালী নিরাপত্তা ব্যবস্থা থাকে না (যদি না STARTTLS বা আলাদা নিরাপত্তা যুক্ত করা হয়)। তাই প্রদত্ত অপশনগুলোর মধ্যে এটি সবচেয়ে কম নিরাপদ।
> **অন্যান্য অপশন:** **HTTPS** (HTTP over TLS/SSL), **SSL** (সিকিউর সকেট প্রোটোকল) এবং **SFTP** (SSH File Transfer Protocol) এনক্রিপ্টেড যোগাযোগ নিশ্চিত করে।

<span style="color: #1D4ED8;">**Q30. What of the following is a useful technique of Password security?**</span>

* A. Storing passwords in a text file
* B. Encryption
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Salted Hash**</span>
* D. Plain text storage

> **ব্যাখ্যা:** পাসওয়ার্ড নিরাপদ রাখতে **Salted Hash** অত্যন্ত কার্যকর। এখানে প্রতিটি পাসওয়ার্ডের সাথে একটি র‍্যান্ডম **salt** যুক্ত করে cryptographic hash তৈরি করা হয়, ফলে একই পাসওয়ার্ডের হ্যাশ ভিন্ন হয় এবং rainbow table বা precomputed attack ঠেকানো যায়। Plain text বা সাধারণ টেক্সট ফাইলে পাসওয়ার্ড রাখা অত্যন্ত ঝুঁকিপূর্ণ।

<span style="color: #1D4ED8;">**Q31. Which of the following is a guided transmission medium?**</span>

* A. Radiowave
* B. Microwave
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Coaxial Cable**</span>
* D. Infrared

> **ব্যাখ্যা:** **Guided media** বা wired medium-এ সিগন্যাল নির্দিষ্ট ভৌত তার বা ক্যাবলের ভেতর দিয়ে প্রবাহিত হয়—যেমন **Coaxial Cable**, Twisted Pair ও Fiber Optic Cable। অন্যদিকে Radiowave, Microwave এবং Infrared হলো **Unguided (wireless)** transmission medium।

<span style="color: #1D4ED8;">**Q32. UDP is a ______ protocol.**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Connection-less**</span>
* B. Connection-oriented
* C. Application layer
* D. Network access layer

> **ব্যাখ্যা:** **UDP (User Datagram Protocol)** হলো transport layer-এর একটি **connection-less** প্রোটোকল। এটি ডেটা পাঠানোর আগে সংযোগ স্থাপন বা handshake করে না এবং acknowledgment/retransmission ছাড়াই দ্রুত datagram পাঠায়।

<span style="color: #1D4ED8;">**Q33. If data is stored in a SQL database, which attack is possible to hack the data?**</span>

* A. Phishing Attack
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. SQL Injection Attack**</span>
* C. DDoS Attack
* D. Man-in-the-Middle Attack

> **ব্যাখ্যা:** ব্যবহারকারীর ইনপুট সঠিকভাবে যাচাই না করলে আক্রমণকারী ইনপুটের মাধ্যমে ক্ষতিকর SQL কমান্ড ঢুকিয়ে ডেটাবেস কোয়েরির আচরণ বদলে দিতে পারে—একেই **SQL Injection Attack** বলে। এর মাধ্যমে গোপন ডেটা দেখা, পরিবর্তন বা মুছে ফেলা সম্ভব হতে পারে।

<span style="color: #1D4ED8;">**Q34. Which of the following is the best practice before installing new software on a bank computer?**</span>

* A. Disable the firewall permanently.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Verify that the software is from a trusted source.**</span>
* C. Turn off the antivirus permanently.
* D. Remove all existing software.

> **ব্যাখ্যা:** ব্যাংকের মতো উচ্চ-নিরাপত্তাসম্পন্ন সিস্টেমে নতুন সফটওয়্যার ইনস্টল করার আগে সেটি **trusted source** (নির্ভরযোগ্য উৎস, অফিসিয়াল ওয়েবসাইট বা অনুমোদিত ডিস্ট্রিবিউটর) থেকে এসেছে কি না এবং ডিজিটাল সিগনেচার/হ্যাশ ঠিক আছে কি না তা যাচাই করা সবচেয়ে নিরাপদ অভ্যাস।

<span style="color: #1D4ED8;">**Q35. Which cable is commonly used for analog CCTV cameras?**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Coaxial Cable**</span>
* B. Fiber Optic Cable
* C. HDMI Cable
* D. SATA Cable

> **ব্যাখ্যা:** ঐতিহ্যবাহী অ্যানালগ CCTV ক্যামেরা (যেমন CVBS, HD-TVI, HD-CVI, AHD) থেকে ভিডিও সিগন্যাল পরিবহনে সাধারণত **Coaxial Cable** (যেমন RG59 বা RG6) ব্যবহৃত হয়।
> **অন্যান্য ক্যাবলের ব্যবহার:**
> * **Fiber Optic:** দীর্ঘ দূরত্বে উচ্চ গতির অপটিক্যাল সিগন্যাল।
> * **HDMI:** অডিও ও ভিডিও ডিজিটাল সিগন্যাল (মনিটর/টিভি/প্রজেক্টরে)।
> * **SATA:** মাদারবোর্ডের সাথে HDD/SSD/অপটিক্যাল ড্রাইভ যুক্ত করতে।
> 
> 

<span style="color: #1D4ED8;">**Q36. Address block 192.168.16.0/20 contains ______ IP addresses.**</span>

* A. 1024
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 4096**</span>
* C. 2048
* D. 65536

> **ব্যাখ্যা:** IPv4 অ্যাড্রেসের মোট বিট ৩২টি এবং prefix length `/20` হলে host bit বাকি থাকে `32 - 20 = 12` বিট।
> তাই এই ব্লকে মোট IP address-এর সংখ্যা:
> `2^12 = 4096`।

<span style="color: #1D4ED8;">**Q37. The ______ layer of the TCP/IP model is responsible for port binding.**</span>

* A. Application
* B. Internet
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Transport**</span>
* D. Network

> **ব্যাখ্যা:** TCP/IP মডেলের **Transport layer** (TCP ও UDP) **port number** ব্যবহার করে নির্দিষ্ট অ্যাপ্লিকেশন বা প্রসেসের সাথে সংযোগ/সকেট যুক্ত করে (port binding ও multiplexing/demultiplexing)।

<span style="color: #1D4ED8;">**Q38. Which device operates at the network layer and is used to connect different networks?**</span>

* A. Hub
* B. Switch
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Router**</span>
* D. Repeater

> **ব্যাখ্যা:** **Router** নেটওয়ার্ক লেয়ারে কাজ করে এবং IP address দেখে একাধিক ভিন্ন নেটওয়ার্ককে (যেমন LAN ও WAN/Internet) সংযুক্ত করে ডেটা প্যাকেট সঠিক পথে পাঠায়। Hub ও Switch মূলত স্থানীয় নেটওয়ার্কে ডিভাইস যুক্ত করতে ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q39. What is the HTTPs Port Number?**</span>

* A. 21
* B. 80
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 443**</span>
* D. 2

> **ব্যাখ্যা:** **HTTPS** (HTTP over TLS/SSL)-এর ডিফল্ট পোর্ট নম্বর হলো **443**।
> **অন্যান্য পোর্ট:** **21** সাধারণত FTP control-এর জন্য এবং **80** সাধারণত unencrypted HTTP-এর জন্য ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q40. Which switching technique is used by the Internet?**</span>

* A. Circuit Switching
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Packet Switching**</span>
* C. Message Switching
* D. Bus Switching

> **ব্যাখ্যা:** ইন্টারনেট মূলত **Packet Switching** পদ্ধতিতে কাজ করে। এখানে ডেটাকে ছোট ছোট প্যাকেটে ভাগ করে আলাদা বা একই পথে নেটওয়ার্ক দিয়ে পাঠানো হয় এবং গন্তব্যে পৌঁছে তা পুনরায় সাজানো হয়।

<span style="color: #1D4ED8;">**Q41. Which one is the Main Memory?**</span>

* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. RAM**</span>
* B. ROM
* C. HDD
* D. Floppy

> **ব্যাখ্যা:** কম্পিউটারের **Main Memory** বা Primary Memory বলতে সাধারণত **RAM (Random Access Memory)**-কে বোঝায়, যেখানে CPU বর্তমানে চলমান প্রোগ্রাম ও ডেটা দ্রুত অ্যাক্সেস করার জন্য রাখে। ROM firmware/boot নির্দেশের জন্য ব্যবহৃত হয়, আর HDD ও Floppy হলো secondary storage।

<span style="color: #1D4ED8;">**Q42. Which of the following describes investigating moral conduct concerning the digital media landscape?**</span>

* A. Cyber law
* B. Cyber safety
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Cyber ethics**</span>
* D. Cyber security

> **ব্যাখ্যা:** ডিজিটাল মাধ্যম ও অনলাইন পরিবেশে মানুষের নৈতিক আচরণ, সঠিক-ভুল এবং দায়িত্বশীলতা নিয়ে আলোচনা ও বিচার-বিশ্লেষণকে **Cyber ethics** বলে।
> **অন্যান্য ধারণার পার্থক্য:**
> * **Cyber law:** সাইবার অপরাধ ও ডিজিটাল কার্যক্রম নিয়ন্ত্রণকারী আইন।
> * **Cyber safety:** অনলাইনে ব্যবহারকারীদের নিরাপদ থাকার অভ্যাস ও সতর্কতা।
> * **Cyber security:** সিস্টেম, নেটওয়ার্ক ও ডেটাকে সাইবার আক্রমণ থেকে রক্ষা করার প্রযুক্তি ও প্রক্রিয়া।
> 
> 

<span style="color: #1D4ED8;">**Q43. What is the broadcast address of 192.168.10.1/26?**</span>

* A. 192.168.10.0
* B. 192.168.10.62
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 192.168.10.63**</span>
* D. 192.168.10.255

> **ব্যাখ্যা:** `/26` subnet mask হলো `255.255.255.192`।
> চতুর্থ octet-এ block size হলো `256 - 192 = 64`।
> তাই `192.168.10.1`-এর সাবনেট শুরু হয় **192.168.10.0** (network address) থেকে এবং শেষ হয় **192.168.10.63**-এ।
> অতএব এই সাবনেটের broadcast address হলো **192.168.10.63** (usable host IP `192.168.10.1` থেকে `192.168.10.62` পর্যন্ত)।

<span style="color: #1D4ED8;">**Q44. A bank employee uses Microsoft Outlook to receive emails. Which protocol downloads emails to the local computer and usually removes them from the mail server?**</span>

* A. SMTP
* B. IMAP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. POP3**</span>
* D. SNMP

> **ব্যাখ্যা:** **POP3 (Post Office Protocol version 3)** মেইল সার্ভার থেকে ইমেইল ডাউনলোড করে লোকাল ডিভাইসে নিয়ে আসে এবং সাধারণত সার্ভার থেকে মুছে ফেলে। অন্যদিকে **IMAP** ইমেইলগুলো সার্ভারের ফোল্ডারে রেখে সিঙ্ক্রোনাইজ করে, যাতে একাধিক ডিভাইস থেকে দেখা যায়; আর **SMTP** ইমেইল পাঠানোর কাজে ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**Q45. Which of the following is not a malware?**</span>

* A. Virus
* B. Worm
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Bug**</span>
* D. Trojan

> **ব্যাখ্যা:** **Bug** হলো সফটওয়্যার বা কোডের একটি সাধারণ ত্রুটি বা ভুল, যা ইচ্ছাকৃত ক্ষতিকর প্রোগ্রাম বা ম্যালওয়্যার নয় (যদিও কোনো কোনো bug নিরাপত্তার ত্রুটি তৈরি করতে পারে)। অন্যদিকে **Virus**, **Worm** এবং **Trojan** হলো ম্যালওয়্যারের ধরন।

<span style="color: #1D4ED8;">**Q46. Which of the following does the FTP protocol use?**</span>

* A. IP
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. TCP**</span>
* C. UDP
* D. SMTP

> **ব্যাখ্যা:** **FTP (File Transfer Protocol)** ফাইল আদান-প্রদানের সময় কোনো ডেটা যেন হারিয়ে না যায় বা ক্রম নষ্ট না হয়, সেজন্য **TCP (Transmission Control Protocol)**-এর নির্ভরযোগ্য সংযোগ ব্যবহার করে (সাধারণত কন্ট্রোলের জন্য পোর্ট ২১ এবং ডেটার জন্য পোর্ট ২০/প্যাসিভ পোর্ট ব্যবহৃত হয়)।

<span style="color: #1D4ED8;">**Q47. What is the primary function of Network Address Translation (NAT)?**</span>

* A. Encrypt network traffic
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Convert private IP addresses into public IP addresses**</span>
* C. Assign MAC addresses
* D. Block viruses

> **ব্যাখ্যা:** **NAT (Network Address Translation)**-এর প্রধান কাজ হলো লোকাল নেটওয়ার্কের **private IP address**-গুলোকে ইন্টারনেটে ব্যবহারযোগ্য **public IP address**-এ (অনেক সময় পোর্ট নম্বরসহ PAT/NAPT-এর মাধ্যমে) রূপান্তর করা, যাতে একাধিক ডিভাইস একটি বা অল্প কয়েকটি পাবলিক IP শেয়ার করে ইন্টারনেট ব্যবহার করতে পারে।

<span style="color: #1D4ED8;">**Q48. Which command is used to find the MAC (Physical) address of a computer in Windows?**</span>

* A. ping
* B. tracert
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. ipconfig /all**</span>
* D. nslookup

> **ব্যাখ্যা:** Windows কমান্ড প্রম্পটে **ipconfig /all** চালালে প্রতিটি নেটওয়ার্ক অ্যাডাপ্টারের বিস্তারিত তথ্য দেখা যায়, যার মধ্যে **Physical Address** (অর্থাৎ MAC address), IPv4/IPv6 address, DHCP ও DNS সার্ভারের তথ্য অন্তর্ভুক্ত থাকে।

<span style="color: #1D4ED8;">**Q49. Which is a Private IP Address?**</span>

* A. 8.8.8.8
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 172.16.5.10**</span>
* C. 200.1.1.1
* D. 150.10.10.5

> **ব্যাখ্যা:** RFC 1918 অনুযায়ী Private IPv4 রেঞ্জগুলো হলো:
> * `10.0.0.0` – `10.255.255.255` (`/8`)
> * `172.16.0.0` – `172.31.255.255` (`/12`)
> * `192.168.0.0` – `192.168.255.255` (`/16`)
> তাই **172.16.5.10** একটি Private IP address। বাকিগুলো (`8.8.8.8`—Google Public DNS, `200.1.1.1`, `150.10.10.5`) Public IP address।
> 
> 

<span style="color: #1D4ED8;">**Q50. What is the Port number of HTTPS?**</span>

* A. 21
* B. 25
* C. 80
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 443**</span>

> **ব্যাখ্যা:** **HTTPS**-এর স্ট্যান্ডার্ড পোর্ট নম্বর হলো **443**। তুলনামূলকভাবে **21** FTP-এর জন্য, **25** SMTP-এর জন্য এবং **80** সাধারণ HTTP-এর জন্য ব্যবহৃত হয়।
