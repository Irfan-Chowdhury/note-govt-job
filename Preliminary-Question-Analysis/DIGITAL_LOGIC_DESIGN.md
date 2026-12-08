# Digital Logic Design/Circuits — Step-by-Step Study Guide & Previous Questions

> **শেখার ক্রম (Learning Path):** এই ফাইলটি **Zero-to-Hero** ধাপে সাজানো হয়েছে:  
> **Part 1 (Number Systems & Conversions)** $\to$ **Part 2 (Binary Arithmetic, 2's Complement & Bitwise)** $\to$ **Part 3 (Logic Gates & Boolean Algebra)** $\to$ **Part 4 (Combinational Circuits)** $\to$ **Part 5 (Sequential Circuits: Flip-Flops & Counters)**।

---

## Part 1: Number Systems, Base Conversions & Digital Codes (14)

<span style="color: #1D4ED8;">**Q1. On which number system does computer work?**</span> *[35. Janata Bank — AEO-(IT) - 2015]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Binary**</span>
* B. Decimal
* C. Octal
* D. Hexadecimal

> **ব্যাখ্যা:** কম্পিউটারের ভেতরে থাকা কোটি কোটি ট্রানজিস্টর কেবল দুটি বৈদ্যুতিক অবস্থা বোঝে—**ON (5V / 1)** এবং **OFF (0V / 0)**। তাই কম্পিউটার সম্পূর্ণভাবে **Binary (Base-2)** সংখ্যা পদ্ধতিতে কাজ করে। **উদাহরণ:** কিবোর্ডে `A` চাপলেও কম্পিউটার সেটিকে `01000001` হিসেবে প্রসেস করে।
> **অন্যান্য অপশনের কাজ :**
> * **Decimal (Base-10):** মানুষ দৈনন্দিন জীবনে `0–9` ব্যবহার করে।
> * **Octal (Base-8):** `0–7` অঙ্ক ব্যবহার হয়; ৩ বিট বাইনারি সংক্ষেপে লিখতে ব্যবহৃত হয় (যেমন Linux `chmod 755`)।
> * **Hexadecimal (Base-16):** `0–9` ও `A–F` ব্যবহার হয়; ৪ বিট বাইনারি বা মেমোরি অ্যাড্রেস/MAC অ্যাড্রেস সংক্ষেপে লিখতে ব্যবহৃত হয়।

---

<span style="color: #1D4ED8;">**Q2. Binary circuit elements have:**</span> *[34. Bangladesh Bank — Assistant Director (IT) - 2016]*
* A. One stable state
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Two stable states**</span>
* C. Three stable states
* D. None of these

> **ব্যাখ্যা:** ডিজিটাল বা বাইনারি সার্কিট (যেমন Flip-Flop বা Switch) **Bistable** হয়—অর্থাৎ এর **২টি স্থিতিশীল অবস্থা (Two stable states)** থাকে: `HIGH (1)` এবং `LOW (0)`। **উদাহরণ:** ঘরের লাইটের সুইচ হয় পুরোপুরি ON (`1`) থাকবে, নয়তো OFF (`0`)—মাঝামাঝি কোনো স্থায়ী অবস্থা নেই।

---

<span style="color: #1D4ED8;">**Q3. What is the decimal value of the binary number 111?**</span> *[8. Officer IT-2026]*
* A. 3
* B. 5
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 7**</span>
* D. 9

> **ব্যাখ্যা:** বাইনারি থেকে ডেসিমেলে নিতে ডান দিক থেকে `1, 2, 4, 8...` ($2^0, 2^1, 2^2...$) দিয়ে গুণ করে যোগ করতে হয়।  
> **হিসাব:** $(111)_2 = (1 \times 4) + (1 \times 2) + (1 \times 1) = 4 + 2 + 1 = \mathbf{7}$।

---

<span style="color: #1D4ED8;">**Q4. What is the decimal equivalent of the binary number 101101?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. 35
* B. 43
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 45**</span>
* D. 53

> **ব্যাখ্যা:** ডান থেকে বামে $2$-এর ঘাত (`32, 16, 8, 4, 2, 1`) বসিয়ে যেখানে `1` আছে সেগুলো যোগ করি:  
> **হিসাব:** $(101101)_2 = 32 + 0 + 8 + 4 + 0 + 1 = \mathbf{45}$।

---

<span style="color: #1D4ED8;">**Q5. Convert binary 110101 to decimal.**</span> *[Latest: AME (Combined Bank - 27.11.2026)]*
* A. 43
* B. 45
* C. 47
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 53**</span>

> **ব্যাখ্যা:** ৬-বিট পজিশন (`32, 16, 8, 4, 2, 1`) অনুযায়ী `1` থাকা অঙ্কগুলো যোগ করি:  
> **হিসাব:** $(110101)_2 = 32 + 16 + 0 + 4 + 0 + 1 = \mathbf{53}$।

---

<span style="color: #1D4ED8;">**Q6. The decimal value of binary 10110110 is:**</span> *[1. Combined Bank (AP)-31.10.2026]*
* A. 172
* B. 180
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 182**</span>
* D. 190

> **ব্যাখ্যা:** ৮-বিট পজিশন (`128, 64, 32, 16, 8, 4, 2, 1`) অনুযায়ী:  
> **হিসাব:** $128 + 0 + 32 + 16 + 0 + 4 + 2 + 0 = \mathbf{182}$।

---

<span style="color: #1D4ED8;">**Q7. $(111111110)_2 = ?$**</span> *[36. Sonali Bank — Senior Officer (IT) - 2013]*
* A. 256
* B. 511
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 510**</span>
* D. 512

> **ব্যাখ্যা:** এখানে মোট ৯টি বিট আছে (প্রথম ৮টি `1` এবং শেষটি `0`)। শর্টকাট: ৯টি `1` (`111111111`) মানে $2^9 - 1 = 512 - 1 = 511$; যেহেতু শেষের `1` (`+1`) নেই, তাই মান হবে $511 - 1 = \mathbf{510}$।

---

<span style="color: #1D4ED8;">**Q8. Convert $(101.101)_2$ into a decimal number.**</span> *[7. 49th Special BCS-2025 (ICT)]*
* A. 4.525
* B. 4.535
* C. 5.515
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 5.625**</span>

> **ব্যাখ্যা:** দশমিকের আগের অংশ পূর্ণসংখ্যা ($4 + 0 + 1 = 5$) এবং দশমিকের পরের অংশ ভগ্নাংশ ($0.5, 0.25, 0.125$ অর্থাৎ $2^{-1}, 2^{-2}, 2^{-3}$)।  
> **হিসাব:** $5 + (1 \times 0.5) + (0 \times 0.25) + (1 \times 0.125) = 5 + 0.5 + 0.125 = \mathbf{5.625}$।

---

<span style="color: #1D4ED8;">**Q9. Convert: $15_{10} = (?)_2$**</span> *[5. Senior Officer (IT)-22.05.2026]*
* A. 1010
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 1111**</span>
* C. 1101
* D. 1001

> **ব্যাখ্যা:** $15$-কে $2$ দিয়ে ভাগ করতে থাকলে বা `8, 4, 2, 1` যোগ করলে: $8 + 4 + 2 + 1 = 15 \implies \mathbf{1111_2}$।

---

<span style="color: #1D4ED8;">**Q10. What is the Hexadecimal form of $(2016)_{10}$?**</span> *[35. Janata Bank — AEO-(IT) - 2015]*
* A. 5A0
* B. 7A0
* C. 5E0
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 7E0**</span>

> **ব্যাখ্যা:** ডেসিমেল থেকে হেক্সাডেসিমেলে নিতে $16$ দিয়ে ভাগ করে ভাগশেষ নিচ থেকে ওপরে লিখতে হয়:  
> * $2016 \div 16 = 126$, ভাগশেষ = **0**  
> * $126 \div 16 = 7$, ভাগশেষ = **14 (`E`)**  
> * $7 \div 16 = 0$, ভাগশেষ = **7**  
> সুতরাং উত্তর = **$(7E0)_{16}$**।

---

<span style="color: #1D4ED8;">**Q11. What is the hexadecimal value of $1111011011_2$?**</span> *[6. 49th Special BCS-2025 (CS)]*
* A. 3BD
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 3DB**</span>
* C. 3CB
* D. 3DA

> **ব্যাখ্যা:** বাইনারি থেকে হেক্সাডেসিমেলে নিতে ডান দিক থেকে **৪ বিট করে** গ্রুপ করতে হয়:  
> **হিসাব:** `0011` (`3`) | `1101` (`13 = D`) | `1011` (`11 = B`) $\implies \mathbf{3DB}$।

---

<span style="color: #1D4ED8;">**Q12. Which of the following is the octal equivalent of the hexadecimal number 7B5?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. 735
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 3665**</span>
* C. 7551
* D. 7561

> **ব্যাখ্যা:** হেক্স থেকে অক্টালে যাওয়ার সহজ উপায়: **Hex $\to$ ৪-বিট Binary $\to$ ৩-বিট করে Octal**।  
> * **Step 1 (4-bit Binary):** `7` = `0111`, `B (11)` = `1011`, `5` = `0101` $\implies$ `0111 1011 0101`  
> * **Step 2 (3-bit Group):** `011` (`3`) | `110` (`6`) | `110` (`6`) | `101` (`5`) $\implies \mathbf{(3665)_8}$।

---

<span style="color: #1D4ED8;">**Q13. Convert: $(1E.53)_{16} = (?)_8$**</span> *[4. Senior Officer (IT)-25.07.2026]*
* A. $(35.246)_8$
* B. $(46.246)_8$
* C. $(26.246)_8$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. $(36.246)_8$**</span>

> **ব্যাখ্যা:** **Hex $\to$ ৪-বিট Binary $\to$ ৩-বিট Octal**:  
> * **পূর্ণাংশ `1E`:** `0001 1110` $\to$ ৩ বিট করে `011` (`3`), `110` (`6`) $\implies$ `36`  
> * **ভগ্নাংশ `.53`:** `0101 0011` (ডানে `0` বাড়িয়ে) $\to$ `010` (`2`), `100` (`4`), `110` (`6`) $\implies$ `.246`  
> সুতরাং উত্তর = **$(36.246)_8$**।

---

<span style="color: #1D4ED8;">**Q14. Which of the following numbers is the next sequence number of $77_{(8)}$ in Octal number system?**</span> *[13. Nuclear Power Plant (NPCBL) - 2022/2023]*
* A. 88
* B. 80
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 100**</span>
* D. 99

> **ব্যাখ্যা:** **Octal (Base-8)** পদ্ধতিতে সর্বোচ্চ অঙ্ক হলো `7` (এখানে `8` বা `9` নেই)। তাই `77` এর সাথে `1` যোগ করলে `7+1 = 10` (0 বসবে, হাতে 1) এবং পরের `7+1 = 10`, অর্থাৎ **$(100)_8$** হবে। (যেমন ডেসিমেলে `99 + 1 = 100` হয়)।

---

## Part 2: Binary Arithmetic, 2's Complement, Overflow & Bitwise Operations (8)

<span style="color: #1D4ED8;">**Q15. Calculate: $1010_2 - 10_2 = (?)_2$**</span> *[5. Senior Officer (IT)-22.05.2026]*
* A. $1110_2$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. $1000_2$**</span>
* C. $0110_2$
* D. $1010_2$

> **ব্যাখ্যা:** ডেসিমেলে রূপান্তর করে যাচাই করলে: $(1010)_2 = 10$ এবং $(10)_2 = 2$। তাহলে $10 - 2 = 8 = \mathbf{1000_2}$।

---

<span style="color: #1D4ED8;">**Q16. Among the following which is not a divisor of $(10010110111101000000)_2$?**</span> *[18. ADS - Sonali Bank - 2020 & 22. AE(IT) - 2020]*
* A. $(2)_{10}$
* B. $(64)_{10}$
* C. $(128)_{10}$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. $(256)_{10}$**</span>

> **ব্যাখ্যা:** **শর্টকাট নিয়ম:** কোনো বাইনারি সংখ্যার শেষে যতগুলো **শূন্য (`0`)** থাকে, সংখ্যাটি ঠিক তত $2^k$ দিয়ে নিঃশেষে বিভাজ্য হয়। এখানে `10010110111101000000` (অথবা `...0000000`) সংখ্যাটির শেষে **৬টি (`000000`)** বা **৭টি (`0000000`)** শূন্য থাকলে $2^6 = 64$ বা $2^7 = 128$ দিয়ে ভাগ যায়, কিন্তু **৮টি শূন্য নেই** বলে $2^8 = \mathbf{256}$ দিয়ে বিভাজ্য নয়!

---

<span style="color: #1D4ED8;">**Q17. What is the decimal equivalent of the 8-bit two's complement number 11111101?**</span> *[1. Combined Bank (AP)-31.10.2026]*
* A. $-5$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. $-3$**</span>
* C. $3$
* D. $-2$

> **ব্যাখ্যা:** প্রথম বিট (MSB) `1` হওয়ায় এটি একটি **ঋণাত্মক (Negative)** সংখ্যা। মান বের করতে উল্টে (**1's Complement**) `+1` যোগ করি:  
> * `11111101` $\xrightarrow{\text{invert}}$ `00000010`  
> * `+ 1` = `00000011` ($= 3$) $\implies$ চিহ্ন ঋণাত্মক হওয়ায় মান = **$-3$**।

---

<span style="color: #1D4ED8;">**Q18. If a processor has 8-bit register, what is the value of $(11111111)_2$ represented in 2's complement form?**</span> *[13. Nuclear Power Plant (NPCBL) - 2022/2023]*
* A. $255$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. $-1$**</span>
* C. $256$
* D. $0$

> **ব্যাখ্যা:** 2's Complement পদ্ধতিতে সব বিট `1` (`11111111`) মানে সবসময় **$-1$** (কারণ উল্টালে `00000000`, তার সাথে `+1` করলে `00000001` = $1$, আর MSB `1` থাকায় $-1$)। **নোট:** Unsigned হলে মান হতো `255`।

---

<span style="color: #1D4ED8;">**Q19. What is the 2's complement of $(65)_{16}$ number?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 10011011**</span>
* B. 10011010
* C. 00011011
* D. 10011100

> **ব্যাখ্যা:** **Step 1:** $(65)_{16}$ কে 8-bit বাইনারিতে লিখি: `6` = `0110`, `5` = `0101` $\implies$ `01100101`।  
> **Step 2:** ডান থেকে প্রথম `1` পর্যন্ত রেখে বাকি সব বিট উল্টে দিই (2's Complement শর্টকাট):  
> `0110010` (`1`) $\implies$ `1001101` + `1` = **`10011011`**।

---

<span style="color: #1D4ED8;">**Q20. For two 8-bit signed integers A and B in 2's complement format, which of the following will cause an overflow when A and B are added?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. `0111 1111` and `1111 1110`
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. `0111 1111` and `0111 1110`**</span>
* C. `1000 0000` and `0111 0000`
* D. `1111 1111` and `1111 1111`

> **ব্যাখ্যা:** 8-bit Signed সংখ্যার রেঞ্জ হলো **$-128$ থেকে $+127$**। **নিয়ম:** দুটি **একই চিহ্নের** সংখ্যা যোগ করলে যদি ফলাফল রেঞ্জের বাইরে চলে যায় (যেমন দুই পজিটিভ যোগ করে নেগেটিভ হয়ে যাওয়া), তখন **Overflow** হয়।  
> * **অপশন B:** `+127` (`0111 1111`) + `+126` (`0111 1110`) = `+253`, যা `+127`-এর চেয়ে বড় বলে নিশ্চিত Overflow ঘটবে!
> **অন্যান্য অপশনের কাজ :**
> * **অপশন A ও C:** একটি পজিটিভ ও একটি নেগেটিভ সংখ্যা যোগ করলে কখনোই Overflow হয় না।
> * **অপশন D:** `(-1) + (-1) = -2`, যা রেঞ্জের ভেতরেই আছে।

---

<span style="color: #1D4ED8;">**Q21. When the hexadecimal value ABCD in a 32-bit register is logically shifted right by two bits, which of the following is the resulting value in hexadecimal?**</span> *[9. Senior Officer IT - Octber’2025]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 2AF3**</span>
* B. 6AF3
* C. AF34
* D. EAF3

> **ব্যাখ্যা:** Logical Right Shift by 2 bits মানে বাম দিকে দুটি `0` ঢুকবে এবং ডানের ২টি বিট বাদ যাবে (অর্থাৎ সংখ্যাটি $4$ দিয়ে ভাগ হবে)।  
> * `ABCD` (Binary): `1010 1011 1100 1101`  
> * ডানে ২ বিট সরিয়ে: `0010 1010 1111 0011` $\implies$ `2` `A` `F` `3` = **`2AF3`**।

---

<span style="color: #1D4ED8;">**Q22. For an 8-bit binary integer, which operation extracts the most significant 4 bits while making the others zero?**</span> *[9. Senior Officer IT - Octber’2025]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Bitwise AND with 11110000**</span>
* B. Bitwise NAND with 11110000
* C. Bitwise OR with 00001111
* D. Bitwise XOR with 00001111

> **ব্যাখ্যা:** নির্দিষ্ট বিট বের করতে (Masking) **Bitwise AND (`&`)** ব্যবহার হয়—যে বিট রাখতে চাই সেখানে `1`, আর যে বিট শূন্য করতে চাই সেখানে `0` বসানো হয়। **উদাহরণ:** `1011 0110 & 1111 0000 = 1011 0000` (বামের ৪ বিট অক্ষত, ডানের ৪ বিট শূন্য)।
> **অন্যান্য অপশনের কাজ :**
> * **OR with `00001111`:** ডানের ৪ বিটকে জোর করে `1` বানিয়ে দেবে।
> * **XOR with `00001111`:** ডানের ৪ বিটকে উল্টে (Toggle) দেবে।

---

## Part 3: Logic Gates, Universal Gates & Boolean Algebra (10)

<span style="color: #1D4ED8;">**Q23. What is a "Logic Gate" that outputs 1 only if the inputs are different (e.g., 1 and 0)? / ___ gate is known as "Anticoincidence".**</span> *[8. Officer IT-2026 & 7. 49th Special BCS-2025 (ICT)]*
* A. AND
* B. OR
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. XOR**</span>
* D. NAND

> **ব্যাখ্যা:** **XOR (Exclusive-OR)** গেটের দুটি ইনপুট **ভিন্ন** (`0,1` বা `1,0`) হলে আউটপুট `1` হয় এবং একই (`0,0` বা `1,1`) হলে `0` হয়। তাই একে **Anticoincidence Gate** বলে। **উদাহরণ:** সিঁড়ির নিচে ও ওপরে থাকা ২টি সুইচের মতো—দুটো ভিন্ন অবস্থায় থাকলে লাইট জ্বলবে।
> **অন্যান্য অপশনের কাজ :**
> * **AND:** সব ইনপুট `1` হলে তবেই আউটপুট `1` হয়।
> * **OR:** যেকোনো একটি ইনপুট `1` হলেই আউটপুট `1` হয়।
> * **NAND:** AND-এর বিপরীত (সব ইনপুট `1` হলে `0`, বাকি ক্ষেত্রে `1`)।

---

<span style="color: #1D4ED8;">**Q24. When two variables are logically compared, the logic gate that tests the equivalence is:**</span> *[20. AP- September’2020]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. XNOR**</span>
* B. XOR
* C. AND
* D. NOR

> **ব্যাখ্যা:** **XNOR (Exclusive-NOR)** গেটের দুটি ইনপুট **সমান** (`0,0` বা `1,1`) হলে আউটপুট `1` হয়। তাই দুটি বিট সমান কি না যাচাই করতে (**Equivalence / Coincidence Detector**) XNOR ব্যবহৃত হয়।
> **অন্যান্য অপশনের কাজ :**
> * **XOR:** ইনপুট **অসমান** (Inequality) হলে `1` দেয়।
> * **NOR:** OR-এর বিপরীত (সব ইনপুট `0` হলেই কেবল `1` দেয়)।

---

<span style="color: #1D4ED8;">**Q25. Which of the following pairs of logic gates are widely classified as "Universal Gates" because they can replace any other logic gate?**</span> *[3. Officer (IT)-27.07.2026 & 10. BB AD (ICT)-2025 & 30. ICB-2017 & 31. BREB]*
* A. AND and OR
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. NAND and NOR**</span>
* C. XOR and XNOR
* D. NOT and NAND

> **ব্যাখ্যা:** **NAND** এবং **NOR**-কে **Universal Gates (সার্বজনীন গেট)** বলা হয়, কারণ কেবল NAND অথবা কেবল NOR গেট ব্যবহার করেই অন্য যেকোনো মৌলিক গেট (AND, OR, NOT) এবং যেকোনো ডিজিটাল সার্কিট তৈরি করা যায়।
> **অন্যান্য অপশনের কাজ :**
> * **AND, OR, NOT:** এগুলো **Basic Gates**—কেবল AND দিয়ে NOT বানানো যায় না।
> * **XOR, XNOR:** এগুলো বিশেষ বা **Derived Gates**।

---

<span style="color: #1D4ED8;">**Q26. What is the lowest number of NAND gates required to make an inverter (NOT gate)?**</span> *[11. Officer IT - OCT’2024]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 1**</span>
* B. 2
* C. 3
* D. 4

> **ব্যাখ্যা:** একটি ২-ইনপুট **NAND** গেটের দুটি ইনপুট একসাথে যুক্ত করে দিলে ($(A \cdot A)' = A'$), মাত্র **১টি NAND গেট** দিয়েই **NOT (Inverter)** গেট তৈরি হয়ে যায়।

---

<span style="color: #1D4ED8;">**Q27. The minimum number of NAND gates required to implement an OR gate is:**</span> *[6. 49th Special BCS-2025 (CS)]*
* A. 1
* B. 2
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 3**</span>
* D. 4

> **ব্যাখ্যা:** De Morgan-এর সূত্র: $A + B = (A' \cdot B')'$। এর জন্য $A'$ বানাতে **১টি**, $B'$ বানাতে **১টি** এবং তাদের NAND করতে **১টি**—মোট **৩টি NAND গেট** লাগে। (নোট: NAND দিয়ে **AND** বানাতে **২টি** ও **XOR** বানাতে **৪টি** NAND গেট লাগে)।

---

<span style="color: #1D4ED8;">**Q28. The expression $A + A'B$ simplifies to:**</span> *[1. Combined Bank (AP)-31.10.2026]*
* A. $A$
* B. $A'B$
* C. $AB$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. $A + B$**</span>

> **ব্যাখ্যা:** বণ্টন সূত্র (Distributive Law) ব্যবহার করে:  
> $A + A'B = (A + A')(A + B) = 1 \cdot (A + B) = \mathbf{A + B}$। *(এটি বুলিয়ান অ্যালজেব্রার অন্যতম জনপ্রিয় Absorption/Redundancy সূত্র)*।

---

<span style="color: #1D4ED8;">**Q29. In digital logic, what is the simplified output expression $Y$ for a circuit defined by $Y = AB + AB' + A'B$?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. $A + B$**</span>
* B. $AB$
* C. $A' + B$
* D. $A \oplus B$

> **ব্যাখ্যা:** $Y = AB + AB' + A'B = A(B + B') + A'B = A(1) + A'B = A + A'B = \mathbf{A + B}$।

---

<span style="color: #1D4ED8;">**Q30. Which of the following is the simplified version of boolean function $F = Y(X + XY)$?**</span> *[6. 49th Special BCS-2025 (CS)]*
* A. $X$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. $YX$**</span>
* C. $X \cdot Y$ *(printed key b)*
* D. $\bar{X} \cdot Y$

> **ব্যাখ্যা:** $F = Y(X + XY) = Y \cdot X(1 + Y) = Y \cdot X(1) = \mathbf{YX}$ (বা $XY$)।

---

<span style="color: #1D4ED8;">**Q31. According to Boolean algebra the value of $(A+AB)\cdot(B+AB)$ is:**</span> *[28. Combined Bank — AME - 2018]*
* A. $A$
* B. $B$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. $AB$**</span>
* D. $1$

> **ব্যাখ্যা:** Absorption সূত্র ($A + AB = A$) অনুযায়ী:  
> $(A + AB) \cdot (B + AB) = A \cdot B = \mathbf{AB}$।

---

<span style="color: #1D4ED8;">**Q32. What is the output $((A'+C)\cdot (B+D'))'$?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*
<span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**Answer: $AC' + B'D$**</span>

> **ব্যাখ্যা:** De Morgan-এর সূত্র $(X \cdot Y)' = X' + Y'$ এবং $(X + Y)' = X' \cdot Y'$ প্রয়োগ করে:  
> $((A'+C)\cdot(B+D'))' = (A'+C)' + (B+D')' = (A \cdot C') + (B' \cdot D) = \mathbf{AC' + B'D}$।

---

## Part 4: Combinational Logic Circuits (Adders, MUX, Decoder, Encoder, PLA) (8)

<span style="color: #1D4ED8;">**Q33. Basic difference between combinational and sequential circuits lies in:**</span> *[7. 49th Special BCS-2025 (ICT)]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Feedback used**</span>
* B. Logic gates used
* C. Inputs
* D. None of the above

> **ব্যাখ্যা:** **Combinational Circuit**-এর আউটপুট কেবল বর্তমান ইনপুটের ওপর নির্ভর করে (কোনো মেমোরি বা ফিডব্যাক নেই); কিন্তু **Sequential Circuit**-এ আউটপুট থেকে ইনপুটে **Feedback (Memory/Flip-Flop)** থাকে, ফলে আউটপুট বর্তমান ইনপুট ও আগের অবস্থা—দুটোর ওপরই নির্ভর করে। **উদাহরণ:** ক্যালকুলেটরের যোগ (Adder) = Combinational; ডিজিটাল ঘড়ি বা কাউন্টার = Sequential।

---

<span style="color: #1D4ED8;">**Q34. Which of the following is a combinational circuit?**</span> *[6. 49th Special BCS-2025 (CS)]*
* A. Counter
* B. Flip flop
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Multiplexer**</span>
* D. Register

> **ব্যাখ্যা:** **Multiplexer (MUX)** একটি **Combinational Circuit** (কোনো মেমোরি বা ক্লক ছাড়াই ইনপুট সিলেক্ট করে আউটপুটে পাঠায়)।
> **অন্যান্য অপশনের কাজ :**
> * **Counter, Flip-flop & Register:** এগুলো সবই **Sequential Circuit** (ক্লক ও মেমোরি ব্যবহার করে ডেটা ধরে রাখে)।

---

<span style="color: #1D4ED8;">**Q35. A Full Adder has:**</span> *[3. Officer (IT)-27.07.2026]*
* A. One input and one output
* B. Two inputs only
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Three inputs and two outputs**</span>
* D. Four inputs

> **ব্যাখ্যা:** **Full Adder** তিনটি ১-বিট ইনপুট ($A, B, C_{in}$) যোগ করে **দুটি আউটপুট** দেয়: **Sum ($S$)** এবং **Carry Out ($C_{out}$)**। *(নোট: Half Adder-এ **২টি ইনপুট** ও ২টি আউটপুট থাকে)*।

---

<span style="color: #1D4ED8;">**Q36. If $x, y, z$ are inputs to a Full Adder, the logic expression of carry out is:**</span> *[7. 49th Special BCS-2025 (ICT)]*
* A. $x'y + x'z + yz$
* B. $x + y + z$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. $xy + xz + yz$**</span>
* D. $xy' + xz' + yz$

> **ব্যাখ্যা:** Full Adder-এ ৩টি বিট ($x, y, z$) যোগ করলে অন্তত ২টি বিট `1` হলেই **Carry Out ($C_{out}$)** = `1` হয়। তাই $C_{out} = \mathbf{xy + xz + yz}$ (আর $\text{Sum} = x \oplus y \oplus z$)।

---

<span style="color: #1D4ED8;">**Q37. A device that allows one of several analog or digital input signals to be selected and transmits it into a single medium is called:**</span> *[25. AP- Probashi Kallyan Bank-September'2019]*
* A. signal changer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. multiplexer**</span>
* C. demultiplexer
* D. digital transmitter

> **ব্যাখ্যা:** **Multiplexer (MUX)** হলো **Many-to-One** সার্কিট—এটি অনেকগুলো ইনপুট লাইন থেকে সিলেক্ট লাইনের সাহায্যে যেকোনো **১টি** ইনপুট বেছে নিয়ে একটি মাত্র আউটপুট লাইনে পাঠায় (Data Selector)।
> **অন্যান্য অপশনের কাজ :**
> * **Demultiplexer (DEMUX):** এর ঠিক উল্টো—**1-to-Many** (১টি ইনপুটকে অনেকগুলো আউটপুটের একটিতে পাঠায়)।

---

<span style="color: #1D4ED8;">**Q38. How many select lines would be there if the inputs of a MUX are 8?**</span> *[11. Officer IT - OCT’2024]*
* A. 2
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 3**</span>
* C. 4
* D. 5

> **ব্যাখ্যা:** $2^n \times 1$ Multiplexer-এ $2^n$ টি ইনপুটের জন্য **$n$ টি Select Line** লাগে। এখানে ইনপুট $= 8 = 2^3$, তাই Select Line লাগবে **৩টি**।

---

<span style="color: #1D4ED8;">**Q39. A decoder has four input lines. How many output lines will be there? / An Encoder converts:**</span> *[11. Officer IT - OCT’2024 & 3. Officer (IT)-27.07.2026]*
* A. 4 outputs (Encoder: Binary to Decimal)
* B. 8 outputs (Encoder: Analog to Digital)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 16 outputs (Encoder: Multiple input lines into a coded output)**</span>
* D. 32 outputs (Encoder: Serial to Parallel)

> **ব্যাখ্যা:** একটি **$n$-to-$2^n$ Decoder**-এ $n$ টি ইনপুট দিলে সর্বোচ্চ **$2^n$ টি আউটপুট** পাওয়া যায়। এখানে $n = 4 \implies 2^4 = \mathbf{16}$ টি আউটপুট। আর **Encoder** ঠিক তার উল্টো কাজ করে—$2^n$ টি ইনপুট লাইন থেকে **$n$-bit coded (Binary)** আউটপুট দেয় (যেমন কিবোর্ডের বাটন চাপলে ASCII কোড তৈরি)।

---

<span style="color: #1D4ED8;">**Q40. A programmable logic array (PLA) is mainly used for:**</span> *[7. 49th Special BCS-2025 (ICT)]*
* A. Custom sequential circuits
* B. Memory
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Custom combinational circuits**</span>
* D. Fixed logic

> **ব্যাখ্যা:** **PLA (Programmable Logic Array)**-তে Programmable **AND array** এবং Programmable **OR array** থাকে, যা দিয়ে কাস্টম **Combinational Logic Circuits** (SOP ফাংশন) তৈরি করা হয়।

---

## Part 5: Sequential Logic Circuits (Latches, Flip-Flops & Counters) (7)

<span style="color: #1D4ED8;">**Q41. The main difference between a latch (L) and a flip-flop (FF) is:**</span> *[6. 49th Special BCS-2025 (CS)]*
* A. FF is level-triggered, L is edge-triggered
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. FF is edge-triggered, L is level-triggered**</span>
* C. FF cannot store data but L can
* D. L can store more data than a FF

> **ব্যাখ্যা:** **Latch** হলো **Level-triggered** (ক্লক সিগন্যাল পুরো সময় HIGH থাকলেই ইনপুট অনুযায়ী আউটপুট বদলায়); আর **Flip-Flop** হলো **Edge-triggered** (কেবল ক্লক পালসের Rising বা Falling প্রান্তে আউটপুট আপডেট হয়), যা একে সিনক্রোনাস সার্কিটের জন্য অনেক স্থিতিশীল করে।

---

<span style="color: #1D4ED8;">**Q42. Which sequential circuit stores one bit of information? / How much data can a flip-flop store?**</span> *[3. Officer (IT)-27.07.2026 & 21. AE(IT)-2020 & 24. Officer(IT)-2020]*
* A. 4-bit data (Encoder)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 1-bit data (Flip-Flop)**</span>
* C. 3-bit data (Multiplexer)
* D. 8-bit data (Decoder)

> **ব্যাখ্যা:** একটি **Flip-Flop** হলো মেমোরির সবচেয়ে ক্ষুদ্র একক (Sequential Circuit), যা একবারে **১-বিট (`0` বা `1`)** তথ্য সংরক্ষণ করতে পারে। (৮টি Flip-Flop মিলে ১টি ৮-বিট Register তৈরি করে)।

---

<span style="color: #1D4ED8;">**Q43. In which flip-flop will the present input be the next output?**</span> *[11. Officer IT - OCT’2024]*
* A. S-R
* B. J-K
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. D**</span>
* D. T

> **ব্যাখ্যা:** **D (Data / Delay) Flip-Flop**-এর বৈশিষ্ট্য সমীকরণ হলো $Q_{next} = D$—অর্থাৎ ক্লক পালস এলে ইনপুট $D$-তে যা দেওয়া হবে (`0` বা `1`), ঠিক সেটাই পরবর্তী আউটপুটে পাওয়া যাবে। এজন্য এটি Register ও RAM সেলে ডেটা ধরে রাখতে ব্যবহৃত হয়।
> **অন্যান্য অপশনের কাজ :**
> * **S-R:** Set (`1`) ও Reset (`0`) করে; `S=1, R=1` অবস্থা Invalid।
> * **J-K:** S-R-এর উন্নত রূপ; `J=1, K=1` দিলে Toggle হয়।
> * **T (Toggle):** `T=1` হলে প্রতিটি ক্লকে আউটপুট উল্টে যায় (Counter-এ ব্যবহৃত হয়)।

---

<span style="color: #1D4ED8;">**Q44. In a J-K Flip-Flop, when $J = 1, K = 1$, which mode is used?**</span> *[4. Senior Officer (IT)-25.07.2026]*
* A. Set Mode
* B. Reset Mode
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Toggle Mode**</span>
* D. No Change Mode

> **ব্যাখ্যা:** **J-K Flip-Flop Truth Table:**  
> * $J=0, K=0 \implies$ **No Change** (আগের মান থাকবে)  
> * $J=0, K=1 \implies$ **Reset** ($Q = 0$)  
> * $J=1, K=0 \implies$ **Set** ($Q = 1$)  
> * $J=1, K=1 \implies$ **Toggle** ($Q_{next} = Q'$, অর্থাৎ `0` থাকলে `1`, আর `1` থাকলে `0` হবে)।

---

<span style="color: #1D4ED8;">**Q45. In a JK flip-flop, if $J = 0, K = 1$ and the current state is $Q = 1$, what will be the next output after one clock pulse?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*
* A. $Q$ will remain 1; $Q'$ will remain 0
* B. $Q$ will toggle to 0; $Q'$ will toggle to 1
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. $Q$ will be reset to 0; $Q'$ will be set to 1**</span>
* D. The output will be undefined

> **ব্যাখ্যা:** $J = 0, K = 1$ মানে **Reset Mode**—আগের অবস্থা যা-ই থাকুক না কেন, ক্লক পালসের পর $Q$ রিসেট হয়ে `0` হবে এবং এর কমপ্লিমেন্ট $Q'$ হবে `1`।

---

<span style="color: #1D4ED8;">**Q46. The number of states in a 4-bit BCD ripple counter is:**</span> *[7. 49th Special BCS-2025 (ICT)]*
* A. 4
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 10**</span>
* C. 16
* D. 5

> **ব্যাখ্যা:** সাধারণ 4-bit বাইনারি কাউন্টার $0$ থেকে $15$ পর্যন্ত **16টি** স্টেট গোনে; কিন্তু **BCD (Decade) Ripple Counter** কেবল `0–9` (`0000` থেকে `1001`) পর্যন্ত গোনে এবং `1010` হলেই রিসেট হয়—তাই এর মোট স্টেট **10টি**।

---

<span style="color: #1D4ED8;">**Q47. A binary counter is being pulsed by a 256 kHz clock signal. The output frequency from the last flip-flop is 2 kHz. What is the counting range?**</span> *[23. AME(IT)- Sonali, Janata & RAKUB- 2020]*
* A. 0 to 255
* B. 0 to 128
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 0 to 127**</span>
* D. None of the above

> **ব্যাখ্যা:** $n$-bit কাউন্টার ইনপুট ক্লক ফ্রিকোয়েন্সিকে $2^n$ দিয়ে ভাগ করে (**MOD-$2^n$**)।  
> **হিসাব:** $\text{MOD} = \frac{256\text{ kHz}}{2\text{ kHz}} = 128 = 2^7$ (অর্থাৎ ৭-বিট কাউন্টার)।  
> $128$টি স্টেট গণনা শুরু হয় $0$ থেকে, তাই রেঞ্জ = **$0$ to $(128 - 1)$ = `0 to 127`**।

---

## Quick Exam Revision Summary (একনজরে সব Digital Logic Circuits Concept)

---

### 1. Number Systems, Conversions & 2's Complement
| Topic | Key Formula / Rule | Quick Exam Example |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**Binary / Octal / Hex**</span> | **Hex $\leftrightarrow$ 4-bit Binary**; **Octal $\leftrightarrow$ 3-bit Binary**; Binary শেষে $k$ টি `0` থাকলে $2^k$ দিয়ে বিভাজ্য। | $(7B5)_{16} = 0111\,1011\,0101_2 = \mathbf{(3665)_8}$। |
| <span style="color: #1D4ED8;">**2's Complement**</span> | ডান থেকে প্রথম `1` পর্যন্ত রেখে বাকি বিট উল্টে দিন; MSB `1` = ঋণাত্মক; `11111111` (8-bit) = **$-1$**। | $(11111101)_2 \to \mathbf{-3}$; $(65)_{16} = 01100101 \to \mathbf{10011011}$। |
| <span style="color: #1D4ED8;">**Signed Overflow**</span> | 8-bit রেঞ্জ: **$-128$ to $+127$**; একই চিহ্নের ২টি সংখ্যা যোগ করে বিপরীত চিহ্ন পেলে **Overflow**। | `+127 + 126 = +253` (Overflow ঘটে)। |

---

### 2. Logic Gates & Boolean Algebra Laws
| Gate / Law | Key Property / Formula | Quick Exam Example |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**XOR vs XNOR**</span> | **XOR** = Anticoincidence (ভিন্ন ইনপুটে `1`); **XNOR** = Equivalence (সমান ইনপুটে `1`)। | `1 XOR 0 = 1`, `1 XNOR 1 = 1`। |
| <span style="color: #1D4ED8;">**Universal Gates**</span> | **NAND** ও **NOR**; NAND দিয়ে **NOT = 1**, **AND = 2**, **OR = 3**, **XOR = 4**টি গেট লাগে। | $(A \cdot A)' = A'$ (১টি NAND দিয়ে Inverter)। |
| <span style="color: #1D4ED8;">**Must-Know Laws**</span> | $A + A'B = A + B$; $A + AB = A$ (Absorption); $(X \cdot Y)' = X' + Y'$ (De Morgan)। | $((A'+C)(B+D'))' = \mathbf{AC' + B'D}$। |

---

### 3. Combinational & Sequential Circuits
| Circuit | Inputs / Outputs / Trigger | Key Exam Fact |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**Combinational vs Sequential**</span> | **Combinational** = নো ফিডব্যাক/মেমোরি (Adder, MUX, Decoder, Encoder, PLA); **Sequential** = ফিডব্যাক/মেমোরি (Latch, FF, Register, Counter)। | Full Adder: **3 inputs, 2 outputs** ($C_{out} = xy+xz+yz$)। |
| <span style="color: #1D4ED8;">**MUX & Decoder**</span> | **$2^n \times 1$ MUX** = $n$ select lines; **$n$-to-$2^n$ Decoder** = $2^n$ outputs; **Encoder** = Coded binary output। | **8-input MUX** $\implies \mathbf{3}$ select lines; **4-input Decoder** $\implies \mathbf{16}$ outputs। |
| <span style="color: #1D4ED8;">**Latch & Flip-Flop**</span> | **Latch** = Level-triggered; **Flip-Flop** = Edge-triggered (**1-bit storage**); **D-FF** ($Q_{next}=D$); **JK-FF** (`1,1` = Toggle, `0,1` = Reset)। | **4-bit BCD Counter** = **10 states** (`0–9`); $256\text{ kHz} \to 2\text{ kHz} \implies \text{MOD-}128$ (**`0–127`**)। |
