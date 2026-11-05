
# 📘 3. Shortest Remaining Time First (SRTF)

### ১. SRTF কী?

**Shortest Remaining Time First (SRTF)** হলো Preemptive CPU Scheduling Algorithm, যেখানে যে Process-এর **Remaining Burst Time সবচেয়ে কম, CPU তাকে দেওয়া হয়।**

সহজভাবে: কোনো Process CPU-তে কাজ করার সময় নতুন কোনো Process এলে, নতুন Process-এর Burst Time যদি চলমান Process-এর অবশিষ্ট সময়ের চেয়ে কম হয়, তাহলে CPU নতুন Process-কে দেওয়া হবে।

**মনে রাখবে:** SRTF হলো SJF-এর Preemptive Version।

### ২. উদাহরণ দিয়ে বুঝি

ধরি, আমাদের ৩টি Process আছে:

| Process | Arrival Time (AT) | Burst Time (BT) |
|---|---:|---:|
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 2 |

**ধাপ ১: CPU Scheduling**

- **সময় 0:** শুধু P1 এসেছে। তাই P1 কাজ শুরু করবে।
- **সময় 1:** P2 এসেছে। P1-এর Remaining Time = 7, আর P2-এর BT = 4। তাই P1 থামিয়ে P2 চলবে।
- **সময় 2:** P3 এসেছে। P2-এর Remaining Time = 3, আর P3-এর BT = 2। তাই P2 থামিয়ে P3 চলবে।
- **সময় 2–4:** P3-এর কাজ শেষ হবে।
- **সময় 4:** P2-এর Remaining Time = 3, P1-এর Remaining Time = 7। তাই P2 চলবে।
- **সময় 4–7:** P2-এর কাজ শেষ হবে।
- **সময় 7–14:** অবশিষ্ট P1-এর কাজ শেষ হবে।

### ৩. Gantt Chart

```text
0     1     2       4           7                   14
| P1  | P2  |   P3   |    P2     |        P1         |
```

Execution Order:

`P1 → P2 → P3 → P2 → P1`

**খেয়াল করো:** P1 এবং P2-এর কাজ মাঝখানে থেমেছে, কারণ আরও কম Remaining Time-এর Process এসেছে।

### ৪. Time হিসাব করি

| Process | AT | BT | CT | TAT = CT − AT | WT = TAT − BT | RT |
|---|---:|---:|---:|---:|---:|---:|
| P1 | 0 | 8 | 14 | 14 | 6 | 0 |
| P2 | 1 | 4 | 7 | 6 | 2 | 0 |
| P3 | 2 | 2 | 4 | 2 | 0 | 0 |

**গুরুত্বপূর্ণ Formula:**

- **Turnaround Time:** `TAT = CT − AT`
- **Waiting Time:** `WT = TAT − BT`
- **Response Time:** `RT = First CPU Start Time − AT`

### ৫. Average Waiting Time

\[
AWT = \frac{\sum WT}{n}
\]

\[
= \frac{6+2+0}{3}
= \boxed{2.67}
\]

অর্থাৎ, Average Waiting Time = **2.67 time units**।

### 🎯 পরীক্ষার জন্য গুরুত্বপূর্ণ

| বিষয় | SRTF |
|---|---|
| পূর্ণরূপ | Shortest Remaining Time First |
| Scheduling Type | Preemptive |
| Selection Criteria | সর্বনিম্ন Remaining Time |
| Main Advantage | Average Waiting Time কমাতে কার্যকর |
| Main Disadvantage | Starvation হতে পারে |
| SJF-এর সঙ্গে সম্পর্ক | SJF-এর Preemptive Version |

**সহজে মনে রাখার কৌশল:**

- **FCFS:** আগে আসলে আগে CPU।
- **SJF:** সবচেয়ে কম Burst Time হলে আগে CPU।
- **SRTF:** সবচেয়ে কম Remaining Time হলে CPU।

**পরীক্ষার টিপস:** SRTF-এর অঙ্ক করার সময় প্রতিটি নতুন Arrival Time-এ Remaining Time পুনরায় তুলনা করবে। যে Process-এর Remaining Time সবচেয়ে কম, সেটিই CPU পাবে।


### YouTube: 
[Part-2.9 | Shortest Remaining Time First](https://www.youtube.com/watch?v=bGrS-klNQ24) <br> 
[Part-2.10 | Shortest Remaining Time First](https://www.youtube.com/watch?v=HGOcv0ecQ7Q) 

<h2 align="center">─────── ✧ End ✧ ───────</h2> <br>


# 📘 4. Round Robin (RR) Scheduling Algorithm

### ১. Round Robin কী?

**Round Robin (RR)** হলো একটি **Preemptive CPU Scheduling Algorithm**, যেখানে প্রতিটি Process-কে নির্দিষ্ট পরিমাণ CPU time দেওয়া হয়। এই নির্দিষ্ট সময়কে **Time Quantum (TQ)** বা **Time Slice** বলে।

সহজভাবে: সবাই পালাক্রমে CPU ব্যবহার করবে। নির্দিষ্ট সময়ের মধ্যে কাজ শেষ না হলে Process-টিকে Ready Queue-এর শেষে পাঠানো হবে।

**উদাহরণ:** তিনজন শিক্ষার্থী কম্পিউটার ব্যবহার করবে। প্রত্যেকে ২ মিনিট করে সুযোগ পাবে। কারও কাজ শেষ না হলে সে আবার লাইনের শেষে যাবে।

## উদাহরণ 1

ধরি, তিনটি Process আছে এবং Time Quantum = 2।

| Process | Arrival Time (AT) | Burst Time (BT) |
|---|---:|---:|
| P1 | 0 | 5 |
| P2 | 0 | 3 |
| P3 | 0 | 1 |

এখানে **Time Quantum (TQ) = 2 time units**।

#### ধাপ ১: CPU Execution

- **P1:** ২ ইউনিট কাজ করবে। Remaining Time = ৩।
- **P2:** ২ ইউনিট কাজ করবে। Remaining Time = ১।
- **P3:** ১ ইউনিট কাজ করে শেষ হবে।
- **P1:** আবার CPU পাবে। ২ ইউনিট কাজ করবে। Remaining Time = ১।
- **P2:** বাকি ১ ইউনিট কাজ করে শেষ হবে।
- **P1:** বাকি ১ ইউনিট কাজ করে শেষ হবে।

#### ধাপ ২: Gantt Chart

```text
0       2       4   5       7   8   9
|  P1   |  P2   | P3 |  P1   | P2 | P1 |
```

Execution Order:

`P1 → P2 → P3 → P1 → P2 → P1`

### ৩. CT, TAT, WT ও RT হিসাব

| Process | AT | BT | CT | TAT = CT − AT | WT = TAT − BT | RT |
|---|---:|---:|---:|---:|---:|---:|
| P1 | 0 | 5 | 9 | 9 | 4 | 0 |
| P2 | 0 | 3 | 8 | 8 | 5 | 2 |
| P3 | 0 | 1 | 5 | 5 | 4 | 4 |

**মনে রাখবে:**
- **CT:** কাজ শেষ হওয়ার সময়।
- **TAT:** `CT − AT`
- **WT:** `TAT − BT`
- **RT:** `First CPU Start Time − AT`

### ৪. Average Waiting Time (AWT)

Formula:

\[
AWT = \frac{\sum WT}{n}
\]

\[
= \frac{4+5+4}{3}
= \boxed{4.33}
\]

অর্থাৎ, Average Waiting Time = **4.33 time units**।

---

## উদাহরণ ২ (Arrival Time সহ, ধাপে ধাপে)

**TQ = 2**

| Process | AT | BT |
|---|---|---|
| P1 | 0 | 5 |
| P2 | 1 | 3 |
| P3 | 2 | 1 |
| P4 | 3 | 2 |

### ধাপ ১ (t = 0 → 2)
- Queue-তে শুধু **P1**। P1 CPU পেল, ২ মিনিট চলল, **বাকি = ৩**
- এই সময়ে **P2 (t=1)** ও **P3 (t=2)** এসে Queue-তে ঢুকল
- P1 লাইনের **শেষে** গেল (convention অনুযায়ী নতুনরা আগে)

```
CPU: P1 ──►      Queue: [P2, P3, P1(বাকি 3)]
```

### ধাপ ২ (t = 2 → 4)
- **P2** CPU পেল, ২ মিনিট চলল, **বাকি = ১**
- মাঝে **P4 (t=3)** এল
- **নতুন P4 আগে**, তারপর থামানো P2 লাইনে ঢুকল

```
CPU: P2 ──►      Queue: [P3, P1(3), P4, P2(1)]
```

### ধাপ ৩ (t = 4 → 5)
- **P3** CPU পেল। P3-র কাজ মাত্র ১, **TQ (২)-র চেয়ে ছোট**, তাই **১ মিনিটেই শেষ ✔**
- বাকি ১ মিনিট **নষ্ট হয় না**, সাথে সাথে পরের জন CPU পায়

```
CPU: P3 ──► শেষ ✔     Queue: [P1(3), P4, P2(1)]
```

### ধাপ ৪ (t = 5 → 7)
- **P1** ২ মিনিট চলল, **বাকি = ১** → লাইনের শেষে

```
CPU: P1 ──►      Queue: [P4, P2(1), P1(1)]
```

### ধাপ ৫ (t = 7 → 9)
- **P4**-র কাজ ২ = TQ। ঠিক ২ মিনিটে **শেষ ✔**

```
CPU: P4 ──► শেষ ✔     Queue: [P2(1), P1(1)]
```

### ধাপ ৬ (t = 9 → 10)
- **P2** বাকি ১ → ১ মিনিটে **শেষ ✔**

### ধাপ ৭ (t = 10 → 11)
- **P1** বাকি ১ → ১ মিনিটে **শেষ ✔**

### 📋 ট্র্যাকার (প্রতি ধাপ শেষে)

| ধাপ শেষে সময় | P1 বাকি | P2 বাকি | P3 বাকি | P4 বাকি | Queue |
|---|---|---|---|---|---|
| **2** | 3 | 3 | 1 | — (আসেনি) | [P2, P3, P1] |
| **4** | 3 | 1 | 1 | 2 | [P3, P1, P4, P2] |
| **5** | 3 | 1 | ✔ | 2 | [P1, P4, P2] |
| **7** | 1 | 1 | ✔ | 2 | [P4, P2, P1] |
| **9** | 1 | 1 | ✔ | ✔ | [P2, P1] |
| **10** | 1 | ✔ | ✔ | ✔ | [P1] |
| **11** | ✔ | ✔ | ✔ | ✔ | খালি |

### Gantt Chart
```
| P1 | P2 | P3 | P1 | P4 | P2 | P1 |
0    2    4    5    7    9    10   11
```

### ফলাফল

| P | AT | BT | CT | TAT = CT−AT | WT = TAT−BT | RT (প্রথম CPU − AT) |
|---|---|---|---|---|---|---|
| P1 | 0 | 5 | 11 | 11 | 6 | 0 |
| P2 | 1 | 3 | 10 | 9 | 6 | 2−1 = 1 |
| P3 | 2 | 1 | 5 | 3 | 2 | 4−2 = 2 |
| P4 | 3 | 2 | 9 | 6 | 4 | 7−3 = 4 |

**Average TAT = 29/4 = 7.25**, **Average WT = 18/4 = 4.5**, **Average RT = 7/4 = 1.75**

> **যাচাই:** শেষ CT = 11 = মোট BT (5+3+1+2) ✅



### ৫. Round Robin-এর গুরুত্বপূর্ণ বৈশিষ্ট্য

| বিষয় | বিবরণ |
|---|---|
| Scheduling Type | Preemptive |
| প্রধান ধারণা | Time Quantum |
| Queue | Circular/FIFO ভিত্তিক Ready Queue |
| সুবিধা | প্রতিটি Process নিয়মিত CPU পাওয়ার সুযোগ পায় |
| অসুবিধা | Context Switching বেশি হতে পারে |
| Time Quantum খুব বড় হলে | FCFS-এর মতো আচরণ করে |
| Time Quantum খুব ছোট হলে | Context Switching-এর overhead বাড়ে |


<h2 align="center">─────── ✧ End ✧ ───────</h2> <br>



# 📘 5. Priority Scheduling Algorithm (OS)

### ১. Priority Scheduling কী?

**Priority Scheduling** হলো একটি CPU Scheduling Algorithm, যেখানে প্রতিটি Process-এর Priority অনুযায়ী CPU বরাদ্দ করা হয়।

সহজভাবে: **যে Process-এর Priority বেশি, সে আগে CPU পাবে।**

> ⚠️ মনে রাখবে: সাধারণত Priority-এর সংখ্যা যত কম, Priority তত বেশি ধরা হয়। যেমন, Priority 1 হলো Priority 3-এর চেয়ে বেশি। তবে সিস্টেমভেদে নিয়ম আলাদা হতে পারে।

### ২. উদাহরণ দিয়ে বুঝি

ধরি, সব Process একই সময়ে এসেছে।

| Process | Arrival Time (AT) | Burst Time (BT) | Priority |
|---|---:|---:|---:|
| P1 | 0 | 4 | 3 |
| P2 | 0 | 3 | 1 |
| P3 | 0 | 2 | 2 |

এখানে **Priority 1 সর্বোচ্চ**।

**ধাপ ১: Execution Order**

Priority অনুযায়ী সাজালে:

`P2 → P3 → P1`

কারণ:
- P2-এর Priority = 1
- P3-এর Priority = 2
- P1-এর Priority = 3

### ৩. Gantt Chart

```text
0         3       5           9
|   P2    |  P3   |    P1     |
```

- P2: 0–3
- P3: 3–5
- P1: 5–9

এখানে Non-Preemptive Priority Scheduling ব্যবহার করা হয়েছে।

### ৪. Time হিসাব করি

| Process | AT | BT | Priority | CT | TAT = CT − AT | WT = TAT − BT |
|---|---:|---:|---:|---:|---:|---:|
| P1 | 0 | 4 | 3 | 9 | 9 | 5 |
| P2 | 0 | 3 | 1 | 3 | 3 | 0 |
| P3 | 0 | 2 | 2 | 5 | 5 | 3 |

**Average Waiting Time (AWT):**

\[
AWT = \frac{5+0+3}{3}
= \boxed{2.67}
\]

### ৫. Priority Scheduling-এর প্রকারভেদ

**১. Non-Preemptive Priority Scheduling**
- একবার CPU পেলে Process-এর কাজ শেষ না হওয়া পর্যন্ত CPU ছাড়ে না।
- নতুন উচ্চ-Priority Process এলেও চলমান Process থামানো হয় না।

**২. Preemptive Priority Scheduling**
- চলমান Process-এর চেয়ে বেশি Priority-সম্পন্ন Process এলে চলমান Process-কে থামিয়ে নতুন Process-কে CPU দেওয়া হয়।

### ৬. Starvation ও Aging

- **Starvation:** নিম্ন-Priority Process দীর্ঘ সময় CPU না-ও পেতে পারে, কারণ উচ্চ-Priority Process বারবার আসতে পারে।
- **Aging:** দীর্ঘ সময় অপেক্ষা করা Process-এর Priority ধীরে ধীরে বাড়িয়ে Starvation কমানোর পদ্ধতি।

### 🎯 পরীক্ষার জন্য মনে রাখবে

| বিষয় | উত্তর |
|---|---|
| Selection Criteria | Priority |
| Scheduling Type | Preemptive অথবা Non-Preemptive |
| প্রধান সমস্যা | Starvation |
| Starvation সমাধান | Aging |
| Priority 1 কি সর্বোচ্চ? | সাধারণত হ্যাঁ, যদি ছোট সংখ্যা উচ্চ Priority বোঝায় |

**সহজে মনে রাখার কৌশল:**

- **FCFS:** আগে এলে আগে CPU।
- **SJF:** সবচেয়ে কম Burst Time।
- **SRTF:** সবচেয়ে কম Remaining Time।
- **Round Robin:** নির্দিষ্ট Time Quantum অনুযায়ী পালাক্রমে CPU।
- **Priority Scheduling:** সবচেয়ে বেশি Priority-সম্পন্ন Process আগে CPU পায়।


<h2 align="center">─────── ✧ End ✧ ───────</h2> <br>


# 📘 Deadlock in Operating System (OS)

## ১. Deadlock কী?

**Deadlock হলো এমন একটি অবস্থা, যেখানে দুই বা ততোধিক Process একে অপরের দখলে থাকা Resource-এর জন্য অপেক্ষা করতে থাকে এবং কোনো Process-ই সামনে এগোতে পারে না।**

### সহজ উদাহরণ

ধরো, দুটি Process এবং দুটি Resource আছে।

- **P1**-এর কাছে Printer আছে, কিন্তু Scanner প্রয়োজন।
- **P2**-এর কাছে Scanner আছে, কিন্তু Printer প্রয়োজন।

এখন:
- P1 Scanner-এর জন্য অপেক্ষা করছে।
- P2 Printer-এর জন্য অপেক্ষা করছে।
- কেউ নিজের Resource ছাড়ছে না।

ফলে, দুজনই অনির্দিষ্টকাল অপেক্ষা করছে। এই অবস্থাই **Deadlock**।

## ২. Deadlock-এর চারটি Necessary Conditions

Deadlock ঘটার জন্য নিচের চারটি শর্ত একই সঙ্গে বিদ্যমান থাকতে হয়।

| Condition | অর্থ | সহজ উদাহরণ |
|---|---|---|
| 1. Mutual Exclusion | একটি Resource এক সময়ে একজনই ব্যবহার করতে পারে। | একটি Printer এক সময়ে একটি Process ব্যবহার করছে। |
| 2. Hold and Wait | একটি Resource ধরে রেখে অন্য Resource-এর জন্য অপেক্ষা করা। | P1 Printer ধরে Scanner-এর জন্য অপেক্ষা করছে। |
| 3. No Preemption | জোর করে কোনো Process-এর কাছ থেকে Resource কেড়ে নেওয়া যায় না। | P1-এর কাছ থেকে Printer কেড়ে নেওয়া হচ্ছে না। |
| 4. Circular Wait | Process-গুলো বৃত্তাকারভাবে একে অপরের Resource-এর জন্য অপেক্ষা করে। | P1 → P2 → P1 |

**মনে রাখার কৌশল:** `M H N C`

- **M** = Mutual Exclusion
- **H** = Hold and Wait
- **N** = No Preemption
- **C** = Circular Wait

পরীক্ষায় গুরুত্বপূর্ণ: চারটি শর্ত একসঙ্গে থাকলে Deadlock ঘটতে পারে। তবে শুধু শর্তগুলোর উপস্থিতি দেখেই প্রতিটি ক্ষেত্রে Deadlock ঘটেছে বলা যায় না।

---

## ৩. Deadlock-এর চারটি প্রধান সমাধান পদ্ধতি

### ১. Deadlock Prevention
চারটি Necessary Condition-এর অন্তত একটি ভেঙে দিয়ে Deadlock হওয়ার সুযোগ বন্ধ করা।

**উদাহরণ:** Process-কে নতুন Resource নেওয়ার আগে তার প্রয়োজনীয় সব Resource একসঙ্গে চাইতে বলা। এতে Hold and Wait প্রতিরোধ করা যায়।

### ২. Deadlock Avoidance
Resource বরাদ্দ করার আগে পরীক্ষা করা হয়, বরাদ্দের ফলে System নিরাপদ অবস্থায় (Safe State) থাকবে কি না।

**উদাহরণ:** Banker’s Algorithm।

### ৩. Deadlock Detection
Deadlock ঘটতে দেওয়া হয়, পরে System পরীক্ষা করে Deadlock শনাক্ত করে।

**উদাহরণ:** Wait-for Graph ব্যবহার করে নির্দিষ্ট পরিস্থিতিতে Deadlock শনাক্ত করা।

### ৪. Deadlock Recovery
Deadlock শনাক্ত হওয়ার পর তা দূর করার ব্যবস্থা নেওয়া।

যেমন:
- কোনো Process বন্ধ করে দেওয়া।
- Resource পুনরুদ্ধার করা।
- প্রয়োজন হলে Process-কে Rollback করা।

### ৪. Safe State বনাম Unsafe State

- **Safe State:** এমন একটি অবস্থা, যেখানে অন্তত একটি Safe Sequence পাওয়া যায় এবং সেই ক্রমে সব Process সম্পন্ন করা সম্ভব।
- **Unsafe State:** এমন একটি অবস্থা, যেখানে Safe Sequence নিশ্চিত করা যায় না। তবে Unsafe State মানেই Deadlock নয়।

---

## 🎯 পরীক্ষার জন্য গুরুত্বপূর্ণ প্রশ্ন

| প্রশ্ন | উত্তর |
|---|---|
| Deadlock-এর Necessary Conditions কয়টি? | ৪টি |
| Deadlock Avoidance Algorithm-এর উদাহরণ কী? | Banker’s Algorithm |
| Deadlock Prevention কীভাবে করা হয়? | চারটি শর্তের অন্তত একটি ভেঙে দিয়ে |
| Safe State কী? | যেখানে অন্তত একটি Safe Sequence রয়েছে |
| Unsafe State কি Deadlock? | না, তবে Deadlock ঘটতে পারে |
| Deadlock Recovery কী? | Deadlock দূর করার ব্যবস্থা |
| Circular Wait প্রতিরোধের একটি উপায় কী? | Resource-গুলোর জন্য নির্দিষ্ট ক্রম নির্ধারণ করা |

### এক লাইনে মনে রাখো

**Prevention** → Deadlock হতে বাধা দেয়।

**Avoidance** → Resource দেওয়ার আগে Safe State পরীক্ষা করে।

**Detection** → Deadlock হয়েছে কি না খুঁজে বের করে।

**Recovery** → Deadlock হওয়ার পর তা দূর করে।