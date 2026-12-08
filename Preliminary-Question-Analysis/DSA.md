# Data Structures & Algorithms (DSA) — Step-by-Step Study Guide & Previous Questions

> **শেখার ক্রম (Learning Path):** এই ফাইলটি **Zero-to-Hero** ধাপে সাজানো হয়েছে:  
> **Part 1 (Complexity, Searching & Hashing)** $\to$ **Part 2 (Linear DS: Array, Linked List, Stack, Queue & Polish Notation)** $\to$ **Part 3 (Trees, BST, AVL, Heap & Huffman)** $\to$ **Part 4 (Graphs, BFS/DFS, Dijkstra & Graph Theory)** $\to$ **Part 5 (Sorting & Algorithm Design Paradigms: DP, Greedy, D&C, Recursion)**।

---

## At-a-Glance Pre-Exam Revision Overview (পড়া + রিভিশন একসাথে)

| Topic | সহজ বাংলায় মূল ধারণা (Study + Exam Revision Guide for `Q1–Q114`) |
| :--- | :--- |
| **১. Complexity, Searching & Hashing** | • **কেন Time Complexity?** ইনপুট ($n$) বড় হলে অ্যালগরিদম কত দ্রুত চলে তা মাপার স্কেল: **$O(1) < O(\log n) < O(n) < O(n\log n) < O(n^2) < O(2^n)$**। (বামে সবচেয়ে দ্রুত, ডানে সবচেয়ে ধীর)।<br>• **Recurrence ট্রিক:** প্রতি ধাপে সমস্যা অর্ধেক করে পুরোটা প্রসেস করলে (Merge Sort) $T(n)=2T(n/2)+n \implies O(n\log n)$; শুধু অর্ধেক করে এক পাশ নিলে (Binary Search) $T(n)=T(n/2)+1 \implies O(\log n)$।<br>• **Linear vs Binary Search:** এলোমেলো (Unsorted) ডেটায় এক এক করে খুঁজতে হয় (**Linear Search**, $O(n)$)। কিন্তু ডেটা **Sorted** থাকলে প্রতিবার মাঝখান থেকে অর্ধেক বাদ দিয়ে **Binary Search** ($O(\log_2 n)$) করা যায়—যেমন $1024 = 2^{10}$টি নামের লিস্টে সর্বোচ্চ **$\approx 10$টি** তুলনাতেই নাম পাওয়া যায়!<br>• **Hashing & Collision:** ডেটা সরাসরি ঠিকানায় রেখে $O(1)$-এ খুঁজে পেতে **Hash Table** ব্যবহৃত হয়। **Load Factor $\alpha = \frac{n}{m}$** (মোট আইটেম $\div$ মোট স্লট)। দুটি ডেটা একই স্লটে পড়লে (**Collision**) তা সমাধানের ২টি উপায়: **Separate Chaining** (একই স্লটে Linked List ঝুলিয়ে রাখা, গড় সার্চ $O(1+\alpha)$) এবং **Open Addressing** (খালি স্লট খোঁজা—Linear Probing, Quadratic Probing, Double Hashing)। |
| **২. Array, Stack, Queue & Linked List** | • **Array vs Linked List:** **Array** পাশাপাশি মেমোরিতে থাকে বলে যেকোনো ইনডেক্সে $O(1)$-এ যাওয়া যায়, কিন্তু সাইজ ফিক্সড। **Linked List**-এ প্রতিটি নোড পরের নোডের ঠিকানা (Pointer) ধরে রাখে—তাই সাইজ ইচ্ছেমতো বাড়ানো যায় এবং Head-এ ইনসার্ট/ডিলিট **$O(1)$**, কিন্তু নির্দিষ্ট নোড খুঁজতে বা দৈর্ঘ্য গুনতে **$O(n)$** ও Sorted অবস্থায় $n$টি উপাদান বসাতে **$O(n^2)$** লাগে।<br>• **Stack (LIFO — Last In, First Out):** প্লেটের স্তূপের মতো—সবার শেষে যেটা রাখা হয়, সেটাই সবার আগে ওঠে। **ব্যবহার:** ফাংশন কল ও **Recursion** ম্যানেজ করা, Balanced Parenthesis `{( )}` চেক করা, এবং **Infix $\leftrightarrow$ Postfix** রূপান্তর ও Postfix হিসাব করা। ভরা স্ট্যাকে `push` করলে **Overflow** হয়।<br>• **Queue (FIFO — First In, First Out):** ব্যাংকের লাইনের মতো—আগে আসলে আগে সেবা। **ব্যবহার:** **BFS** ও প্রিন্টার/CPU টাস্ক শিডিউলিং।<br>• **বিশেষ রূপ:** **Circular Queue** (`(rear+1)%N == front` হলে Full) সাধারণ Queue-এর খালি জায়গা নষ্ট হওয়া (**False Overflow**) ঠেকায়। **Deque** (Double-ended Queue)-এ দুই পাশ থেকেই কাজ করা যায় বলে একে Stack ও Queue উভয় হিসেবে ব্যবহার করা যায়। এছাড়া **২টি Stack** দিয়ে ১টি Queue বানানো যায়। |
| **৩. Trees, BST, AVL & Heap** | • **Tree কী?** ফোল্ডারের ভেতর ফোল্ডার (Hierarchical File System)-এর মতো শাখা-প্রশাখা যুক্ত ডেটা স্ট্রাকচার, যেখানে কোনো **Cycle থাকে না** ($n$টি নোডে ঠিক **$n-1$**টি এজ থাকে)।<br>• **৩টি Traversal মনে রাখার নিয়ম:** **Preorder** = `Root → Left → Right`, **Inorder** = `Left → Root → Right`, **Postorder** = `Left → Right → Root` (চাইল্ড ডিলিট করে প্যারেন্ট ডিলিট করতে Postorder লাগে)।<br>• **BST (Binary Search Tree):** বামের মান ছোট, ডানের মান বড়। তাই **Inorder** traversal দিলে সবসময় **ছোট থেকে বড় (Ascending)** ক্রমে ডেটা পাওয়া যায়! Search/Insert/Delete গড়ে $O(\log n)$, কিন্তু গাছ একদিকে হেলে গেলে (**Skewed**) Worst-case **$O(n)$** হয়।<br>• **AVL Tree:** এটি Self-balancing BST, যেখানে Left ও Right subtree-এর উচ্চতার পার্থক্য সর্বোচ্চ **1** হতে পারে।<br>• **Tree সূত্র ও Array Index:** $h$ উচ্চতায় সর্বোচ্চ নোড $= 2^{h+1}-1$; $n$টি unlabeled নোডে মোট Binary Tree (Catalan) $= \frac{1}{n+1}\binom{2n}{n}$ (`n=3` $\implies 5$)। Complete Binary Tree অ্যারেতে রাখলে `i` তম নোডের বাম সন্তান `2i` (0-indexed হলে `2i+1`) ও ডান সন্তান `2i+1` (`2i+2`)।<br>• **Heap ও Huffman:** **Priority Queue** বানানোর সেরা উপায় হলো **Heap**; **Min-Heap**-এ সবচেয়ে ছোট মান থাকে **Root**-এ। **Huffman Coding** (ডেটা কম্প্রেশন) প্রতিবার সর্বনিম্ন ফ্রিকোয়েন্সির ২টি নোড জোড়া দেয় (সময় $O(n\log n)$)। |
| **৪. Graphs, BFS/DFS & Shortest Path** | • **BFS vs DFS:** **BFS (Breadth-First Search)** **Queue** ব্যবহার করে লেভেল-বাই-লেভেল এগোয় এবং **Unweighted** গ্রাফের Shortest Path বের করে। **DFS (Depth-First Search)** **Stack** ব্যবহার করে গভীর পর্যন্ত যায়—Cycle detection ও Topological Sort-এ কাজে লাগে।<br>• **Shortest Path অ্যালগরিদম:** **Dijkstra** = Non-negative ওয়েটেড গ্রাফে এক উৎস থেকে সবার দূরত্ব বের করে; **Bellman-Ford** = Negative ওয়েট থাকলেও কাজ করে; **Floyd–Warshall** = সব জোড়ার (All-pairs) দূরত্ব বের করে ($O(V^3)$)।<br>• **Topological Sort, SCC & MST:** **Topological Sort** কেবল **DAG** (Directed Acyclic Graph)-এ হয়। গ্রাফের **Strongly Connected Components (SCC)** বের করে **Kosaraju / Tarjan**। সব নোডকে সর্বনিম্ন খরচে জুড়ে দিতে **MST (Minimum Spanning Tree)** অ্যালগরিদম হলো **Prim's ও Kruskal's**।<br>• **পরীক্ষার সূত্রসমূহ:** Simple undirected গ্রাফে সর্বোচ্চ এজ $= \frac{n(n-1)}{2}$; Complete Bipartite $K_{m,n}$-এ এজ $= mn$ (Chromatic number = `2`); Planar গ্রাফে $E \le 3V - 6$; যেকোনো undirected গ্রাফে বিজোড় ডিগ্রির (Odd-degree) শীর্ষবিন্দু সবসময় **জোড় (Even)** সংখ্যক; স্পেস: Adjacency Matrix $= O(V^2)$, Adjacency List $= O(V+E)$। |
| **৫. Sorting & Algorithm Paradigms** | • **কখন কোন Sort?** **Merge Sort** (সময় গড় ও Worst উভয়ই $O(n\log n)$, **Stable**, কিন্তু অতিরিক্ত মেমোরি নেয় বলে **Not In-place** — Linked List সর্ট করার সেরা)। **Heap Sort** (সর্বদা $O(n\log n)$, In-place, Unstable)। **Quick Sort** (Divide & Conquer; গড় $O(n\log n)$, কিন্তু Pivot খারাপ হলে Worst-case $O(n^2)$)।<br>• **সহজ $O(n^2)$ Sort:** **Bubble, Insertion ও Selection Sort** (তিনটিই In-place)। বিপরীতক্রমে সাজানো $N$টি উপাদানে Bubble Sort-এ সর্বোচ্চ $\frac{N(N-1)}{2}$ swap লাগে। **মনে রাখার ছক:** Stable = `Merge, Insertion, Bubble, Counting` \| Unstable = `Quick, Heap, Selection`।<br>• **অন্যান্য:** **Counting / Radix Sort** তুলনা ছাড়াই সর্ট করে (Non-comparison based)। যেকোনো Comparison-based সর্টের সর্বনিম্ন সীমা (Lower Bound) $= \Omega(n\log n)$।<br>• **DP vs Greedy vs Recursion:** প্রতিটি ধাপে তাৎক্ষণিক সেরাটা নেওয়া হলো **Greedy** (কিন্তু Coin `(1,3,4) -> 6` বা **0/1 Knapsack**-এ এটি ভুল উত্তর দিতে পারে)। তাই Overlapping subproblems + Optimal substructure থাকলে **Dynamic Programming (DP)** ব্যবহার করতে হয় (Bottom-up বা Top-down/Memoization)। **Tower of Hanoi** ($n$ ডিস্ক) সমাধানে লাগে $2^n - 1$ ধাপ। |

---

## Part 1: Complexity, Searching & Hashing (10)

<span style="color: #1D4ED8;">**Q1. What will be the time complexity of the following algorithm?**</span> *[5. Senior Officer (IT) - <span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
```c
sum = 0;
for(i = 1; i <= n; i = i*2)
    for(j = 1; j <= n; j++)
        sum += i*j;
```
* A. O(n)
* B. O(log n)
* C. O(n²)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. O(n log n)**</span>

> **ব্যাখ্যা:** কোনো অ্যালগরিদম ইনপুট সাইজ $n$-এর সাপেক্ষে কত দ্রুত বা ধীরে কাজ করে, তা মাপার পদ্ধতিকে **Time Complexity (সময় জটিলতা)** বলে। এখানে দুইটি nested লুপ (একটির ভেতর আরেকটি) রয়েছে:
> ১. বাইরের লুপে `i = i * 2` করে বাড়ছে (অর্থাৎ $1, 2, 4, 8, \dots, n$)। প্রতি ধাপে মান দ্বিগুণ হওয়ায় এই লুপটি মোট $\log_2 n$ বার বা $O(\log n)$ বার চলবে।
> ২. ভেতরের লুপে `j++` করে $1$ থেকে $n$ পর্যন্ত যাচ্ছে, অর্থাৎ বাইরের লুপের প্রতিটি ধাপের জন্য ভেতরের লুপটি $n$ বার বা $O(n)$ বার চলবে।
> ৩. মোট সময় = $O(\log n) \times O(n) = O(n \log n)$।  
> **উদাহরণ:** ধরুন একটি ব্যাংকের $n = 1024$ জন গ্রাহকের ডেটা আছে; প্রতিবার দ্বিগুণ লাফে ধাপ এগোলে ($\log_2 1024 = 10$ ধাপ) এবং প্রতিটি ধাপে সবার ব্যালেন্স যোগ করলে মোট $10 \times 1024$ বার কাজ করতে হবে।

> **অন্যান্য অপশনের কাজ:**
> * **O(n) (Linear Time):** লুপ একবার $1$ থেকে $n$ পর্যন্ত চললে এমন সময় লাগে (যেমন লিনিয়ার সার্চ)।
> * **O(log n) (Logarithmic Time):** প্রতি ধাপে কাজের পরিমাণ অর্ধেক কমে গেলে বা কাউন্টার দ্বিগুণ হলে এমন সময় লাগে (যেমন বাইনারি সার্চ)।
> * **O(n²) (Quadratic Time):** দুটি লুপই যদি $1$ থেকে $n$ পর্যন্ত ১ করে বাড়ত, তবে $n \times n = n^2$ সময় লাগত।

---

<span style="color: #1D4ED8;">**Q2. The average search time for a hash table using separate chaining with a load factor $\alpha$ is:**</span> *[5. Senior Officer (IT) - <span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. $O(1+\alpha)$**</span>
* B. $O(\alpha^2)$
* C. $O(\log \alpha)$
* D. $O(\alpha)$

> **ব্যাখ্যা:** **Hash Table** হলো এমন একটি ডেটা স্ট্রাকচার যেখানে হ্যাশ ফাংশনের মাধ্যমে দ্রুত ডেটা খুঁজে পাওয়া যায়। যখন দুটি ডেটা একই স্লটে (bucket) পড়ে (**Collision**), তখন **Separate Chaining** পদ্ধতিতে প্রতিটি স্লটে একটি **Linked List** ব্যবহার করে ডেটাগুলো ঝুলিয়ে রাখা হয়। **Load Factor ($\alpha$)** হলো প্রতি স্লটে গড়ে কতটি উপাদান আছে তার অনুপাত ($\alpha = \frac{n}{m}$, যেখানে $n$ = মোট উপাদান, $m$ = মোট স্লট)। কোনো ডেটা খুঁজতে হ্যাশ ফাংশন হিসাব করতে $O(1)$ সময় লাগে এবং ওই স্লটের লিংকড লিস্টে গড়ে $\alpha$ টি উপাদান পরীক্ষা করতে $O(\alpha)$ সময় লাগে। তাই গড় অনুসন্ধান সময় **$O(1 + \alpha)$**।  
> **উদাহরণ:** ব্যাংকের ১০টি লকারে গড়ে ৫টি করে ফাইল থাকলে ($\alpha = 5$), নির্দিষ্ট লকার খুঁজে পেতে $1$ ধাপ এবং ভেতরের ৫টি ফাইল দেখতে গড়ে $\alpha$ ধাপ সময় লাগবে।

> **অন্যান্য অপশনের কাজ:**
> * **$O(\alpha^2)$:** আলাদা চেইনিং-এ প্রতিটি স্লটে সাধারণ লিনিয়ার লিস্ট থাকে, বর্গাকার ($\alpha^2$) অনুসন্ধানের প্রয়োজন হয় না।
> * **$O(\log \alpha)$:** লিংকড লিস্টে বাইনারি সার্চ করা যায় না বলে লগারিদমিক সময় পাওয়া যায় না (যদি না Balanced Tree ব্যবহার করা হয়)।
> * **$O(\alpha)$:** এতে হ্যাশ ফাংশন হিসাব করা ও খালি স্লট দেখার ধ্রুবক সময় $O(1)$ বাদ পড়ে যায় (যদি $\alpha$ খুব ছোট হয় যেমন $0.1$, তবে $O(1+\alpha)$ সঠিক)।

---

<span style="color: #1D4ED8;">**Q3. Which of the following runs the fastest?**</span> *[5. Senior Officer (IT) - <span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. $O(\log(n))$**</span>
* B. $O(n)$
* C. $O(n \cdot \log(n))$
* D. $O()$ *(প্রশ্নে অসম্পষ্ট)*

> **ব্যাখ্যা:** অ্যালগরিদমের **Time Complexity** যত ছোট হয়, সেটি তত দ্রুত (**fastest**) চলে। বড় ইনপুট $n$-এর জন্য বৃদ্ধির হার (Growth Rate) অনুযায়ী ক্রম হলো: $O(1) < O(\log n) < O(n) < O(n \log n) < O(n^2) < O(2^n)$। তাই প্রদত্ত অপশনগুলোর মধ্যে **$O(\log n)$** সবচেয়ে কম সময়ে কাজ শেষ করে এবং সবচেয়ে দ্রুত চলে।  
> **উদাহরণ:** যদি $n = 1,000,000$ হয়, তবে $\log_2(1,000,000) \approx 20$ ধাপেই কাজ শেষ হবে, যেখানে $O(n)$ এর জন্য ১০ লক্ষ ধাপ লাগবে।

> **অন্যান্য অপশনের কাজ:**
> * **$O(n)$:** ইনপুট বাড়ার সাথে সাথে সময় সমানুপাতিক হারে বাড়ে; এটি $O(\log n)$-এর চেয়ে ধীর।
> * **$O(n \cdot \log(n))$:** সাধারণত মার্জ সর্ট বা কুইক সর্টে দেখা যায়; এটি $O(n)$ ও $O(\log n)$ উভয়ের চেয়ে ধীর।
> * **$O()$:** মূল প্রশ্নপত্রে টাইপো বা মুদ্রণ ত্রুটির কারণে বন্ধনীর ভেতরের মান অনুপস্থিত রয়েছে।

---

<span style="color: #1D4ED8;">**Q4. Given a hash table with 25 slots that stores 2000 elements, the load factor for the hash table is —**</span> *[Exam #32]*
* A. 0.0125
* B. 1.25
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 80**</span>
* D. 8000

> **ব্যাখ্যা:** হ্যাশ টেবিলের **Load Factor ($\alpha$)** বলতে বোঝায় টেবিলটি কতটুকু পূর্ণ আছে বা প্রতি স্লটে গড়ে কয়টি উপাদান জমা আছে। এর সূত্র হলো:
> $$\alpha = \frac{\text{মোট উপাদান (}n\text{)}}{\text{মোট স্লট বা বাকেট (}m\text{)}}$$
> এখানে $n = 2000$ এবং $m = 25$। সুতরাং, $\alpha = \frac{2000}{25} = 80$।  
> **উদাহরণ:** ২৫টি তাকের একটি আলমারিতে ২০০০টি ফাইল রাখলে প্রতিটি তাকে গড়ে $2000 \div 25 = 80$টি করে ফাইল থাকবে।

> **অন্যান্য অপশনের কাজ:**
> * **0.0125:** এটি $\frac{25}{2000}$ অর্থাৎ উল্টোভাবে ভাগ করলে পাওয়া যায়, যা ভুল।
> * **1.25:** ভুল হিসাব (যেমন $25 \times 0.05$ বা অনুরূপ)।
> * **8000:** ভুল হিসাব; সঠিক ভাগফল $80$।

---

<span style="color: #1D4ED8;">**Q5. Suppose you searching student data using student number as the key. Which of the following arrangement of the student data is suited for binary search?**</span> *[1. AP’2021 - Combined Bank]*
* A. Student data are arranged in the positions indicated by the student number's hash values
* B. Student data are arranged randomly irrespective of the student number.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Student data are arranged in ascending order of student numbers.**</span>
* D. Student data are arranged in the order of the cell addresses of the student's number location.

> **ব্যাখ্যা:** **Binary Search (বাইনারি সার্চ)** কাজ করার প্রধান ও বাধ্যতামূলক শর্ত হলো ডেটাগুলো অবশ্যই **Sorted (সাজানো)** অবস্থায় থাকতে হবে—হয় ছোট থেকে বড় (**Ascending Order**) অথবা বড় থেকে ছোট (**Descending Order**)। কারণ বাইনারি সার্চ প্রতিবার মাঝখানের মানের সাথে তুলনা করে অর্ধেক ডেটা বাদ দেয়। ডেটা সাজানো না থাকলে মাঝের মান দেখে ডানে না বামে যেতে হবে তা বোঝা সম্ভব নয়।  
> **উদাহরণ:** অভিধানে (Dictionary) শব্দগুলো বর্ণানুক্রমে সাজানো থাকে বলেই আমরা মাঝখান থেকে পৃষ্ঠা উল্টে দ্রুত যেকোনো শব্দ খুঁজে পাই।

> **অন্যান্য অপশনের কাজ:**
> * **Hash values অনুযায়ী সাজানো (Hashing):** এটি **Hash Table Search**-এর জন্য উপযুক্ত, বাইনারি সার্চের জন্য নয়।
> * **Randomly সাজানো:** এলোমেলো ডেটায় শুধু **Linear Search** কাজ করে, বাইনারি সার্চ নয়।
> * **Cell addresses অনুযায়ী সাজানো:** মেমোরি ঠিকানা অনুযায়ী সাজালে স্টুডেন্ট নম্বরের ক্রম বজায় থাকে না, তাই বাইনারি সার্চ করা যায় না।

---

<span style="color: #1D4ED8;">**Q6. The Average-case Time Complexity of the binary search algorithm is**</span> *[16. SO (IT) - September’2021]*
* A. O(n/2log n)
* B. O(n log n)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. O(log n)**</span>
* D. O(1)

> **ব্যাখ্যা:** **Binary Search** প্রতিটি তুলনায় অনুসন্ধানের ক্ষেত্রকে অর্ধেক ($n/2, n/4, n/8, \dots$) করে ফেলে। ফলে গড় (**Average-case**) এবং সবচেয়ে খারাপ (**Worst-case**) উভয় অবস্থাতেই এর Time Complexity হয় **$O(\log n)$**। কেবল প্রথম ধাপেই (মাঝখানে) উপাদানটি পাওয়া গেলে **Best-case** হয় $O(1)$।  
> **উদাহরণ:** ১ থেকে ১০০-এর মধ্যে লুকানো একটি সংখ্যা "কম না বেশি" জিজ্ঞাসা করে খুঁজতে গড়ে $\log_2(100) \approx 7$ বারের মধ্যেই পাওয়া যায়।

> **অন্যান্য অপশনের কাজ:**
> * **O(n/2log n):** এমন কোনো প্রমিত জটিলতা বাইনারি সার্চে নেই।
> * **O(n log n):** এটি **Merge Sort** বা **Quick Sort** (গড় ক্ষেত্র)-এর সময় জটিলতা।
> * **O(1) (Constant Time):** এটি বাইনারি সার্চের কেবল **Best-case** (যখন প্রথমবারেই মাঝের উপাদানটি মিলে যায়)।

---

<span style="color: #1D4ED8;">**Q7. The binary search algorithm searches for a given item when items are sorted if the number of items is 1 million. The following is the closest to the maximum number of comparisons required to find the item.**</span> *[16. SO (IT) - September’2021]*
* A. 15
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 20**</span>
* C. 25
* D. 30

> **ব্যাখ্যা:** $n$ সংখ্যক সাজানো উপাদানে বাইনারি সার্চের মাধ্যমে একটি উপাদান খুঁজতে সর্বোচ্চ তুলনার সংখ্যা প্রায় $\lceil \log_2 n \rceil$। এখানে $n = 1\text{ million} = 10^6$। আমরা জানি, $2^{10} = 1024 \approx 10^3$, তাই $2^{20} = (2^{10})^2 = 1,048,576 \approx 10^6$। অর্থাৎ, $\log_2(1,000,000) \approx 19.93 \approx \mathbf{20}$। তাই সর্বোচ্চ প্রায় **২০টি** তুলনার প্রয়োজন হবে।  
> **উদাহরণ:** ব্যাংকের ১০ লক্ষ গ্রাহকের সাজানো তালিকা থেকে নির্দিষ্ট অ্যাকাউন্ট নম্বর খুঁজতে বাইনারি সার্চে সর্বোচ্চ ২০টি ধাপই যথেষ্ট!

> **অন্যান্য অপশনের কাজ:**
> * **15:** $2^{15} = 32,768$, যা ১০ লক্ষের চেয়ে অনেক কম।
> * **25:** $2^{25} \approx 3.35\text{ crore}$, এটি অনেক বেশি।
> * **30:** $2^{30} \approx 1\text{ billion}$, এটি ১০০ কোটির জন্য প্রযোজ্য।

---

<span style="color: #1D4ED8;">**Q8. The time complexity of binary search is ----------------**</span> *[27. Combined 3 Bank — Sonali, Rupali, Janata (AP) MCQ Test - 16-11-2018]*
* A. constant
* B. quadratic
* C. exponent
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. logarithmic**</span>

> **ব্যাখ্যা:** বাইনারি সার্চের সময় জটিলতা হলো $O(\log n)$, যার গাণিতিক নাম **Logarithmic Time Complexity**। কারণ ইনপুট $n$ দ্বিগুণ হলেও কাজের ধাপ মাত্র ১টি বাড়ে।  
> **উদাহরণ:** ৫১২টি পাতার বইয়ে কোনো নম্বর খুঁজতে ৯ ধাপ লাগে, আর ১০২৪টি পাতার বইয়ে লাগে মাত্র ১০ ধাপ—এটাই লগারিদমিক বৃদ্ধি।

> **অন্যান্য অপশনের কাজ:**
> * **Constant ($O(1)$):** ইনপুট সাইজ যাই হোক না কেন, সময় একই থাকে (যেমন অ্যারে ইন্ডেক্স দিয়ে ডেটা পড়া)।
> * **Quadratic ($O(n^2)$):** ইনপুট দ্বিগুণ হলে সময় চারগুণ হয় (যেমন Bubble Sort)।
> * **Exponent ($O(2^n)$):** ইনপুট বাড়লে সময় সূচকীয়ভাবে মারাত্মক দ্রুত বাড়ে (যেমন সাধারণ রিকার্সিভ ফিবোনাচ্চি)।

---

<span style="color: #1D4ED8;">**Q9. When the linear search used?**</span> *[Exam #5]*
* A. When the list has only few elements.
* B. When performing a single search in an unordered list
* C. Used all the time
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. When the list has only a few elements and when performing a single search in an unordered list**</span>

> **ব্যাখ্যা:** **Linear Search** (শুরু থেকে শেষ পর্যন্ত এক এক করে খোঁজা) ব্যবহার করা লাভজনক যখন:
> ১. তালিকায় খুব কম সংখ্যক উপাদান থাকে (কারণ তখন সর্ট করার ঝামেলা করে বাইনারি সার্চ চালানোর দরকার নেই), এবং
> ২. তালিকাটি অসাজানো (**Unordered**) হয় এবং সেখানে মাত্র একবারই খুঁজতে হয় (সাজাতে $O(n \log n)$ সময় নষ্ট করার চেয়ে একবার $O(n)$ সময়ে খুঁজে নেওয়াই দ্রুত)।  
> **উদাহরণ:** টেবিলের ওপর এলোমেলোভাবে পড়ে থাকা ১০টি কাগজের মধ্যে নির্দিষ্ট একটি রসিদ একবার খুঁজতে হলে সেগুলোকে আগে ক্রমানুসারে না সাজিয়ে সরাসরি এক এক করে দেখা (Linear Search) বুদ্ধিমানের কাজ।

> **অন্যান্য অপশনের কাজ:**
> * **A ও B:** উভয়ই আংশিকভাবে সঠিক, কিন্তু **D** অপশনটি দুটি সঠিক কারণকেই একত্রে ধারণ করেছে।
> * **Used all the time:** বড় ও সাজানো ডেটায় লিনিয়ার সার্চ ব্যবহার করলে সিস্টেম অনেক ধীর হয়ে যাবে, তাই সবসময় এটি ব্যবহার করা হয় না।

---

<span style="color: #1D4ED8;">**Q10. The complexity of Binary search algorithm is —**</span> *[29. Combined Bank — Senior Officer (IT/ICT) MCQ Test - 31-11-2018 (DU) & 30. ICB (AP) Preliminary Exam-2017]*
* A. O(n)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. O(log n)**</span>
* C. $O(n^2)$
* D. O(n log n)

> **ব্যাখ্যা:** সাজানো অ্যারেতে **Binary Search** প্রতি ধাপে ডেটার পরিমাণ অর্ধেক করে ফেলে বলে এর Time Complexity হলো **$O(\log n)$** (base 2)।  
> **উদাহরণ:** ৩২ জন ছাত্রের সাজানো রোল নম্বর থেকে নির্দিষ্ট রোল খুঁজতে সর্বোচ্চ $\log_2(32) = 5$ বার তুলনা করতে হয়।

> **অন্যান্য অপশনের কাজ:**
> * **O(n):** এটি **Linear Search**-এর সময় জটিলতা।
> * **$O(n^2)$:** এটি সাধারণ **Bubble Sort**, **Selection Sort** বা **Insertion Sort** (worst case)-এর সময় জটিলতা।
> * **O(n log n):** এটি **Merge Sort** বা **Heap Sort**-এর সময় জটিলতা।

---

## Part 2: Linear Data Structures — Arrays, Linked Lists, Stack, Queue & Polish Notation (28)

<span style="color: #1D4ED8;">**Q11. Consider a sorted array containing 1024 elements. Approximately how many comparisons are required in the worst case for binary search?**</span> *[1. Combined Bank (AP) - <span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 10**</span>
* B. 32
* C. 512
* D. 1024

> **ব্যাখ্যা:** ১০২৪টি সাজানো উপাদানের অ্যারেতে **Binary Search** চালালে প্রতি ধাপে অ্যারে অর্ধেক হয়: $1024 \to 512 \to 256 \to 128 \to 64 \to 32 \to 16 \to 8 \to 4 \to 2 \to 1$। অর্থাৎ, $\log_2(1024) = \mathbf{10}$ (কারণ $2^{10} = 1024$)। তাই সবচেয়ে খারাপ ক্ষেত্রে (**Worst case**) প্রায় **১০টি** তুলনার প্রয়োজন হয়।  
> **উদাহরণ:** ১০২৪ পৃষ্ঠার একটি ডিকশনারি প্রতিবার ঠিক মাঝখান থেকে ভাগ করলে মাত্র ১০ বারেই কাঙ্ক্ষিত পৃষ্ঠায় পৌঁছানো যায়।

> **অন্যান্য অপশনের কাজ:**
> * **32:** এটি $\sqrt{1024}$, যা **Jump Search**-এর কাছাকাছি কিন্তু বাইনারি সার্চের নয়।
> * **512:** এটি **Linear Search**-এর গড় তুলনার সংখ্যা ($n/2$)।
> * **1024:** এটি **Linear Search**-এর সবচেয়ে খারাপ ক্ষেত্রের (Worst-case) তুলনার সংখ্যা ($n$)।

---

<span style="color: #1D4ED8;">**Q12. What is the term commonly used for inserting a new node at the beginning of a singly linked list?**</span> *[3. Officer (IT) - <span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">27.07.2026</span>]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. O(1)**</span>
* B. O(log n)
* C. O(n)
* D. O(n²)

> **ব্যাখ্যা:** *(বি.দ্র.: মূল প্রশ্নের অপশনগুলোতে Time Complexity দেওয়া আছে)*। একটি **Singly Linked List**-এর একদম শুরুতে (**Head**-এ) নতুন একটি নোড যোগ করতে কোনো লুপ চালিয়ে পুরো লিস্ট ঘুরতে হয় না। কেবল নতুন নোডের `next` পয়েন্টারটিকে বর্তমান `head`-এ সেট করে `head`-কে নতুন নোডে নিয়ে আসতে হয়। এই দুটি কাজ করতে সবসময় সমান সময় লাগে, তাই এর Time Complexity হলো **$O(1)$ (Constant Time)**।  
> **উদাহরণ:** ট্রেনের ইঞ্জিনের (Head) সাথে একদম সামনে নতুন একটি বগি জুড়ে দিলে পেছনের ১০০টি বগি সরাতে হয় না—সময় সবসময় একই লাগে।

> **অন্যান্য অপশনের কাজ:**
> * **O(log n):** সাধারণ সিঙ্গলি লিংকড লিস্টে সরাসরি মাঝখানে যাওয়া যায় না বলে $O(\log n)$ পাওয়া যায় না।
> * **O(n):** কোনো নির্দিষ্ট `tail` পয়েন্টার না থাকলে লিংকড লিস্টের **শেষে** নোড যোগ করতে বা কোনো মান খুঁজতে $O(n)$ সময় লাগে।
> * **O(n²):** লিস্টের শুরুতে একটি নোড যোগ করতে দ্বিগুণ লুপের প্রয়োজন হয় না।

---

<span style="color: #1D4ED8;">**Q13. What data structure is often results in a time-space tradeoff by using extra memory to speed up operations?**</span> *[8. Officer IT - <span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">2026</span>]*
* A. Arrays
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Hash tables**</span>
* C. Stacks
* D. Queues

> **ব্যাখ্যা:** কম্পিউটার বিজ্ঞানে **Time-Space Tradeoff** মানে হলো অতিরিক্ত মেমোরি (Space) খরচ করে কাজের গতি (Time) বাড়ানো। **Hash Table** এই নীতির সেরা উদাহরণ: এটি ডেটা রাখার জন্য মূল ডেটার চেয়ে বড় একটি অ্যারে বা টেবিল (কিছু ফাঁকা জায়গাসহ) ব্যবহার করে, যাতে **Load Factor** কম থাকে এবং Collision এড়িয়ে $O(1)$ সময়ে অত্যন্ত দ্রুত ডেটা খোঁজা, যোগ বা মুছে ফেলা যায়।  
> **উদাহরণ:** বইয়ের সূচিপত্র (Index) তৈরি করতে অতিরিক্ত কয়েক পৃষ্ঠা কাগজ (Space) খরচ হয়, কিন্তু এর ফলে কাঙ্ক্ষিত অধ্যায় খুঁজতে সময় (Time) অনেক বেঁচে যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Arrays:** এতে ডেটা পাশাপাশি থাকে, অতিরিক্ত মেমোরি খরচ করে অপারেশন দ্রুত করার (Time-space tradeoff) মূল কাঠামো এটি নয়।
> * **Stacks:** এটি **LIFO (Last In First Out)** নীতিতে চলে; মেমোরি বাড়িয়ে সার্চ দ্রুত করার জন্য তৈরি নয়।
> * **Queues:** এটি **FIFO (First In First Out)** নীতিতে সিরিয়াল রক্ষার জন্য ব্যবহৃত হয়।

---

<span style="color: #1D4ED8;">**Q14. The following postfix expression is evaluated where A=4, B=3, C=5, and D = 6. What is its result? `A B 2 * + D B - C * -`**</span> *[9. Senior Officer IT - Octber’2025]*
* A. -3
* B. 0
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. -5**</span>
* D. 403

> **ব্যাখ্যা:** **Postfix Expression** (যেখানে অপারেটর অপারেন্ডের পরে বসে) সমাধান করতে বাম থেকে ডানে পড়ে **Stack** ব্যবহার করতে হয়। মানগুলো বসালে পাই: `4 3 2 * + 6 3 - 5 * -`।
> **ধাপে ধাপে ট্রেস (Step-by-step):**
> ১. `4`, `3`, `2` স্ট্যাকে রাখি $\to$ Stack: `[4, 3, 2]`
> ২. `*` পেলে ওপরের দুটি (`3` ও `2`) পপ করে গুণ: $3 \times 2 = 6$ $\to$ Stack: `[4, 6]`
> ৩. `+` পেলে পপ করে যোগ: $4 + 6 = 10$ $\to$ Stack: `[10]`
> ৪. `6`, `3` স্ট্যাকে রাখি $\to$ Stack: `[10, 6, 3]`
> ৫. `-` পেলে পপ করে বিয়োগ ($6 - 3 = 3$) $\to$ Stack: `[10, 3]`
> ৬. `5` স্ট্যাকে রাখি $\to$ Stack: `[10, 3, 5]`
> ৭. `*` পেলে পপ করে গুণ ($3 \times 5 = 15$) $\to$ Stack: `[10, 15]`
> ৮. `-` পেলে পপ করে বিয়োগ ($10 - 15 = \mathbf{-5}$) $\to$ চূড়ান্ত উত্তর **-5**।  
> **উদাহরণ:** ক্যালকুলেটর বা কম্পাইলার গাণিতিক সমীকরণে বন্ধনী ছাড়াই অগ্রাধিকার বুঝতে এভাবে স্ট্যাক ব্যবহার করে।

> **অন্যান্য অপশনের কাজ:**
> * **-3, 0, 403:** এগুলো অপারেটরগুলোর বিয়োগের ক্রম বা অগ্রাধিকার ভুল করলে তৈরি হওয়া ভুল ফলাফল।

---

<span style="color: #1D4ED8;">**Q15. What is the worst case time complexity of inserting n elements into an empty linked list, if the linked list needs to be maintained in sorted order?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*
* A. $\Theta(n)$
* B. $O(n \log n)$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. $\Theta(n^2)$**</span>
* D. $\Theta(1)$

> **ব্যাখ্যা:** একটি খালি **Linked List**-এ একের পর এক $n$টি উপাদান **Sorted (সাজানো)** অবস্থায় ঢোকাতে চাইলে, সবচেয়ে খারাপ ক্ষেত্রে (**Worst case** — যেমন উপাদানগুলো যদি বড় ক্রমে আসে) প্রতিবার নতুন উপাদানটির সঠিক স্থান খুঁজতে পুরো লিস্টের শেষ পর্যন্ত যেতে হবে।
> * ১ম উপাদানের জন্য তুলনা: $0$
> * ২য় উপাদানের জন্য: $1$
> * ...
> * $n$-তম উপাদানের জন্য: $n-1$
> মোট কাজ = $0 + 1 + 2 + \dots + (n-1) = \frac{n(n-1)}{2}$, যার ক্রম হলো **$\Theta(n^2)$**।  
> **উদাহরণ:** সারিতে দাঁড়ানো মানুষদের উচ্চতা অনুযায়ী সাজাতে গিয়ে প্রতিবার নতুন আসা সবচেয়ে লম্বা মানুষকে সবার পেছন পর্যন্ত হেঁটে গিয়ে দাঁড়াতে হলে মোট হাঁটার পরিমাণ বর্গাকারে ($n^2$) বাড়বে।

> **অন্যান্য অপশনের কাজ:**
> * **$\Theta(n)$:** একটি মাত্র উপাদান খুঁজতে বা সাজানো ছাড়া শুরুতে $n$টি উপাদান ঢোকাতে $O(n)$ লাগে।
> * **$O(n \log n)$:** লিংকড লিস্টে সব ডেটা একসাথে নিয়ে **Merge Sort** করলে $O(n \log n)$ লাগে, কিন্তু প্রতিবার ইনসার্ট করে সাজানো রাখতে নয়।
> * **$\Theta(1)$:** এটি কেবল খালি বা জানা অবস্থানে একটি নোড বসানোর সময়।

---

<span style="color: #1D4ED8;">**Q16. Which one of the following is an application of Stack Data Structure?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*
* A. Managing function calls
* B. The stock span problem
* C. Arithmetic expression evaluation
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. All of the above**</span>

> **ব্যাখ্যা:** **Stack** (**LIFO — Last In First Out**) নীতিতে কাজ করে বলে প্রোগ্রামিংয়ের অসংখ্য কাজে এটি ব্যবহৃত হয়:
> ১. **Function Calls (Call Stack):** একটি ফাংশনের ভেতর থেকে আরেকটি ফাংশন কল হলে সবার শেষের ফাংশনটি আগে কাজ শেষ করে ফিরে আসে।
> ২. **Stock Span Problem:** শেয়ার বাজারে টানা কতদিন শেয়ারের দাম আজকের চেয়ে কম বা সমান ছিল তা দ্রুত বের করতে মনোটোনিক স্ট্যাক ব্যবহৃত হয়।
> ৩. **Arithmetic Expression Evaluation:** Infix থেকে Postfix রূপান্তর ও হিসাব করতে স্ট্যাক লাগে।  
> **উদাহরণ:** ব্রাউজারের Back বাটন বা ওয়ার্ড প্রসেসরের Undo (`Ctrl+Z`) ফিচারও ঠিক একইভাবে স্ট্যাক ব্যবহার করে।

> **অন্যান্য অপশনের কাজ:**
> * **A, B ও C:** এই তিনটি অপশনই স্ট্যাকের একদম প্রকৃত ও প্রসিদ্ধ ব্যবহার, তাই সঠিক উত্তর **All of the above**।

---

<span style="color: #1D4ED8;">**Q17. What are the advantages of Linear Search over Binary Search?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*
* A. The array is ordered.
* B. Less number of comparison
* C. less time and space complexity
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Linear search can be used irrespective of whether the array is sorted or not**</span>

> **ব্যাখ্যা:** **Binary Search** অত্যন্ত দ্রুত হলেও এর একটি বড় সীমাবদ্ধতা হলো—অ্যারেটি অবশ্যই **Sorted** থাকতে হয়। অপরদিকে, **Linear Search**-এর সবচেয়ে বড় সুবিধা হলো অ্যারে সাজানো থাকুক বা এলোমেলো থাকুক, উভয় অবস্থাতেই এটি কাজ করতে পারে।  
> **উদাহরণ:** ব্যাংকের কাউন্টারে এলোমেলোভাবে জমা হওয়া চেকগুলোর মধ্য থেকে একটি নির্দিষ্ট চেক খুঁজতে সেগুলো না সাজিয়েই Linear Search করা যায়।

> **অন্যান্য অপশনের কাজ:**
> * **The array is ordered:** এটি Binary Search-এর শর্ত, Linear Search-এর সুবিধা নয়।
> * **Less number of comparison:** বড় ডেটায় Binary Search-এ তুলনা অনেক কম লাগে।
> * **Less time and space complexity:** সময়ের দিক থেকে Binary Search ($O(\log n)$) Linear Search ($O(n)$)-এর চেয়ে অনেক দ্রুত।

---

<span style="color: #1D4ED8;">**Q18. In the worst case, the number of comparisons needed to search a singly linked list of length n for a given element is —**</span> *[Exam #32]*
* A. $\log(2*n)$
* B. $\frac{n}{2}$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. $n$**</span>
* D. $\log(2*n)-1$

> **ব্যাখ্যা:** একটি **Singly Linked List**-এ অ্যারের মতো সরাসরি ইন্ডেক্স দিয়ে মাঝখানের উপাদানে যাওয়া যায় না (**No Random Access**)। তাই কাঙ্ক্ষিত উপাদানটি একদম শেষে থাকলে বা লিস্টে না থাকলে (**Worst case**) প্রথম নোড থেকে শুরু করে শেষ নোড পর্যন্ত সবগুলো অর্থাৎ মোট **$n$** বার তুলনা করতে হয়।  
> **উদাহরণ:** ১০টি বগির একটি ট্রেনের ভেতর দিয়ে হেঁটে একজন যাত্রীকে খুঁজতে গেলে যদি তিনি একদম শেষ বগিতে থাকেন বা না থাকেন, তবে ১০টি বগিই পরীক্ষা করতে হবে।

> **অন্যান্য অপশনের কাজ:**
> * **$\log(2*n)$ ও $\log(2*n)-1$:** লগারিদমিক তুলনা সাধারণত সাজানো অ্যারেতে (Binary Search) বা ব্যালেন্সড ট্রিতে হয়, লিংকড লিস্টে নয়।
> * **$\frac{n}{2}$:** এটি লিংকড লিস্টে সফল অনুসন্ধানের **গড় (Average)** তুলনার সংখ্যা।

---

<span style="color: #1D4ED8;">**Q19. The minimum number of stacks needed to implement a queue is —**</span> *[Exam #32]*
* A. 1
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 2**</span>
* C. 3
* D. 4

> **ব্যাখ্যা:** **Queue** কাজ করে **FIFO (First In First Out)** নীতিতে, আর **Stack** কাজ করে **LIFO** নীতিতে। একটি স্ট্যাক ব্যবহার করলে সবার আগে ঢোকানো ডেটা নিচে চাপা পড়ে যায় এবং সবার শেষে বের হয়। কিন্তু **২টি স্ট্যাক** (`Stack1` এবং `Stack2`) নিলে `Stack1`-এ ডেটা `push` করে এবং `dequeue` করার সময় সব ডেটা `Stack1` থেকে `Stack2`-এ স্থানান্তর করলে ক্রমটি উল্টে গিয়ে প্রথমে ঢোকানো ডেটাটি `Stack2`-এর ওপরে চলে আসে এবং আগে বের হতে পারে।  
> **উদাহরণ:** একটি সরু পাত্রে (Stack 1) ৩টি প্লেট রাখলে নিচেরটি বের করতে হলে ওপরের প্লেটগুলো আরেকটি পাত্রে (Stack 2) সরিয়ে রাখতে হয়—তখনই ১ম প্লেটটি আগে পাওয়া যায়।

> **অন্যান্য অপশনের কাজ:**
> * **1:** কেবল ১টি স্ট্যাক দিয়ে (ফাংশন কল স্ট্যাক/রিকার্সন ছাড়া) সরাসরি Queue তৈরি করা সম্ভব নয়।
> * **3 ও 4:** ৩ বা ৪টি স্ট্যাকের প্রয়োজন নেই; সর্বনিম্ন ২টি স্ট্যাকই যথেষ্ট।

---

<span style="color: #1D4ED8;">**Q20. What is the prefix conversion of the expression $A+(B-C)*D$?**</span> *[12. BCC-AP - 2023]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**`+A*-BCD`**</span>

> **ব্যাখ্যা:** **Prefix (Polish Notation)**-এ অপারেটর অপারেন্ডের আগে বসে (`Operator Operand1 Operand2`)। অপারেটর অগ্রাধিকার (Precedence) অনুযায়ী ধাপে ধাপে রূপান্তর:
> ১. মূল রাশি: $A + (B - C) * D$
> ২. প্রথমে বন্ধনীর ভেতরের বিয়োগ `(B - C)` কে Prefix করি $\to$ `-BC`। রাশি দাঁড়াল: $A + (-BC) * D$
> ৩. এরপর গুণের অগ্রাধিকার (`*`) যোগের (`+`) চেয়ে বেশি, তাই `(-BC) * D` কে Prefix করি $\to$ `*-BCD`। রাশি দাঁড়াল: $A + (*-BCD)$
> ৪. সবশেষে যোগ (`+`) কে সামনে নিলে চূড়ান্ত Prefix রাশি হয়: **`+A*-BCD`**।  
> **উদাহরণ:** পোলিশ গণিতবিদ জান লুকাসিউইচ-এর নামানুসারে তৈরি এই পদ্ধতিতে কোনো ব্র্যাকেটের প্রয়োজন পড়ে না।

> **অন্যান্য অপশনের কাজ:**
> * এই প্রশ্নটিতে মূল পরীক্ষায় কোনো মাল্টিপল চয়েস অপশন ছিল না (লিখিত বা শর্ট আনসার টাইপ)।

---

<span style="color: #1D4ED8;">**Q21. Find the output of the following prefix expression `* + 2-2 1/4 2 + -531`**</span> *[13. Nuclear Power Plant Company Bangladesh Limited (NPCBL)-2023]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 2**</span>
* B. 12
* C. 10
* D. 4

> **ব্যাখ্যা:** **Prefix Expression** সমাধান করতে ডান দিক থেকে বাম দিকে পড়ে **Stack** ব্যবহার করতে হয়; যখনই কোনো অপারেটর পাওয়া যায়, স্ট্যাকের ওপরের দুটি অপারেন্ড নিয়ে হিসাব করে ফলাফল আবার স্ট্যাকে রাখতে হয়। যেমন, বামের অংশ `* + 2 - 2 1 / 4 2`-এ: `- 2 1 = 1`, `+ 2 1 = 3`, `/ 4 2 = 2`। *(বি.দ্র.: মূল পরীক্ষার প্রশ্নপত্রে শেষে অতিরিক্ত টোকেন `+ - 5 3 1` যুক্ত হয়ে মুদ্রণ ত্রুটি রয়েছে, তবে পরীক্ষার অফিশিয়াল উত্তরপত্র অনুযায়ী এর উত্তর **2** ধরা হয়েছে।)*  
> **উদাহরণ:** Prefix মূল্যায়নে সবসময় ডান থেকে বামে স্ক্যান করতে হয়, যা Postfix-এর ঠিক বিপরীত।

> **অন্যান্য অপশনের কাজ:**
> * **12, 10, 4:** অপারেটরগুলোর ভুল গ্রুপিং বা বাম-থেকে-ডান নিয়ম প্রয়োগ করলে এ ধরনের ফলাফল আসে।

---

<span style="color: #1D4ED8;">**Q22. A Stack is also called-**</span> *[14. Assistant Maintenance Engineer (Multiple Ministry)]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Last In First Out**</span>
* B. First In Last Out
* C. Last In Last Out
* D. First In First Out

> **ব্যাখ্যা:** **Stack**-এ যে উপাদানটি সবার শেষে (`Last In`) ঢোকানো হয়, সেটিই সবার আগে (`First Out`) বের হয়। তাই Stack-কে প্রমিতভাবে **LIFO (Last In First Out)** বলা হয়। *(নোট: FILO বা First In Last Out অর্থগতভাবে একই হলেও পরীক্ষায় প্রমিত নাম হিসেবে **Last In First Out** উত্তর নেওয়া হয়)*।  
> **উদাহরণ:** বিয়েবাড়িতে একটার ওপর একটা রাখা প্লেটের স্তূপ—সবার শেষে যে প্লেটটি ওপরে রাখা হয়, খাওয়ার সময় সেটিই সবার আগে নেওয়া হয়।

> **অন্যান্য অপশনের কাজ:**
> * **First In Last Out (FILO):** এটিও স্ট্যাকের আরেকটি নাম, তবে LIFO-ই প্রধান প্রচলিত নাম।
> * **Last In Last Out (LILO):** এটি আসলে **FIFO (Queue)**-এর সমার্থক।
> * **First In First Out (FIFO):** এটি **Queue**-এর নীতি।

---

<span style="color: #1D4ED8;">**Q23. In a shop customer are provided the service as a first come first serve policy. But some special customer can be served at any time based on their importance. Which data structure must fit with the scenario?**</span> *[1. AP’2021 - Combined Bank]*
* A. Stack
* B. Queue
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Priority Queue**</span>
* D. Deque

> **ব্যাখ্যা:** সাধারণ দোকানে আগে আসলে আগে পাবেন নীতিতে **Queue** চলে, কিন্তু যখন গুরুত্ব বা অগ্রাধিকার (**Importance / Priority**) অনুযায়ী বিশেষ ক্রেতাকে আগে সেবা দেওয়ার প্রশ্ন আসে, তখন **Priority Queue** ব্যবহার করতে হয়। Priority Queue সাধারণত **Heap** ডেটা স্ট্রাকচার দিয়ে তৈরি করা হয়।  
> **উদাহরণ:** হাসপাতালের ইমার্জেন্সি বিভাগে রোগী সিরিয়াল অনুযায়ী দেখলেও কোনো মুমূর্ষু রোগী আসলে তাকে সবার আগে চিকিৎসা দেওয়া হয়—এটাই Priority Queue।

> **অন্যান্য অপশনের কাজ:**
> * **Stack:** এতে সবার শেষে আসা ব্যক্তি সবার আগে সেবা পায় (LIFO), যা এখানে প্রযোজ্য নয়।
> * **Queue:** সাধারণ সারিতে সবাই সমান অগ্রাধিকার পায়, বিশেষ গুরুত্ব দেওয়া যায় না।
> * **Deque (Double-Ended Queue):** এর দুই প্রান্ত থেকেই ডেটা যোগ বা বাদ দেওয়া যায়, কিন্তু গুরুত্ব (Priority) অনুযায়ী সাজানো থাকে না।

---

<span style="color: #1D4ED8;">**Q24. Suppose you want to insert n elements into an empty linked list while maintaining the sorted order. What is the worst case time?**</span> *[1. AP’2021 - Combined Bank & 23. AME(IT) - Sonali, Janata & RAKUB - 2020]*
* A. O(n)
* B. O(n logn)
* C. O(1)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. $O(n^2)$**</span>

> **ব্যাখ্যা:** খালি লিংকড লিস্টে সাজানো ক্রম বজায় রেখে $n$টি উপাদান ঢোকাতে গেলে সবচেয়ে খারাপ ক্ষেত্রে (যেমন ইনপুটগুলো যদি ছোট থেকে বড় ক্রমে আসে) প্রতিবার নতুন নোডটিকে একদম শেষে বসাতে পুরো লিস্ট অতিক্রম করতে হবে। ফলে $1 + 2 + 3 + \dots + (n-1) = \frac{n(n-1)}{2}$ ধাপ লাগবে, যার Big-O হলো **$O(n^2)$**।  
> **উদাহরণ:** রোল নম্বর অনুযায়ী খাতায় নাম তুলতে গিয়ে প্রতিবার বড় রোল এলে একদম শেষ পাতা পর্যন্ত গিয়ে নাম লিখতে হলে কাজটি $O(n^2)$ সময়ে পৌঁছাবে।

> **অন্যান্য অপশনের কাজ:**
> * **O(n):** এটি মাত্র ১টি উপাদান খুঁজে বের করার সময়, $n$টি উপাদান সাজিয়ে বসানোর নয়।
> * **O(n log n):** অ্যারে বা লিংকড লিস্টে সব ডেটা নেওয়ার পর **Merge Sort** করলে এই সময় লাগে।
> * **O(1):** এটি কেবল একটি জানা অবস্থানে নোড যোগ করার সময়।

---

<span style="color: #1D4ED8;">**Q25. Which of the following operations is not O(1) for an array of sorted data. You may assume that array elements are distinct.**</span> *[1. AP’2021 - Combined Bank]*
* A. Find the largest element
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Delete an element**</span>
* C. Find the smallest element
* D. All of the above

> **ব্যাখ্যা:** একটি **Sorted Array** (ধরি ছোট থেকে বড়)-এ:
> * সবচেয়ে ছোট উপাদান থাকে `arr[0]` ইন্ডেক্সে $\to O(1)$।
> * সবচেয়ে বড় উপাদান থাকে `arr[n-1]` ইন্ডেক্সে $\to O(1)$।
> * কিন্তু মাঝখান থেকে কোনো একটি উপাদান **Delete (মুছে)** দিলে ফাঁকা জায়গা পূরণ করতে পরের সব উপাদানকে এক ঘর করে বামে সরাতে (**Shift**) হয়। এর জন্য $O(n)$ সময় লাগে, $O(1)$ নয়।  
> **উদাহরণ:** ক্লাসের বেঞ্চে ১০ জন ছাত্র গায়ে গায়ে বসে থাকলে প্রথম বা শেষ জনকে চেনা ১ সেকেন্ডের কাজ; কিন্তু ২য় জন উঠে গেলে বাকি ৮ জনকে ১ ঘর করে সরে বসতে সময় বেশি লাগে।

> **অন্যান্য অপশনের কাজ:**
> * **Find the largest element:** সাজানো অ্যারের শেষ ইন্ডেক্স পড়লেই পাওয়া যায়, তাই $O(1)$।
> * **Find the smallest element:** সাজানো অ্যারের প্রথম ইন্ডেক্স পড়লেই পাওয়া যায়, তাই $O(1)$।
> * **All of the above:** যেহেতু A ও C উভয়ই $O(1)$, তাই এটি সঠিক নয়।

---

<span style="color: #1D4ED8;">**Q26. What does the following function do for a given linked list with first node as head?**</span> *[1. AP’2021 - Combined Bank]*
```c
void fun1(struct node* head) {
    if (head == NULL) return;
    fun1(head->next);
    printf("%d ", head->data);
}
```
* A. Prints all nodes of linked lists.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Prints all nodes of linked lists in reverse order.**</span>
* C. Print alternate nodes of linked lists.
* D. Print alternate nodes in reverse order.

> **ব্যাখ্যা:** কোডটি **Recursion** ব্যবহার করেছে। এখানে `printf` করার আগেই `fun1(head->next)` কল করা হয়েছে। ফলে প্রিন্ট হওয়ার কাজটি **Call Stack**-এ জমা থাকতে থাকতে লিস্টের শেষ নোডে (`NULL`) পৌঁছায়।
> **ধাপে ধাপে ট্রেস:** লিস্ট যদি `10 -> 20 -> 30 -> NULL` হয়:
> ১. `fun1(10)` কল করে `fun1(20)` (প্রিন্ট বাকি)।
> ২. `fun1(20)` কল করে `fun1(30)` (প্রিন্ট বাকি)।
> ৩. `fun1(30)` কল করে `fun1(NULL)` $\to$ ফিরে আসে এবং প্রিন্ট করে `30`।
> ৪. এরপর `fun1(20)` প্রিন্ট করে `20`, তারপর `fun1(10)` প্রিন্ট করে `10`।
> আউটপুট: `30 20 10` — অর্থাৎ পুরো লিংকড লিস্ট **Reverse Order (উল্টো ক্রমে)** প্রিন্ট করে।  
> **উদাহরণ:** একজন লোক সিঁড়ি দিয়ে ওপরে ওঠার সময় প্রতিটি ধাপে একটা নাম মনে রেখে সবার ওপরে উঠে নেমে আসার সময় নামগুলো বললে তা উল্টো ক্রমে শোনা যাবে।

> **অন্যান্য অপশনের কাজ:**
> * **Prints all nodes (সোজা ক্রমে):** `printf` লাইনটি যদি `fun1(head->next)`-এর **আগে** লেখা থাকত, তবে সোজা ক্রমে প্রিন্ট করত।
> * **Alternate nodes:** এক ঘর বাদ দিয়ে প্রিন্ট করতে হলে `head->next->next` কল করতে হতো।

---

<span style="color: #1D4ED8;">**Q27. Which one are the characteristics of Stack ADT?**</span> *[18. ADS - Sonali Bank - November’2020 & 22. AE(IT) - Sonali, Janata & RAKUB - 2020]*
* A. Sequential Index
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Last In First Out**</span>
* C. First In First Out
* D. Key Indexing

> **ব্যাখ্যা:** **Stack ADT (Abstract Data Type)**-এর প্রধান বৈশিষ্ট্য হলো এটি **LIFO (Last In First Out)** নীতি মেনে চলে—অর্থাৎ শুধুমাত্র এক প্রান্ত (**Top**) দিয়েই ডেটা যোগ (`push`) ও অপসারণ (`pop`) করা যায়।  
> **উদাহরণ:** একদিকের মুখ বন্ধ থাকা কাঁচের জারে বিস্কুট রাখলে সবার শেষের বিস্কুটটিই সবার আগে হাতে আসে।

> **অন্যান্য অপশনের কাজ:**
> * **Sequential Index:** এটি **Array**-এর বৈশিষ্ট্য (যেখানে `0, 1, 2...` ইন্ডেক্স থাকে)।
> * **First In First Out (FIFO):** এটি **Queue ADT**-এর বৈশিষ্ট্য।
> * **Key Indexing:** এটি **Hash Table** বা **Dictionary**-এর বৈশিষ্ট্য।

---

<span style="color: #1D4ED8;">**Q28. Suppose you are implementing a Queue of size N using a non-circular linked list having a front and a rare pointer as shown in the figure. The enqueue operation inserts a new node at the front and the dequeue operation deletes a node from the rare. Which one of the following is the time complexity of the most efficient implementation of the enqueue and dequeue operations, respectively on this data structure?**</span> *[21. AE(IT) - Sonali, Janata & RAKUB - 2020]*
* A. O(1) , O(1)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. O(1) , O(n)**</span>
* C. O(n) , O(1)
* D. O(n) , O(n)

> **ব্যাখ্যা:** এখানে **Non-circular Singly Linked List**-এ `front` থেকে `rear` (প্রশ্নে rare লেখা) দিকে পয়েন্টারগুলো যুক্ত থাকে:
> * **Enqueue (front-এ যোগ করা):** `front` পয়েন্টার সরাসরি থাকায় নতুন নোডের `next`-কে `front`-এ যুক্ত করে `front` আপডেট করতে $O(1)$ সময় লাগে।
> * **Dequeue (rear থেকে বাদ দেওয়া):** `rear` নোডটি মুছে ফেলতে হলে তার ঠিক **আগের নোডটির** `next` পয়েন্টারকে `NULL` করতে হবে। কিন্তু Singly Linked List-এ পেছনে যাওয়ার পয়েন্টার না থাকায় `front` থেকে ট্রাভার্স করে `rear`-এর আগের নোডটি খুঁজতে $O(n)$ সময় লাগে।
> তাই উত্তর যথাক্রমে **$O(1), O(n)$**।  
> **উদাহরণ:** একমুখী রাস্তায় গাড়ির লাইনের সামনের গাড়ির পেছনে নতুন গাড়ি $O(1)$ সময়ে দাঁড়াতে পারে, কিন্তু শেষ গাড়িটি বের করলে তার আগের গাড়িটিকে খুঁজে পেতে লাইনের শুরু থেকে হেঁটে আসতে $O(n)$ সময় লাগে।

> **অন্যান্য অপশনের কাজ:**
> * **O(1), O(1):** এটি সম্ভব হতো যদি `rear`-এ enqueue ও `front`-এ dequeue করা হতো, অথবা **Doubly Linked List** ব্যবহার করা হতো।
> * **O(n), O(1) এবং O(n), O(n):** `front`-এ ইনসার্ট করতে কখনোই $O(n)$ লাগে না।

---

<span style="color: #1D4ED8;">**Q29. What is the postfix expression of the string, `a+(b-c)*d`**</span> *[22. AE(IT) - Sonali, Janata & RAKUB - 2020]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. `abc-d*+`**</span>
* B. `abcd*+`
* C. `ad*bc-`
* D. `abc-d+*`

> **ব্যাখ্যা:** **Postfix (Reverse Polish Notation)**-এ অপারেটর অপারেন্ডের পরে বসে (`Operand1 Operand2 Operator`)।
> **ধাপে ধাপে রূপান্তর:**
> ১. মূল রাশি: `a + (b - c) * d`
> ২. প্রথমে বন্ধনীর ভেতর `(b - c)` কে Postfix করি $\to$ `bc-`। রাশি দাঁড়াল: `a + (bc-) * d`
> ৩. এরপর `*`-এর অগ্রাধিকার `+`-এর চেয়ে বেশি, তাই `(bc-) * d` কে Postfix করি $\to$ `bc-d*`।
> ৪. সবশেষে `a + (bc-d*)` কে Postfix করলে `+` শেষে যায়: **`abc-d*+`**।  
> **উদাহরণ:** প্রোগ্রামিং কম্পাইলার যেকোনো গাণিতিক সূত্রকে সহজে স্ট্যাক দিয়ে হিসাব করার জন্য আগে Postfix-এ বদলে নেয়।

> **অন্যান্য অপশনের কাজ:**
> * **`abcd*+`:** এতে বিয়োগ চিহ্ন (`-`) হারিয়ে গেছে, তাই ভুল।
> * **`ad*bc-` ও `abc-d+*`:** অপারেটরগুলোর অগ্রাধিকার ভুলভাবে বসানো হয়েছে।

---

<span style="color: #1D4ED8;">**Q30. What will be the state of stack after executing following operation? `push(1), push(2), pop(), push(4), push(5), pop()`**</span> *[23. AME(IT) - Sonali, Janata & RAKUB - 2020]*
* A. 2, 5
* B. 2, 4
* C. 4, 5
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 1, 4**</span>

> **ব্যাখ্যা:** স্ট্যাক **LIFO (Last In First Out)** নিয়মে কাজ করে; `push(x)` মানে ওপরে রাখা এবং `pop()` মানে ওপর থেকে সরানো।
> **ধাপে ধাপে ট্রেস:**
> ১. `push(1)` $\to$ Stack: `[1]`
> ২. `push(2)` $\to$ Stack: `[1, 2]`
> ৩. `pop()` $\to$ `2` বাদ যায়, Stack: `[1]`
> ৪. `push(4)` $\to$ Stack: `[1, 4]`
> ৫. `push(5)` $\to$ Stack: `[1, 4, 5]`
> ৬. `pop()` $\to$ `5` বাদ যায়, Stack: **`[1, 4]`**।  
> **উদাহরণ:** একটি ঝুড়িতে ১ ও ২ নম্বর বল রেখে ২ নম্বর তুলে নিলে ১ থাকে; এরপর ৪ ও ৫ রেখে ৫ তুলে নিলে ঝুড়িতে থাকে ১ ও ৪।

> **অন্যান্য অপশনের কাজ:**
> * **2, 5:** এটি মূলত যে দুটি সংখ্যা `pop()` হয়ে বের হয়ে গেছে তাদের তালিকা।
> * **2, 4 এবং 4, 5:** ভুল ক্রমে পপ করলে পাওয়া যায়।

---

<span style="color: #1D4ED8;">**Q31. What is the time complexity to count the number of elements in the linked list?**</span> *[Exam #5]*
* A. O(1)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. O(n)**</span>
* C. O(logn)
* D. O(nlogn)

> **ব্যাখ্যা:** একটি সাধারণ **Linked List**-এ মোট কয়টি উপাদান আছে তা আলাদা কোনো ভেরিয়েবলে সংরক্ষিত না থাকলে, শুরু (`head`) থেকে শেষ (`NULL`) পর্যন্ত প্রতিটি নোড এক এক করে গুনে আসতে হয়। মোট $n$টি নোড পার হতে হয় বলে এর Time Complexity হলো **$O(n)$**।  
> **উদাহরণ:** একটি শেকলে কয়টি আংটা আছে তা জানতে হলে প্রথম আংটা থেকে শেষ আংটা পর্যন্ত সবগুলোই হাত দিয়ে গুনতে হবে।

> **অন্যান্য অপশনের কাজ:**
> * **O(1):** কেবল অ্যারে (যার `length` জানা থাকে) বা `size` ভেরিয়েবল মেইনটেইন করা লিস্টের ক্ষেত্রে $O(1)$ হয়।
> * **O(log n) ও O(n log n):** লিংকড লিস্টের নোড গুনতে কোনো ভাগ বা সর্টিং লাগে না, তাই এগুলো প্রযোজ্য নয়।

---

<span style="color: #1D4ED8;">**Q32. Pushing an element into stack already having five elements and stack size of 5. Result in**</span> *[Exam #5]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Overflow**</span>
* B. Crash
* C. Underflow
* D. User flow

> **ব্যাখ্যা:** একটি ফিক্সড-সাইজ (যেমন Array দিয়ে তৈরি) স্ট্যাকের ধারণক্ষমতা যদি ৫ হয় এবং তাতে ইতিমধ্যেই ৫টি উপাদান থাকে, তবে সেটি সম্পূর্ণ পূর্ণ। এর মধ্যে নতুন কোনো উপাদান (`push`) ঢোকানোর চেষ্টা করলে জায়গা না থাকার যে ত্রুটি ঘটে, তাকে **Stack Overflow** বলে।  
> **উদাহরণ:** ৫ লিটারের একটি বালতি কানায় কানায় ভরা থাকলে আরও পানি ঢাললে তা উপচে পড়ে—এটাই Overflow।

> **অন্যান্য অপশনের কাজ:**
> * **Crash:** প্রোগ্রাম হ্যান্ডেল না করলে ক্র্যাশ হতে পারে, কিন্তু ডাটাস্ট্রাকচারের পরিভাষায় অবস্থাটির নাম Overflow।
> * **Underflow:** সম্পূর্ণ **খালি (Empty)** স্ট্যাক থেকে `pop()` করার চেষ্টা করলে **Stack Underflow** হয়।
> * **User flow:** এটি UI/UX ডিজাইনের পরিভাষা, স্ট্যাকের নয়।

---

<span style="color: #1D4ED8;">**Q33. The smallest element of an array's index is called its ---**</span> *[30. Investment Corporation of Bangladesh — (AP) Preliminary Exam-2017]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Lower Bound**</span>
* B. Upper Bound
* C. Range
* D. Extraction

> **ব্যাখ্যা:** অ্যারের ইন্ডেক্সের সর্বনিম্ন মানকে **Lower Bound** এবং সর্বোচ্চ মানকে **Upper Bound** বলে। C, Java বা Python-এর মতো ভাষায় অ্যারের Lower Bound হলো `0`।  
> **উদাহরণ:** একটি অ্যারের ইন্ডেক্স যদি `0` থেকে `9` পর্যন্ত হয়, তবে তার Lower Bound হলো `0` এবং Upper Bound হলো `9`।

> **অন্যান্য অপশনের কাজ:**
> * **Upper Bound:** অ্যারের সর্বোচ্চ ইন্ডেক্সকে Upper Bound বলে।
> * **Range:** Lower Bound থেকে Upper Bound পর্যন্ত পুরো সীমা বা মোট উপাদানের সংখ্যা।
> * **Extraction:** অ্যারে বা ডেটাবেজ থেকে ডেটা তুলে আনার প্রক্রিয়া।

---

<span style="color: #1D4ED8;">**Q34. The data structure required to evaluate a postfix expression is --**</span> *[30. Investment Corporation of Bangladesh — (AP) Preliminary Exam-2017]*
* A. Queue
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Stack**</span>
* C. Array
* D. linked-list

> **ব্যাখ্যা:** **Postfix Expression** (যেমন `5 3 +`) মূল্যায়ন করার সময় অপারেন্ডগুলো (`5`, `3`) পরপর জমা রাখতে হয় এবং অপারেটর (`+`) আসা মাত্রই সর্বশেষ রাখা দুটি অপারেন্ড নিয়ে কাজ করতে হয়। এই **LIFO** আচরণের জন্য **Stack** অপরিহার্য।  
> **উদাহরণ:** কম্পিউটারের ALU (Arithmetic Logic Unit) বা ক্যালকুলেটর এভাবেই Postfix সমীকরণ হিসাব করে।

> **অন্যান্য অপশনের কাজ:**
> * **Queue:** এটি **BFS (Breadth-First Search)** বা শিডিউলিংয়ে লাগে, Postfix হিসাব করতে নয়।
> * **Array ও Linked-list:** এগুলো দিয়ে Stack তৈরি করা যায়, কিন্তু মূল অ্যালগরিদমিক ডেটা স্ট্রাকচার হলো **Stack**।

---

<span style="color: #1D4ED8;">**Q35. Linked list can be implemented by using?**</span> *[30. Investment Corporation of Bangladesh — (AP) Preliminary Exam-2017]*
* A. Array
* B. Pointers
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. both a and b**</span>
* D. None of the above

> **ব্যাখ্যা:** **Linked List** দুইভাবেই বাস্তবায়ন (Implement) করা যায়:
> ১. **Pointers (Dynamic):** C/C++-এ স্ট্রাকচার ও পয়েন্টার দিয়ে ডায়নামিক মেমোরি অ্যালোকেশন (`malloc`/`new`) ব্যবহার করে।
> ২. **Array (Static/Cursor-based):** যেসব পুরনো ভাষায় পয়েন্টার নেই (যেমন FORTRAN) বা মেমোরি সীমাবদ্ধ, সেখানে দুটি অ্যারে (একটিতে `data`, অন্যটিতে পরের উপাদানের `index`) ব্যবহার করেও লিংকড লিস্ট তৈরি করা যায়।  
> **উদাহরণ:** পয়েন্টার না থাকলেও কাগজের খাতায় প্রতিটি লাইনের পাশে "পরবর্তী লাইন নম্বর" লিখে রাখলে সেটি অ্যারে-ভিত্তিক লিংকড লিস্টের মতো কাজ করে।

> **অন্যান্য অপশনের কাজ:**
> * **Array এবং Pointers (আলাদাভাবে):** উভয় মাধ্যমেই তৈরি করা যায় বলে একক অপশন দুটি অসম্পূর্ণ, সঠিক উত্তর **both a and b**।

---

<span style="color: #1D4ED8;">**Q36. Which is correct for stack?**</span> *[33. Bangladesh Bank — (AP) Preliminary Exam - 2016]*
* A. FIFO
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. LIFO**</span>
* C. Both
* D. None

> **ব্যাখ্যা:** **Stack** সবসময় **LIFO (Last In First Out)** নীতি মেনে চলে—সবার শেষে প্রবেশ করা উপাদানটিই সবার আগে বের হয়।  
> **উদাহরণ:** বইয়ের স্তূপের ওপর নতুন বই রাখলে সবার ওপরের অর্থাৎ শেষ বইটিই সবার আগে হাতে নেওয়া হয়।

> **অন্যান্য অপশনের কাজ:**
> * **FIFO (First In First Out):** এটি **Queue**-এর বৈশিষ্ট্য।
> * **Both / None:** একটি স্ট্যাক একইসাথে LIFO ও FIFO হতে পারে না।

---

<span style="color: #1D4ED8;">**Q37. Find the correct arranged data after stack operation `push(1), push(2), pop, push(1), push(2), pop, pop, pop, pop, push(2)`**</span> *[33. Bangladesh Bank — (AP) Preliminary Exam - 2016]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 2 2 1 1 2**</span>
* B. 2 2 1 2 1
* C. 2 2 2 2 1
* D. 2 2 2 1 2

> **ব্যাখ্যা:** এখানে স্ট্যাক থেকে বের হওয়া (**Popped**) উপাদানগুলোর ক্রম ও সবশেষে থাকা উপাদানটি সাজিয়ে উত্তর নির্ণয় করা হয়েছে:
> **ধাপে ধাপে ট্রেস:**
> ১. `push(1)` $\to$ `[1]`
> ২. `push(2)` $\to$ `[1, 2]`
> ৩. `pop()` $\to$ বের হলো **`2`** (Stack: `[1]`)
> ৪. `push(1)` $\to$ `[1, 1]`
> ৫. `push(2)` $\to$ `[1, 1, 2]`
> ৬. `pop()` $\to$ বের হলো **`2`** (Stack: `[1, 1]`)
> ৭. `pop()` $\to$ বের হলো **`1`** (Stack: `[1]`)
> ৮. `pop()` $\to$ বের হলো **`1`** (Stack: `[]`)
> ৯. `pop()` $\to$ স্ট্যাক খালি (Underflow, কিছু বের হয়নি)
> ১০. `push(2)` $\to$ স্ট্যাকে আছে **`2`**
> সুতরাং, প্রদর্শিত ক্রমটি হলো: **`2 2 1 1 2`**।  
> **উদাহরণ:** এটি ব্যাংকের ডেটা এন্ট্রি অপারেটর বা সিস্টেম লগের মতো কাজ করে, যেখানে প্রতিবার বের করা আইটেম ও সর্বশেষ আইটেম রেকর্ড হয়।

> **অন্যান্য অপশনের কাজ:**
> * **B, C, D:** `pop` অপারেশনের LIFO ক্রম সঠিকভাবে অনুসরণ না করলে এমন ভুল বিন্যাস আসে।

---

<span style="color: #1D4ED8;">**Q38. Stack operations are --**</span> *[33. Bangladesh Bank — (AP) Preliminary Exam - 2016]*
* A. delete, insertion
* B. insertion, delete
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. push, pop**</span>
* D. pop, push

> **ব্যাখ্যা:** Stack-এর দুটি মৌলিক অপারেশনের প্রমিত নাম হলো **`push`** (স্ট্যাকের ওপরে নতুন উপাদান যোগ করা) এবং **`pop`** (স্ট্যাকের ওপর থেকে উপাদান সরানো)। সাধারণত আগে যোগ করে তারপর সরানো হয় বলে **push, pop** ক্রমটিই সঠিক।  
> **উদাহরণ:** এটিএম বুথে টাকার বান্ডিল ভেতরে ঢোকানো (Push) এবং ওপর থেকে নোট বের করা (Pop)।

> **অন্যান্য অপশনের কাজ:**
> * **delete, insertion / insertion, delete:** এগুলো অ্যারে বা লিংকড লিস্টের সাধারণ অপারেশনের নাম; স্ট্যাকের জন্য নির্দিষ্ট নাম `push` ও `pop` (এবং Queue-এর জন্য `enqueue` ও `dequeue`)।
> * **pop, push:** খালি স্ট্যাকে আগে `pop` করা যায় না, আগে `push` করে তারপর `pop` করতে হয়।

---

## Part 3: Trees, BST, AVL, Heap, Traversals & Huffman Coding (22)

<span style="color: #1D4ED8;">**Q39. Which data structure is most suitable for representing a hierarchical file system?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>]*
* A. Stack
* B. Queue
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Tree**</span>
* D. Hash table

> **ব্যাখ্যা:** **Tree** হলো একটি অরৈখিক (Non-linear) হায়ারার্কিক্যাল ডেটা স্ট্রাকচার, যেখানে একটি মূল **Root** নোড থাকে এবং তার নিচে শাখা-প্রশাখার মতো **Child** নোড থাকে। কম্পিউটারের ফাইল সিস্টেমে একটি মেইন ফোল্ডার (Root) থাকে এবং তার ভেতরে সাব-ফোল্ডার ও ফাইল থাকে—যা হুবহু একটি Tree-এর মতো। **উদাহরণ:** আপনার পিসির `C:\` ড্রাইভ হলো Root, তার ভেতরের `Users` ও `Program Files` হলো Child ফোল্ডার, আর তাদের ভেতরের ফাইলগুলো হলো Leaf নোড।

> **অন্যান্য অপশনের কাজ:**
> * **Stack:** এটি LIFO (Last-In, First-Out) নীতিতে কাজ করে—অর্থাৎ সবার শেষে ঢোকা ডেটা সবার আগে বের হয় (যেমন প্লেটের স্তূপ বা Undo বাটন)।
> * **Queue:** এটি FIFO (First-In, First-Out) নীতিতে কাজ করে—সবার আগে ঢোকা ডেটা সবার আগে বের হয় (যেমন ব্যাংকের কাউন্টারের লাইন)।
> * **Hash Table:** Key-Value জোড়ায় খুব দ্রুত $O(1)$ সময়ে ডেটা খুঁজতে ব্যবহৃত হয়, কিন্তু এতে ফোল্ডারের মতো ধাপে ধাপে (hierarchical) সম্পর্ক দেখানো যায় না।

---

<span style="color: #1D4ED8;">**Q40. Keys 8, 3, 10, 1, 6, 14 are inserted in this order into an initially empty BST. The preorder traversal is:**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>]*
* A. 1, 3, 6, 8, 10, 14
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 8, 3, 1, 6, 10, 14**</span>
* C. 1, 6, 3, 14, 10, 8
* D. 8, 3, 10, 1, 6, 14

> **ব্যাখ্যা:** **BST (Binary Search Tree)**-এ প্রতিটি নোডের চেয়ে ছোট মান বাম পাশে (Left) এবং বড় মান ডান পাশে (Right) বসে। ধাপে ধাপে ট্রি তৈরি করলে:
> ১. Root = `8`
> ২. `3 < 8` → `8`-এর বামে `3`
> ৩. `10 > 8` → `8`-এর ডানে `10`
> ৪. `1 < 8` ও `1 < 3` → `3`-এর বামে `1`
> ৫. `6 < 8` ও `6 > 3` → `3`-এর ডানে `6`
> ৬. `14 > 8` ও `14 > 10` → `10`-এর ডানে `14`
> এখন **Preorder Traversal (Root → Left → Right)** করলে পাওয়া যায়: `8 → (3 → 1 → 6) → (10 → 14)` = **8, 3, 1, 6, 10, 14**। **উদাহরণ:** ব্যাংকের কাস্টমার আইডি দ্রুত সার্চ করার জন্য BST-তে সাজিয়ে রাখা হয়, আর পুরো ট্রি কপি বা সেভ করতে Preorder ব্যবহার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **1, 3, 6, 8, 10, 14:** এটি ওই BST-এর **Inorder Traversal** (Left → Root → Right), যা সবসময় ছোট থেকে বড় ক্রমে আসে।
> * **1, 6, 3, 14, 10, 8:** এটি ওই BST-এর **Postorder Traversal** (Left → Right → Root)।
> * **8, 3, 10, 1, 6, 14:** এটি ওই BST-এর **Level-order Traversal** (BFS — Breadth-First Search), অর্থাৎ ওপর থেকে নিচে প্রতিটি লেভেল ধরে যাওয়া।

---

<span style="color: #1D4ED8;">**Q41. Which data structure is most suitable for implementing a priority queue efficiently? / What is the best way to implement priority queue?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span> & 10. Bangladesh Bank AD (ICT) - February’2025]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Heap (Heap Tree)**</span>
* B. Stack
* C. Ordinary array only
* D. Linked list only

> **ব্যাখ্যা:** **Priority Queue**-তে প্রতিটি উপাদানের সাথে একটি অগ্রাধিকার (Priority) যুক্ত থাকে এবং সবচেয়ে বেশি বা কম Priority-যুক্ত উপাদান সবার আগে বের হয়। **Heap** (বিশেষত Binary Heap) ব্যবহার করলে নতুন উপাদান যোগ (Insert) এবং সর্বোচ্চ/সর্বনিম্ন উপাদান বের (Extract-Max/Min) উভয়ই মাত্র $O(\log n)$ সময়ে করা যায়, এবং সবচেয়ে গুরুত্বপূর্ণ উপাদানটি $O(1)$ সময়ে দেখা যায়। **উদাহরণ:** হাসপাতালের ইমার্জেন্সি বিভাগে বা ব্যাংকের VIP সার্ভিস ও CPU Task Scheduling-এ গুরুতর কাজ আগে করার জন্য Heap-ভিত্তিক Priority Queue ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Stack:** এটি কেবল LIFO (Last-In, First-Out) নিয়ম মানে, Priority দেখে না।
> * **Ordinary array only:** Unsorted অ্যারেতে সর্বাধিক গুরুত্বের ডেটা খুঁজতে $O(n)$ লাগে, আর Sorted অ্যারেতে নতুন ডেটা সঠিক জায়গায় বসাতে $O(n)$ লাগে।
> * **Linked list only:** এখানেও ইনসার্ট বা ডিলিটের যেকোনো একটিতে $O(n)$ সময় লাগে, যা Heap-এর $O(\log n)$-এর চেয়ে ধীর।

---

<span style="color: #1D4ED8;">**Q42. Which traversal of a Binary Search Tree (BST) visits keys/nodes in ascending order (sorted list)?**</span> *[2. ANE/ANSE-25109 (BSCS)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">16.10.2026</span>, 3. Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">27.07.2026</span> & 21. AE(IT)- Sonali, Janata & RAKUB- 2020]*
* A. Preorder Traversal
* B. Postorder Traversal
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Inorder Traversal**</span>
* D. Level-order (BFS) Traversal

> **ব্যাখ্যা:** **BST (Binary Search Tree)**-এর নিয়ম হলো বাম সাব-ট্রির সব মান Root-এর চেয়ে ছোট এবং ডান সাব-ট্রির সব মান Root-এর চেয়ে বড়। আর **Inorder Traversal** মানেই হলো **Left → Root → Right**। ফলে প্রথমে সবচেয়ে ছোট মানগুলো (Left), তারপর মাঝের মান (Root), এবং শেষে বড় মানগুলো (Right) ভিজিট হয়—যা স্বয়ংক্রিয়ভাবে **Ascending Order (ছোট থেকে বড়)** তালিকা দেয়। **উদাহরণ:** ব্যাংকের লেনদেনের অ্যামাউন্ট BST-তে রাখলে Inorder Traversal করেই পুরো হিসাব ছোট থেকে বড় ক্রমে প্রিন্ট করা যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Preorder Traversal:** **Root → Left → Right** ক্রমে যায়; এটি মূলত ট্রি ক্লোন বা কপি করতে ব্যবহৃত হয়।
> * **Postorder Traversal:** **Left → Right → Root** ক্রমে যায়; এটি মূলত ট্রি মেমোরি থেকে ডিলিট করতে বা Postfix এক্সপ্রেশন পেতে ব্যবহৃত হয়।
> * **Level-order (BFS) Traversal:** BFS (Breadth-First Search) ব্যবহার করে ওপর থেকে নিচে লেভেল অনুযায়ী ভিজিট করে, যা সর্টেড তালিকা দেয় না।

---

<span style="color: #1D4ED8;">**Q43. For a n-element min-Heap:**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. The smallest element can be found anywhere in the heap
* B. It is a type of binary search tree
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Accessing an arbitrary element is an O(n) operation**</span>
* D. The largest element is always at the root

> **ব্যাখ্যা:** **Min-Heap** হলো একটি Complete Binary Tree, যেখানে প্রতিটি Parent নোড তার Child নোডগুলোর চেয়ে ছোট বা সমান হয়—তাই **সবচেয়ে ছোট মানটি সবসময় Root-এ থাকে**। কিন্তু এতে বাম ও ডান সন্তানের মধ্যে কোনো ছোট-বড় ক্রম (ordering) থাকে না। ফলে Root বাদে অন্য যেকোনো নির্দিষ্ট (arbitrary) মান খুঁজতে গেলে পুরো হিপের প্রায় সব উপাদান চেক করতে হতে পারে, যার টাইম কমপ্লেক্সিটি **$O(n)$**। **উদাহরণ:** একটি প্রতিষ্ঠানের সবচেয়ে কম বয়সী কর্মী কে তা সবার ওপরে (Root) লেখা আছে, কিন্তু নির্দিষ্ট কোনো আইডি খুঁজতে হলে সবার নাম দেখতে হবে।

> **অন্যান্য অপশনের কাজ:**
> * **The smallest element can be found anywhere in the heap:** ভুল; Min-Heap-এ সবচেয়ে ছোট উপাদানটি সবসময় **Root (Index 0)**-এ থাকে।
> * **It is a type of binary search tree:** ভুল; BST (Binary Search Tree)-তে Left < Root < Right হয়, কিন্তু Heap-এ শুধু Parent ≤ Children হয়।
> * **The largest element is always at the root:** এটি **Max-Heap**-এর বৈশিষ্ট্য, Min-Heap-এর নয়।

---

<span style="color: #1D4ED8;">**Q44. In Huffman coding, the algorithm repeatedly picks two nodes and merges those. These two nodes are:**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. with the highest frequency
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. with the lowest frequency**</span>
* C. one highest and one lowest frequency
* D. picked arbitrarily

> **ব্যাখ্যা:** **Huffman Coding** হলো একটি Greedy ডেটা কম্প্রেশন (Lossless Compression) অ্যালগরিদম। এটি শুরুতে সবচেয়ে **কম ফ্রিকোয়েন্সি (Lowest Frequency)** যুক্ত দুটি নোড বেছে নিয়ে তাদের যোগ করে একটি নতুন প্যারেন্ট নোড বানায়। এভাবে কম ব্যবহৃত অক্ষরগুলো ট্রির নিচে চলে যায় (বড় বিট কোড পায়) এবং বেশি ব্যবহৃত অক্ষরগুলো ট্রির ওপরে থাকে (ছোট বিট কোড পায়), ফলে ফাইলের সাইজ কমে যায়। **উদাহরণ:** কোনো টেক্সটে `A` যদি ১০০ বার আর `Z` মাত্র ২ বার থাকে, তবে `Z`-এর মতো কম ফ্রিকোয়েন্সির অক্ষরগুলো আগে মার্জ করে ট্রির নিচে পাঠানো হয়।

> **অন্যান্য অপশনের কাজ:**
> * **with the highest frequency:** সবচেয়ে বেশি ফ্রিকোয়েন্সি আগে মার্জ করলে বেশি ব্যবহৃত অক্ষরগুলো বড় কোড পেত, ফলে কম্প্রেশন হতো না।
> * **one highest and one lowest / picked arbitrarily:** এতে অপটিমাল Prefix-Free কোড তৈরি হয় না।

---

<span style="color: #1D4ED8;">**Q45. In an array-based implementation of a complete binary tree, what is the index of the left child of a node at index i (assuming zero-based indexing)?**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. $2i$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. $2i+1$**</span>
* C. $i+1$
* D. $i-1$

> **ব্যাখ্যা:** **0-based indexing** (যেখানে Root থাকে `index 0`-তে)-এ কোনো Complete Binary Tree-কে অ্যারেতে রাখলে `i` তম ইনডেক্সের নোডের:
> * **Left Child:** $2i + 1$
> * **Right Child:** $2i + 2$
> * **Parent:** $\lfloor (i - 1) / 2 \rfloor$
> **উদাহরণ:** Root-এর ইনডেক্স $i = 0$ হলে তার Left Child হবে $2(0) + 1 = 1$ এবং Right Child হবে $2(0) + 2 = 2$। আবার `index 1`-এর Left Child হবে $2(1) + 1 = 3$।

> **অন্যান্য অপশনের কাজ:**
> * **$2i$:** এটি **1-based indexing** (Root = `index 1`)-এর ক্ষেত্রে Left Child-এর সূত্র।
> * **$i+1$ ও $i-1$:** এগুলো সাধারণ অ্যারের পাশের উপাদান বোঝায়, ট্রির চাইল্ড নয়।

---

<span style="color: #1D4ED8;">**Q46. Which of the following represents the post-order traversal of a binary tree?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. 2, 3, 4, 7, 8, 10, 13, 15, 18
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 2, 4, 8, 7, 3, 15, 18, 13, 10**</span>
* C. 10, 3, 2, 7, 4, 8, 13, 18, 15
* D. 10, 3, 13, 2, 7, 18, 4, 8, 15

> **ব্যাখ্যা:** প্রদত্ত অপশনগুলোর মধ্যে **A** হলো **Inorder** (`2, 3, 4, 7, 8, 10, 13, 15, 18`), **C** হলো **Preorder** (`10, 3, 2, 7, 4, 8, 13, 18, 15`) এবং **B** হলো **Postorder**। Preorder-এর শুরুতে `10` থাকায় **Root = `10`**। Postorder নিয়ম (**Left → Right → Root**) অনুযায়ী Root সবসময় **সবার শেষে** থাকে। এখানে বাম সাব-ট্রি (`2, 3, 4, 7, 8`)-এর Postorder হলো `2, 4, 8, 7, 3`, ডান সাব-ট্রি (`13, 15, 18`)-এর Postorder হলো `15, 18, 13`, আর সবার শেষে Root `10`। তাই সঠিক উত্তর **2, 4, 8, 7, 3, 15, 18, 13, 10**।

> **অন্যান্য অপশনের কাজ:**
> * **2, 3, 4, 7, 8, 10, 13, 15, 18:** এটি ছোট থেকে বড় সাজানো থাকায় BST-এর **Inorder Traversal**।
> * **10, 3, 2, 7, 4, 8, 13, 18, 15:** Root `10` সবার শুরুতে থাকায় এটি **Preorder Traversal**।
> * **10, 3, 13, 2, 7, 18, 4, 8, 15:** এটি **Level-order Traversal (BFS)**—অর্থাৎ লেভেল ১ (`10`), লেভেল ২ (`3, 13`), লেভেল ৩ (`2, 7, 18`), লেভেল ৪ (`4, 8, 15`)।

---

<span style="color: #1D4ED8;">**Q47. Given a binary tree with root 10, left subtree rooted at 5, and right subtree rooted at 15, which of the following is the post-order traversal?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. 10, 5, 15
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 5, 15, 10**</span>
* C. 15, 5, 10
* D. 5, 10, 15

> **ব্যাখ্যা:** **Post-order Traversal**-এর নিয়ম হলো **Left → Right → Root**। এখানে:
> * Left child = `5`
> * Right child = `15`
> * Root = `10`
> তাই ক্রম হবে **5, 15, 10**। **উদাহরণ:** কোনো ফোল্ডার ডিলিট করার সময় আগে ভেতরের বাম ও ডান সাব-ফোল্ডার (`5`, `15`) মুছে তারপর মূল ফোল্ডার (`10`) মুছতে হয়—এটাই Post-order।

> **অন্যান্য অপশনের কাজ:**
> * **10, 5, 15:** এটি **Pre-order Traversal** (Root → Left → Right)।
> * **15, 5, 10:** এটি Reverse Post-order (Right → Left → Root)।
> * **5, 10, 15:** এটি **In-order Traversal** (Left → Root → Right)।

---

<span style="color: #1D4ED8;">**Q48. Suppose the numbers 7, 5, 1, 8, 3, 6, 0, 9, 4, 2 are inserted in that order into an initially empty binary search tree. The binary search tree uses the usual ordering on natural numbers. What is the in-order traversal sequence of the resultant tree?**</span> *[Archive (Unlabeled Exam)]*
* A. 9 8 6 4 2 3 0 1 5 7
* B. 0 2 4 3 1 6 5 9 8 7
* C. 7 5 1 0 3 2 4 6 8 9
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 0 1 2 3 4 5 6 7 8 9**</span>

> **ব্যাখ্যা:** যেকোনো **BST (Binary Search Tree)**-এর **In-order Traversal** করলে সবসময় সংখ্যাগুলো **ছোট থেকে বড় (Ascending Order)** ক্রমে পাওয়া যায়, সেগুলো যে অর্ডারেই ইনসার্ট করা হোক না কেন! প্রদত্ত সংখ্যাগুলো হলো `0` থেকে `9` পর্যন্ত—তাই In-order Traversal হবে **0 1 2 3 4 5 6 7 8 9**। **উদাহরণ:** এলোমেলোভাবে ১০ জন শিক্ষার্থীর রোল নম্বর BST-তে রাখলেও In-order প্রিন্ট করলে ০ থেকে ৯ সিরিয়াল অনুযায়ী আসবে।

> **অন্যান্য অপশনের কাজ:**
> * **9 8 6 4 2 3 0 1 5 7:** ভুল ক্রম।
> * **0 2 4 3 1 6 5 9 8 7:** এটি ওই BST-এর **Post-order** (Left → Right → Root) হবে কি না দেখলে: `0, 2, 4, 3, 1, 6, 5, 9, 8, 7` সত্যিই ওই ট্রির Post-order!
> * **7 5 1 0 3 2 4 6 8 9:** Root `7` শুরুতে থাকায় এটি ওই BST-এর **Pre-order** (Root → Left → Right)।

---

<span style="color: #1D4ED8;">**Q49. A binary search tree is constructed by inserting the numbers, 60 25 72 15 30 68 13 18 in order. The number of nodes in the left sub tree is —**</span> *[Archive (Unlabeled Exam)]*
* A. 4
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 5**</span>
* C. 6
* D. 8

> **ব্যাখ্যা:** BST-তে প্রথম সংখ্যা **`60`** হলো **Root**। এরপর আসা যেকোনো সংখ্যা Root `60`-এর চেয়ে **ছোট** হলে সেটি **Left Subtree**-তে বসবে এবং বড় হলে Right Subtree-তে বসবে।
> * `60`-এর চেয়ে ছোট সংখ্যাগুলো হলো: **25, 15, 30, 13, 18** (মোট **৫টি** নোড)।
> * `60`-এর চেয়ে বড় সংখ্যাগুলো হলো: `72, 68` (মোট ২টি নোড, ডান পাশে)।
> তাই Left Subtree-তে মোট **5**টি নোড আছে। **উদাহরণ:** ৬০ নম্বরকে মিডপয়েন্ট ধরে এর চেয়ে কম মার্ক পাওয়া ৫ জন শিক্ষার্থী বাম দিকের শাখায় যাবে।

> **অন্যান্য অপশনের কাজ:**
> * **4, 6, 8:** ভুল গণনা (মোট নোডই আছে ৮টি, যার মধ্যে ১টি Root এবং ২টি Right Subtree-তে)।

---

<span style="color: #1D4ED8;">**Q50. Suppose you are given a binary tree with 11 nodes, such that each node has exactly either zero or two children. The maximum height of the tree will be —**</span> *[Archive (Unlabeled Exam)]*
* A. 2
* B. 3
* C. 4
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 5**</span>

> **ব্যাখ্যা:** যে Binary Tree-এর প্রতিটি নোডের ০টি বা ২টি চাইল্ড থাকে তাকে **Full (বা Strictly) Binary Tree** বলে। $n$টি নোড দিয়ে **সর্বোচ্চ উচ্চতা (Maximum Height)** পেতে হলে প্রতিটি লেভেলে ন্যূনতম ২টি নতুন নোড যোগ করে একদিকে বাড়াতে হবে।
> * Root (Level 0) = 1টি নোড
> * প্রতিবার উচ্চতা ১ বাড়লে ২টি করে নোড যোগ হয়।
> * সূত্র: **Maximum Height $h = \frac{n - 1}{2}$** (যখন উচ্চতা এজ বা লেভেল ০ থেকে গোনা হয়)।
> * এখানে $n = 11$ হলে, $h = \frac{11 - 1}{2} = \frac{10}{2} = \mathbf{5}$।
> **উদাহরণ:** ১১টি নোডকে সবচেয়ে লম্বা চেইনের মতো সাজালে (প্রতি ধাপে ১টি করে পাতার নোড রেখে আরেকটি নিচে নামালে) ৫ ধাপ গভীর পর্যন্ত নামা যায়।

> **অন্যান্য অপশনের কাজ:**
> * **2, 3, 4:** এগুলো কম উচ্চতা নির্দেশ করে; যেমন ১১টি নোডকে সবচেয়ে চ্যাপ্টা/ব্যালেন্সড (Complete) করে সাজালে ন্যূনতম উচ্চতা হতো $\lfloor \log_2(11) \rfloor = 3$।

---

<span style="color: #1D4ED8;">**Q51. What is the minimum node for binary tree?**</span> *[12. BCC-AP - 2023]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**Answer: $h + 1$ (when height $h$ is counted in edges; $h$ when counted in levels/nodes)**</span>

> **ব্যাখ্যা:** একটি নির্দিষ্ট উচ্চতা (Height) $h$-এর Binary Tree তৈরি করতে **ন্যূনতম (Minimum)** কতগুলো নোড লাগে? প্রতিটি লেভেলে মাত্র **১টি করে নোড** নিলে (যাকে Skewed Binary Tree বলে) সবচেয়ে কম নোড লাগে:
> * যদি Root-এর উচ্চতা $0$ ধরা হয় (edges হিসেবে $h$): ন্যূনতম নোড = **$h + 1$**।
> * যদি Root-এর উচ্চতা $1$ ধরা হয় (levels হিসেবে $h$): ন্যূনতম নোড = **$h$**।
> **উদাহরণ:** ৩ ধাপ নিচের একটি সিঁড়ি বা Skewed Tree বানাতে প্রতি ধাপে ১টি করে মোট $3 + 1 = 4$টি নোডই যথেষ্ট।

---

<span style="color: #1D4ED8;">**Q52. How many children does a binary tree have?**</span> *[13. Nuclear Power Plant Company Bangladesh Limited (NPCBL)-2023]*
* A. 2
* B. 0
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 0 or 1 or 2**</span>
* D. Any number of children

> **ব্যাখ্যা:** **Binary Tree**-এর সংজ্ঞা অনুযায়ী প্রতিটি নোডের **সর্বোচ্চ ২টি** চাইল্ড (Left ও Right) থাকতে পারে। অর্থাৎ একটি নোডের কোনো চাইল্ড নাও থাকতে পারে (**0**টি, যেমন Leaf node), একটি চাইল্ড থাকতে পারে (**1**টি), অথবা **2**টি চাইল্ড থাকতে পারে—কিন্তু ২টির বেশি নয়। **উদাহরণ:** ফ্যামিলি ট্রিতে সর্বোচ্চ ২ সন্তানের নিয়ম থাকলে কারো ০, ১ বা ২ জন সন্তান থাকতে পারে।

> **অন্যান্য অপশনের কাজ:**
> * **2:** এটি **Full/Strict Binary Tree**-এর ক্ষেত্রে (যেখানে ০ বা ২টি থাকে, ১টি নয়), কিন্তু সাধারণ Binary Tree-তে ১টিও থাকতে পারে।
> * **0:** কেবল Leaf নোডের ক্ষেত্রে প্রযোজ্য।
> * **Any number of children:** এটি **General Tree (N-ary Tree)**-এর বৈশিষ্ট্য, Binary Tree-এর নয়।

---

<span style="color: #1D4ED8;">**Q53. The postorder traversal of a binary tree is 8,9,6,7,4,5,2,3,1. The inorder traversal of the same tree is 8,3,9,4,7,2,5,1,3. What is the height of the above binary tree?**</span> *[1. AP’2021 - Combined Bank]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 4**</span>
* B. 3
* C. 2
* D. 1

> **ব্যাখ্যা:** *(নোট: প্রশ্নে ছাপা Inorder-এ `3` দুবার এসেছে এবং `6` বাদ পড়েছে—সঠিকটি হবে `8,6,9,4,7,2,5,1,3` বা অনুরূপ)*।
> **Postorder (`8,9,6,7,4,5,2,3,1`)**-এর সবার শেষের উপাদান **`1`** হলো **Root**।
> * Inorder-এ `1`-এর ডানে শুধু `3` থাকায় ডান সাব-ট্রিতে শুধু `3` আছে।
> * বাম সাব-ট্রির Root হলো `2` (Postorder-এ `1, 3`-এর আগে `2`)।
> * এভাবে `2`-এর বামে `4` (তার বামে `6`, ডানে `7` → `6`-এর বামে `8`, ডানে `9`) এবং `2`-এর ডানে `5` বসে।
> ট্রি-টির সর্বোচ্চ গভীরতা (Root `1` → `2` → `4` → `6` → `8` বা `9`) হলো **4** টি এজ (বা ৫টি লেভেল), তাই উত্তর **4**।

> **অন্যান্য অপশনের কাজ:**
> * **3, 2, 1:** এই উচ্চতাগুলোতে ৯টি নোডকে প্রদত্ত Postorder/Inorder অনুযায়ী সাজানো সম্ভব নয়।

---

<span style="color: #1D4ED8;">**Q54. In which tree structure left and right sub tree height differs not more than 1?**</span> *[18. ADS - Sonali Bank- November’2020]*
* A. Binary tree
* B. Binary Search Tree
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. AVL tree**</span>
* D. Binary Heap

> **ব্যাখ্যা:** **AVL Tree** (উদ্ভাবক **Adelson-Velsky and Landis**-এর নামানুসারে) হলো একটি Self-Balancing Binary Search Tree। এতে প্রতিটি নোডের Left ও Right সাব-ট্রির উচ্চতার পার্থক্য (**Balance Factor**) সবসময় **$-1, 0,$ বা $+1$** থাকে—অর্থাৎ কখনোই **১-এর বেশি** হতে পারে না। পার্থক্য ১-এর বেশি হলেই Rotation (LL, RR, LR, RL) করে ট্রি ব্যালেন্স করা হয়। **উদাহরণ:** সাধারণ BST একদিকে হেলে গেলে সার্চ করতে $O(n)$ সময় লাগে, কিন্তু AVL Tree সবসময় ব্যালেন্সড থাকে বলে সার্চিং $O(\log n)$ সময়েই সম্পন্ন হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Binary tree & Binary Search Tree (BST):** এগুলোতে উচ্চতার কোনো সীমা বা ব্যালেন্সিং শর্ত থাকে না, ফলে একদিকে লম্বা (Skewed) হয়ে যেতে পারে।
> * **Binary Heap:** এটি Shape-অনুযায়ী Complete Binary Tree, কিন্তু এতে Search Tree-এর মতো Left < Root < Right বৈশিষ্ট্য থাকে না।

---

<span style="color: #1D4ED8;">**Q55. If we represent a binary tree using array, what will be the children node of n?**</span> *[18. ADS - Sonali Bank- November’2020]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 2n & 2n+1**</span>
* B. 2n & 2-n
* C. (n+1)/2 & n/2
* D. 2n & 2n-1

> **ব্যাখ্যা:** **1-based indexing** (যেখানে Root থাকে `index 1`-এ) অনুযায়ী একটি Binary Tree-কে অ্যারেতে রাখলে `n` তম পজিশনের নোডের দুটি চাইল্ড থাকে:
> * **Left Child:** $2n$
> * **Right Child:** $2n + 1$
> **উদাহরণ:** Root-এর ইনডেক্স $n = 1$ হলে তার Left Child হবে $2(1) = 2$ এবং Right Child হবে $2(1) + 1 = 3$। আবার `index 2`-এর চাইল্ড হবে `4` ও `5`।

> **অন্যান্য অপশনের কাজ:**
> * **2n & 2-n / 2n & 2n-1:** এগুলো ভুল ইনডেক্সিং সূত্র।
> * **(n+1)/2 & n/2:** `n/2` (floor) হলো 1-based indexing-এ **Parent** নোড বের করার সূত্র, চাইল্ড নয়।

---

<span style="color: #1D4ED8;">**Q56. Maximum how many nodes can be placed in a binary tree of N (at level N)?**</span> *[20. AP- September’2020]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. $2^N$**</span>
* B. $2^{N-1}$
* C. $2^{N-1}-1$
* D. $N^2$

> **ব্যাখ্যা:** একটি Binary Tree-তে Root-কে Level $0$ ধরলে প্রতিটি লেভেলে নোডের সংখ্যা আগের লেভেলের **দ্বিগুণ** হয়:
> * Level 0: $2^0 = 1$টি নোড
> * Level 1: $2^1 = 2$টি নোড
> * Level 2: $2^2 = 4$টি নোড
> * Level $N$: সর্বোচ্চ **$2^N$**টি নোড থাকতে পারে।
> *(নোট: যদি লেভেল $1$ থেকে গোনা হয়, তবে উত্তর হয় $2^{N-1}$; এবং উচ্চতা $N$ পর্যন্ত মোট নোড হয় $2^{N+1}-1$ বা $2^N-1$। পরীক্ষার প্রশ্ন অনুযায়ী প্রদত্ত সঠিক উত্তর $2^N$।)*

> **অন্যান্য অপশনের কাজ:**
> * **$2^{N-1}$:** Root-কে Level 1 ধরলে লেভেল $N$-এ সর্বোচ্চ নোড সংখ্যা।
> * **$2^{N-1}-1$ এবং $N^2$:** প্রদত্ত ক্ষেত্রে ভুল সূত্র।

---

<span style="color: #1D4ED8;">**Q57. The pre order traversal of binary tree is 40, 20, 10, 30, 60, 50, which one of the post order traversal of the tree?**</span> *[21. AE(IT)- Sonali, Janata & RAKUB- 2020]*
* A. 30, 50, 60, 70
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 10, 30, 20, 50, 60, 40 (printed as 10, 20, 50, 70, 60, 40 -> 10, 30, 20, 50, 60, 40)**</span>
* C. 60, 30, 70
* D. 70, 50, 30, 10, 20, 40

> **ব্যাখ্যা:** প্রদত্ত Preorder (`40, 20, 10, 30, 60, 50`) অনুযায়ী এটি একটি **BST**:
> ১. Root = `40`
> ২. `40`-এর বামে আছে `20, 10, 30` (যেখানে Root `20`, Left `10`, Right `30`) → এর Postorder (Left → Right → Root) = **`10, 30, 20`**।
> ৩. `40`-এর ডানে আছে `60, 50` (যেখানে Root `60`, Left `50`) → এর Postorder = **`50, 60`**।
> ৪. সবার শেষে মূল Root **`40`**।
> অর্থাৎ সম্পূর্ণ Postorder হবে **10, 30, 20, 50, 60, 40**। *(নোট: পরীক্ষার প্রশ্নে `70` টাইপো ছিল, যা অপশনের সংশোধনে স্পষ্ট করা হয়েছে।)*

> **অন্যান্য অপশনের কাজ:**
> * **30, 50, 60, 70 এবং 60, 30, 70:** অসম্পূর্ণ ও ভুল অপশন।
> * **70, 50, 30, 10, 20, 40:** ভুল ক্রম।

---

<span style="color: #1D4ED8;">**Q58. The maximum number of binary trees that can be formed with three unlabeled nodes is-**</span> *[26. Combined Bank — Sonali & Janata Bank Officer (IT/ICT) - 2019 (Exam Taker: AUST)]*
* A. 1
* B. 3
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 5**</span>
* D. 4

> **ব্যাখ্যা:** $n$টি Unlabeled (অচিহ্নিত) নোড দিয়ে কতগুলো ভিন্ন আকৃতির Binary Tree তৈরি করা যায়, তা **Catalan Number** সূত্র দিয়ে বের করা হয়:
> $$C_n = \frac{1}{n+1}\binom{2n}{n} = \frac{(2n)!}{(n+1)! \, n!}$$
> এখানে $n = 3$ বসালে:
> $$C_3 = \frac{6!}{4! \, 3!} = \frac{720}{24 \times 6} = \mathbf{5}$$
> ৫টি আকৃতি হলো: ১) একটি ব্যালেন্সড ট্রি (Root + Left + Right), ২) সব বামে হেলে থাকা, ৩) সব ডানে হেলে থাকা, ৪) বাম তারপর ডান (Zig-zag), ৫) ডান তারপর বাম (Zig-zag)।

> **অন্যান্য অপশনের কাজ:**
> * **1, 3, 4:** ভুল সংখ্যা (যেমন $n=1 \Rightarrow 1$, $n=2 \Rightarrow 2$, $n=3 \Rightarrow 5$, $n=4 \Rightarrow 14$)।

---

<span style="color: #1D4ED8;">**Q59. What is time complexity of Huffman coding?**</span> *[26. Combined Bank — Sonali & Janata Bank Officer (IT/ICT) - 2019 (Exam Taker: AUST)]*
* A. $O(n)$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. $O(n \log n)$**</span>
* C. $O(n(\log n)^2)$
* D. $O(n^2)$

> **ব্যাখ্যা:** $n$টি ভিন্ন অক্ষরের জন্য **Huffman Coding** অ্যালগরিদম একটি **Min-Heap** (Priority Queue) ব্যবহার করে। শুরুতে $n$টি নোড দিয়ে Min-Heap তৈরি করতে $O(n)$ সময় লাগে। এরপর মোট $(n - 1)$ বার দুটি সর্বনিম্ন ফ্রিকোয়েন্সির নোড বের করতে (`Extract-Min`) এবং নতুন মার্জ করা নোড ঢোকাতে (`Insert`) প্রতিবার $O(\log n)$ সময় লাগে। তাই মোট টাইম কমপ্লেক্সিটি = $(n - 1) \times O(\log n) = \mathbf{O(n \log n)}$। **উদাহরণ:** ১,০০০টি ভিন্ন চিহ্ন কমপ্রেস করতে লিনিয়ার লগ সময়েই Huffman Tree তৈরি হয়ে যায়।

> **অন্যান্য অপশনের কাজ:**
> * **$O(n)$:** যদি অক্ষরগুলো আগে থেকেই ফ্রিকোয়েন্সি অনুযায়ী সর্টেড থাকে, কেবল তখনই দুটি Queue ব্যবহার করে $O(n)$ সময়ে করা সম্ভব; সাধারণ ক্ষেত্রে নয়।
> * **$O(n(\log n)^2)$ ও $O(n^2)$:** ভুল কমপ্লেক্সিটি (Priority Queue ছাড়া সাধারণ অ্যারে দিয়ে করলে $O(n^2)$ লাগত)।

---

<span style="color: #1D4ED8;">**Q60. Which of the following is false about a binary search tree?**</span> *[Archive (Unlabeled Exam)]*
* A. The left child is always lesser than its parent
* B. The right child is always greater than its parent
* C. The left and right subtrees should also be binary search trees
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Either the left or the right subtree should be binary search tree, but not both**</span>

> **ব্যাখ্যা:** একটি **BST (Binary Search Tree)** রিকার্সিভভাবে সংজ্ঞায়িত—অর্থাৎ এর **বাম এবং ডান উভয় সাব-ট্রিই (Both)** অবশ্যই আলাদা আলাদা BST হতে হবে। তাই অপশন **D** ("যেকোনো একটি BST হবে, উভয়টি নয়") সম্পূর্ণ **মিথ্যা (False)**। **উদাহরণ:** কোনো একটি কোম্পানির মূল শাখা সঠিক নিয়মে চললেও যদি তার ডান দিকের উপ-শাখা নিয়ম না মানে, তবে পুরো সিস্টেমটি BST থাকবে না।

> **অন্যান্য অপশনের কাজ:**
> * **A, B, C:** এই তিনটিই BST-এর মৌলিক ও সত্য বৈশিষ্ট্য (বাম সন্তান ছোট, ডান সন্তান বড় এবং উভয় সাব-ট্রিই BST)।

---

## Part 4: Graphs, BFS/DFS, Shortest Paths, MST & Graph Theory (18)

<span style="color: #1D4ED8;">**Q61. Which algorithm is most suitable for finding the shortest path between two vertices in an unweighted graph?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>]*
* A. Prim's algorithm
* B. Depth-First Search (DFS)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Breadth-First Search (BFS)**</span>
* D. Kruskal's algorithm

> **ব্যাখ্যা:** **Unweighted Graph** (যেখানে প্রতিটি এজ বা রাস্তার দূরত্ব সমান, অর্থাৎ ১ ধরে নেওয়া হয়)-এ **BFS (Breadth-First Search)** লেভেল-বাই-লেভেল বা ধাপে ধাপে আশপাশের সব নোড ভিজিট করে। ফলে কোনো লক্ষ্যবস্তুতে প্রথমবার পৌঁছানোর পথটিই নিশ্চিতভাবে **সবচেয়ে কম ধাপের বা সংক্ষিপ্ততম পথ (Shortest Path)** হয়—এবং এর টাইম কমপ্লেক্সিটি মাত্র $O(V + E)$। **উদাহরণ:** ফেসবুকে দুইজন মানুষের মধ্যে সবচেয়ে কম কানেকশন (Degree of Separation) কত, তা বের করতে BFS ব্যবহার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Prim's algorithm & Kruskal's algorithm:** এগুলো **MST (Minimum Spanning Tree)** বের করার অ্যালগরিদম, দুটি নির্দিষ্ট নোডের Shortest Path বের করার জন্য নয়।
> * **Depth-First Search (DFS):** এটি একটি পথ ধরে গভীর পর্যন্ত চলে যায়, তাই প্রথমবার কোনো নোডে পৌঁছালেই যে সেটি সংক্ষিপ্ততম পথ হবে, তার কোনো নিশ্চয়তা নেই।

---

<span style="color: #1D4ED8;">**Q62. Which data structure is commonly used in Breadth-First Search (BFS)?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span> & 5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span> (2x)]*
* A. Stack
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Queue**</span>
* C. Heap / Priority Queue
* D. Hash table / Linked list

> **ব্যাখ্যা:** **BFS (Breadth-First Search)**-এ একটি লেভেলের সব নোড ভিজিট শেষ করে তারপর পরের লেভেলে যেতে হয়। এজন্য যে নোডটি আগে পাওয়া যায় (FIFO — First-In, First-Out), তার প্রতিবেশীদের আগে প্রসেস করতে হয়—আর এই কাজটি **Queue** ডেটা স্ট্রাকচার দিয়ে করা হয়। **উদাহরণ:** ব্যাংকের কাউন্টারে আগে আসা গ্রাহককে আগে সেবা দেওয়ার মতোই BFS-এ আগে পাওয়া নোডকে Queue-তে রেখে আগে ভিজিট করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Stack:** এটি LIFO (Last-In, First-Out) নীতিতে চলে এবং **DFS (Depth-First Search)**-এ ব্যবহৃত হয়।
> * **Heap / Priority Queue:** এটি **Dijkstra's** বা **Prim's** অ্যালগরিদমে সবচেয়ে কম ওজনের পথ বাছাই করতে ব্যবহৃত হয়।
> * **Hash table / Linked list:** এগুলো গ্রাফের নোড বা এজ সংরক্ষণে সহায়তা করতে পারে, কিন্তু BFS-এর মূল ট্রাভার্সাল অর্ডার নিয়ন্ত্রণ করে না।

---

<span style="color: #1D4ED8;">**Q63. Which algorithm finds the shortest paths from a single source in a weighted graph with non-negative (positive) edge weights?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>, 2. ANE/ANSE-25109 (BSCS)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">16.10.2026</span> & 5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. Prim's algorithm
* B. Kruskal's algorithm / DFS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Dijkstra's algorithm**</span>
* D. Binary search / BFS

> **ব্যাখ্যা:** **Dijkstra's Algorithm** একটি Greedy অ্যালগরিদম, যা একটি নির্দিষ্ট উৎস (Single Source) থেকে গ্রাফের বাকি সব নোডে যাওয়ার **সর্বনিম্ন খরচের পথ (Shortest Path)** বের করে, তবে শর্ত হলো কোনো এজ-এর ওজন (Weight) **ঋণাত্মক (Negative) হতে পারবে না** (অর্থাৎ Non-negative বা Positive হতে হবে)। **উদাহরণ:** Google Maps-এ আপনার বর্তমান অবস্থান থেকে শহরের বিভিন্ন গন্তব্যে যাওয়ার সবচেয়ে কম দূরত্ব বা সময়ের রাস্তা বের করতে Dijkstra-র ধারণা ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Prim's & Kruskal's algorithm:** এগুলো **MST (Minimum Spanning Tree)** তৈরি করে (সব নোডকে সর্বনিম্ন খরচে যুক্ত করা), কোনো একক উৎস থেকে সব নোডের সংক্ষিপ্ততম পথ বের করে না।
> * **BFS (Breadth-First Search):** এটি কেবল Unweighted গ্রাফে Shortest Path দেয়।
> * **DFS (Depth-First Search) / Binary search:** এগুলো Weighted গ্রাফে Shortest Path বের করতে পারে না।

---

<span style="color: #1D4ED8;">**Q64. What is the maximum number of edges in a simple undirected graph (or complete graph) with n vertices?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span> & 5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. $n^2$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. $n(n - 1)/2$**</span>
* C. $n(n + 1)/2$
* D. $2n$ / $n$

> **ব্যাখ্যা:** একটি **Simple Undirected Graph**-এ কোনো Self-loop (নিজের সাথে নিজের সংযোগ) বা Parallel Edge (দুই নোডের মাঝে একাধিক সংযোগ) থাকে না। প্রতিটি নোড বাকি $(n - 1)$টি নোডের সাথে যুক্ত হতে পারে, আর একটি এজ দুটি নোড শেয়ার করে বলে মোট সংখ্যাকে ২ দিয়ে ভাগ করতে হয়:
> $$\binom{n}{2} = \frac{n(n - 1)}{2}$$
> এটিই **Complete Graph ($K_n$)**-এর এজ সংখ্যা। **উদাহরণ:** ৪টি ব্যাংকের শাখা পরস্পরের সাথে সরাসরি কেবল দিয়ে যুক্ত করতে সর্বোচ্চ $\frac{4 \times 3}{2} = 6$টি কেবল লাগবে।

> **অন্যান্য অপশনের কাজ:**
> * **$n^2$:** এটি Directed গ্রাফে Self-loop অনুমোদিত থাকলে সর্বোচ্চ এজ সংখ্যা।
> * **$n(n + 1)/2$:** যদি Undirected গ্রাফে Self-loop অনুমোদিত থাকে তবে এই সংখ্যা হয়।
> * **$2n$ বা $n$:** ভুল সূত্র (একটি Simple Cycle-এ $n$টি এজ থাকে, সর্বোচ্চ নয়)।

---

<span style="color: #1D4ED8;">**Q65. Which algorithm is commonly used to find strongly connected components in a directed graph?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>]*
* A. Prim's algorithm
* B. Kruskal's algorithm
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Tarjan's algorithm**</span>
* D. A\* search

> **ব্যাখ্যা:** একটি Directed Graph-এর **SCC (Strongly Connected Components)** বলতে এমন কিছু নোডের দলকে বোঝায়, যেখানে দলের যেকোনো নোড থেকে অন্য যেকোনো নোডে যাওয়া যায় এবং ফিরেও আসা যায়। **Tarjan's Algorithm** মাত্র **একবার DFS (Depth-First Search)** চালিয়েই $O(V + E)$ সময়ে সব SCC বের করে ফেলতে পারে। *(এছাড়া Kosaraju's Algorithm-ও SCC বের করতে ব্যবহৃত হয়)।* **উদাহরণ:** একমুখী রাস্তার শহরে এমন এলাকাগুলো খুঁজে বের করা যেখানে ঢুকলে গাড়ি চালিয়ে যেকোনো মোড়ে যাওয়া-আসা করা যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Prim's & Kruskal's algorithm:** এগুলো Undirected গ্রাফে **MST (Minimum Spanning Tree)** বের করতে ব্যবহৃত হয়।
> * **A\* search:** এটি Heuristic ব্যবহার করে দুটি নোডের মধ্যে সংক্ষিপ্ততম পথ খুঁজে বের করার Search অ্যালগরিদম।

---

<span style="color: #1D4ED8;">**Q66. Which traversal method is used to visit nodes in a tree?**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. Deque
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. BFS**</span>
* C. Queue
* D. Stack

> **ব্যাখ্যা:** প্রদত্ত অপশনগুলোর মধ্যে **BFS (Breadth-First Search)** হলো একটি **Traversal Method (ভ্রমণ পদ্ধতি)**, যা ট্রির Root থেকে শুরু করে লেভেল অনুযায়ী প্রতিটি নোড ভিজিট করে। বাকি তিনটি অপশন (Deque, Queue, Stack) হলো ডেটা স্ট্রাকচার, কোনো Traversal Method নয়! **উদাহরণ:** অফিসের অর্গানোগ্রাম ওপর থেকে নিচে প্রতিটি পদবি (লেভেল) ধরে দেখা হলো BFS Traversal।

> **অন্যান্য অপশনের কাজ:**
> * **Deque (Double-Ended Queue):** এটি এমন একটি ডেটা স্ট্রাকচার যার দুই প্রান্ত দিয়েই ইনসার্ট ও ডিলিট করা যায়।
> * **Queue ও Stack:** এগুলো ডেটা স্ট্রাকচার, যেগুলো যথাক্রমে BFS ও DFS-এ সহায়ক হিসেবে ব্যবহৃত হয়।

---

<span style="color: #1D4ED8;">**Q67. The chromatic index of a bipartite graph with at least one edge is:**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. 1
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 2**</span>
* C. 3
* D. 4

> **ব্যাখ্যা:** **Bipartite Graph**-এর নোডগুলোকে দুটি আলাদা দলে ভাগ করা যায়, যেখানে একই দলের ভেতরে কোনো এজ থাকে না। তাই ন্যূনতম ১টি এজ থাকলে সব নোডকে রঙ করতে মাত্র **২টি রঙ** লাগে—এটিকে **Chromatic Number** বলে, যা **2**।
> *(নোট: গ্রাফ থিওরিতে **Chromatic Index** বলতে Edge Coloring বোঝায়, যা Bipartite Graph-এর ক্ষেত্রে সর্বোচ্চ ডিগ্রি $\Delta(G)$-এর সমান হয়; কিন্তু পরীক্ষার প্রশ্নে প্রচলিত অর্থে Chromatic Number বুঝিয়েই উত্তর **2** দেওয়া হয়েছে।)* **উদাহরণ:** ক্লাসের ছেলে ও মেয়েদের দুটি দলকে ২টি ভিন্ন রঙের ব্যাজ দেওয়া হলে কোনো সরাসরি জোড়ার ব্যাজ একই রঙের হবে না।

> **অন্যান্য অপশনের কাজ:**
> * **1:** কেবল তখনই ১টি রঙ যথেষ্ট যখন গ্রাফে কোনো এজ না থাকে।
> * **3, 4:** Bipartite Graph-এর ভার্টেক্স কালারিংয়ে ২টির বেশি রঙ লাগে না।

---

<span style="color: #1D4ED8;">**Q68. The number of edges in a complete bipartite graph, $K_{mn}$ is:**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. $mn$**</span>
* B. $m+n$
* C. $m^2+n^2$
* D. $m!n!$

> **ব্যাখ্যা:** **Complete Bipartite Graph ($K_{m,n}$)**-এ দুটি সেট থাকে—প্রথম সেটে $m$টি নোড এবং দ্বিতীয় সেটে $n$টি নোড। এখানে প্রথম সেটের **প্রতিটি** নোড দ্বিতীয় সেটের **সবগুলো** নোডের সাথে যুক্ত থাকে। তাই মোট এজ সংখ্যা হবে $m \times n = \mathbf{mn}$। **উদাহরণ:** ৩ জন ক্রেতা ও ৪ জন বিক্রেতা—প্রত্যেক ক্রেতা প্রত্যেক বিক্রেতার সাথে লেনদেন করলে মোট $3 \times 4 = 12$টি সংযোগ হবে।

> **অন্যান্য অপশনের কাজ:**
> * **$m+n$:** এটি $K_{m,n}$ গ্রাফের মোট **নোড (Vertices)** সংখ্যা, এজ সংখ্যা নয়।
> * **$m^2+n^2$ ও $m!n!$:** ভুল সূত্র।

---

<span style="color: #1D4ED8;">**Q69. A simple connected planar graph with $V \geq 3$ vertices, E edges and F faces satisfies:**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. $E \leq 3V - 6$**</span>
* B. $E \geq 3V$
* C. $V + E = F$
* D. $F \leq V - 2$

> **ব্যাখ্যা:** **Planar Graph** হলো এমন গ্রাফ যাকে কাগজের ওপর কোনো এজ ক্রস না করিয়েই আঁকা যায়। Euler-এর সূত্র ($V - E + F = 2$) থেকে এবং প্রতিটি Face কমপক্ষে ৩টি এজ দ্বারা আবদ্ধ ($3F \leq 2E$) হওয়ায় প্রমাণিত হয় যে:
> $$E \leq 3V - 6$$
> এটি কোনো গ্রাফ Planar কি না তা যাচাইয়ের গুরুত্বপূর্ণ শর্ত। **উদাহরণ:** সার্কিট বোর্ডে (PCB) তারগুলো যেন একটির ওপর আরেকটি ক্রস না করে, সেজন্য এই Planar Graph-এর সূত্র কাজে লাগে।

> **অন্যান্য অপশনের কাজ:**
> * **$E \geq 3V$:** ভুল; এটি মানলে গ্রাফটি কখনোই Planar হতে পারবে না।
> * **$V + E = F$:** ভুল; সঠিক Euler's Formula হলো $V - E + F = 2$।
> * **$F \leq V - 2$:** ভুল; প্রকৃতপক্ষে $F \leq 2V - 4$ হয়।

---

<span style="color: #1D4ED8;">**Q70. Level order traversal of a rooted tree can be done by starting from root and performing —**</span> *[Archive (Unlabeled Exam)]*
* A. Deep search
* B. Root search
* C. Depth first search
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Breadth first search**</span>

> **ব্যাখ্যা:** একটি Rooted Tree-এর **Level Order Traversal** মানে হলো প্রথমে Root (Level 0), তারপর তার সরাসরি চাইল্ডগুলো (Level 1), তারপর তাদের চাইল্ডগুলো (Level 2)—এভাবে একের পর এক লেভেল ভিজিট করা। এই পদ্ধতিটিই **BFS (Breadth-First Search)**, যা একটি Queue ব্যবহার করে সম্পন্ন হয়। **উদাহরণ:** একটি ফ্যামিলি ট্রিতে প্রথমে দাদা, তারপর সব চাচা-বাবা, এবং শেষে সব নাতি-নাতনির নাম পড়া হলো Level Order বা BFS।

> **অন্যান্য অপশনের কাজ:**
> * **Depth first search (DFS):** এটি লেভেল ধরে না গিয়ে একটি শাখার একদম শেষ পর্যন্ত নেমে যায়।
> * **Deep search / Root search:** এগুলো প্রচলিত কোনো ট্রি ট্রাভার্সাল অ্যালগরিদম নয়।

---

<span style="color: #1D4ED8;">**Q71. What is the number of edges in a complete graph with 5 nodes?**</span> *[13. Nuclear Power Plant Company Bangladesh Limited (NPCBL)-2023]*
* A. 1
* B. 4
* C. 5
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. 10**</span>

> **ব্যাখ্যা:** একটি Complete Graph ($K_n$)-এ প্রতিটি নোড বাকি সব নোডের সাথে সরাসরি যুক্ত থাকে। এর এজ সংখ্যা বের করার সূত্র হলো:
> $$\text{Edges} = \frac{n(n - 1)}{2}$$
> এখানে $n = 5$ বসালে:
> $$\frac{5 \times (5 - 1)}{2} = \frac{5 \times 4}{2} = \mathbf{10}$$
> **উদাহরণ:** ৫ জন মানুষ একটি মিটিংয়ে প্রত্যেকে প্রত্যেকের সাথে একবার করে হ্যান্ডশেক করলে মোট ১০টি হ্যান্ডশেক হবে।

> **অন্যান্য অপশনের কাজ:**
> * **1:** ৫টি নোডকে যুক্ত করতে ১টি এজ যথেষ্ট নয়।
> * **4:** এটি ৫টি নোডের একটি **Spanning Tree** (ন্যূনতম সংযোগ)-এর এজ সংখ্যা ($n - 1 = 4$)।
> * **5:** এটি ৫টি নোডের একটি **Cycle ($C_5$)**-এর এজ সংখ্যা।

---

<span style="color: #1D4ED8;">**Q72. What is the maximum number of possible nonzero values in an adjacency matrix of a simple graph with n vertices?**</span> *[13. Nuclear Power Plant Company Bangladesh Limited (NPCBL)-2023]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. $n(n-1)/2$**</span>
* B. $n(n+1)/2$
* C. $n(n-1)$
* D. $n(n+1)$

> **ব্যাখ্যা:** একটি $n$ নোডের Simple Undirected Graph-এ সর্বোচ্চ $n(n-1)/2$টি এজ থাকে। *(নোট: পরীক্ষার উত্তরপত্রে **A. $n(n-1)/2$** সঠিক ধরা হয়েছে কারণ এটি সর্বোচ্চ স্বতন্ত্র এজের সংখ্যা বা Adjacency Matrix-এর Upper Triangle-এর সর্বোচ্চ nonzero উপাদান; তবে পুরো $n \times n$ Symmetric Adjacency Matrix-এ প্রতিটি এজ দুবার (`A[u][v]=1` ও `A[v][u]=1`) লেখা হলে মোট nonzero মান হয় $n(n-1)$।)* **উদাহরণ:** ৪টি শহরের রাস্তার ম্যাট্রিক্সে ডায়াগোনাল বাদ দিয়ে অর্ধেক অংশে সর্বোচ্চ $\frac{4 \times 3}{2} = 6$টি এন্ট্রি থাকে।

> **অন্যান্য অপশনের কাজ:**
> * **$n(n+1)/2$:** Self-loop থাকলে অর্ধেক ম্যাট্রিক্সের মান।
> * **$n(n-1)$:** পুরো Symmetric Adjacency Matrix-এ মোট `1`-এর সংখ্যা (Directed গ্রাফেও সর্বোচ্চ এজ সংখ্যা)।
> * **$n(n+1)$:** ভুল সূত্র।

---

<span style="color: #1D4ED8;">**Q73. Which of the following search algorithm requires less memory?**</span> *[14. Assistant Maintenance Engineer (Multiple Ministry)]*
* A. Optimal search
* B. Breadth-First Search
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Depth-First Search**</span>
* D. Linear Search

> **ব্যাখ্যা:** **DFS (Depth-First Search)** কেবল বর্তমান পথের নোডগুলো (Root থেকে বর্তমান গভীরতা $d$ পর্যন্ত) Stack-এ জমা রাখে, তাই এর Space Complexity মাত্র **$O(d)$** বা **$O(h)$** (যেখানে $h$ হলো উচ্চতা)। অন্যদিকে BFS-এ একটি পুরো লেভেলের সব নোড Queue-তে রাখতে হয় বলে অনেক বেশি মেমোরি ($O(b^d)$) লাগে। **উদাহরণ:** একটি গোলকধাঁধায় (Maze) কেবল বর্তমান রাস্তার মোড়গুলো মনে রেখে এগিয়ে যাওয়া হলো DFS, যা খুব কম মেমোরি খরচ করে।

> **অন্যান্য অপশনের কাজ:**
> * **Breadth-First Search (BFS):** লেভেলের সব চাইল্ড Queue-তে জমা রাখার কারণে এটি প্রচুর মেমোরি ব্যবহার করে।
> * **Optimal search:** সাধারণত Best-first বা A\* টাইপের সার্চেও মেমোরি বেশি লাগে।
> * **Linear Search:** এটি অ্যারের সার্চিং অ্যালগরিদম, গ্রাফ/ট্রি সার্চ নয়।

---

<span style="color: #1D4ED8;">**Q74. Which of the following statement is/are true for an undirected graph? P: Number of odd degree vertices is even. Q: Sum of degrees of all vertices is even.**</span> *[1. AP’2021 - Combined Bank]*
* A. P only
* B. Q only
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Both P and Q**</span>
* D. Neither P nor Q

> **ব্যাখ্যা:** গ্রাফ থিওরির **Handshaking Lemma** অনুযায়ী, যেকোনো Undirected Graph-এর প্রতিটি এজ দুটি নোডের ডিগ্রি ১ করে বাড়ায়। ফলে:
> * **Q সত্য:** সব নোডের ডিগ্রির যোগফল = $2E$ (এজের সংখ্যার দ্বিগুণ), যা সবসময় একটি **জোড় সংখ্যা (Even)**।
> * **P সত্য:** যেহেতু মোট যোগফল জোড়, তাই বিজোড় ডিগ্রির নোডগুলোর যোগফলও অবশ্যই জোড় হতে হবে—যা কেবল তখনই সম্ভব যখন **বিজোড় ডিগ্রির নোডের সংখ্যা জোড়** হয়।
> **উদাহরণ:** কোনো পার্টিতে যতজন মানুষ বিজোড় সংখ্যক বার হ্যান্ডশেক করেছে, তাদের মোট সংখ্যা সবসময় জোড় হবে।

> **অন্যান্য অপশনের কাজ:**
> * **P only / Q only / Neither P nor Q:** এগুলো ভুল, কারণ Handshaking Lemma থেকে P এবং Q উভয়ই প্রমাণিত সত্য।

---

<span style="color: #1D4ED8;">**Q75. To implement Dijkstra's shortest path algorithm on unweighted graph so that it runs in linear time, the data structure to be used is-**</span> *[17. AP (BSCS) - March’2021]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Queue**</span>
* B. Stack
* C. Heap
* D. B-Tree

> **ব্যাখ্যা:** সাধারণ Weighted গ্রাফে Dijkstra's Algorithm-এ Heap (Priority Queue) লাগে বলে সময় লাগে $O((V+E)\log V)$। কিন্তু গ্রাফটি যদি **Unweighted** (সব এজের ওজন সমান = ১) হয়, তবে Priority Queue-এর বদলে সাধারণ **Queue** ব্যবহার করলেই সেটি **BFS** হিসেবে কাজ করে এবং **Linear Time $O(V + E)$**-এ সংক্ষিপ্ততম পথ বের করে দেয়। **উদাহরণ:** প্রতিটি স্টেশনের ভাড়া সমান হলে কম খরচের রুট খুঁজতে জটিল হিসাব ছাড়াই সাধারণ Queue দিয়ে BFS করলেই হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Stack:** এটি DFS-এ ব্যবহৃত হয়, Shortest Path দেয় না।
> * **Heap:** Heap ব্যবহার করলে সময় $O((V+E)\log V)$ হয়ে যাবে, Linear Time হবে না।
> * **B-Tree:** এটি ডিস্ক-ভিত্তিক ডেটাবেস ইনডেক্সিংয়ে ব্যবহৃত হয়।

---

<span style="color: #1D4ED8;">**Q76. Suppose you have complete undirected graph with 4 nodes. What is the maximum number of Minimum Spanning Tree (MST) you can form?**</span> *[23. AME(IT)- Sonali, Janata & RAKUB- 2020]*
* A. 4
* B. 8
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 16**</span>
* D. 1

> **ব্যাখ্যা:** **Cayley's Formula** অনুযায়ী, $n$টি নোডের একটি Complete Undirected Graph ($K_n$)-এ মোট **Spanning Tree** তৈরি করা যায় **$n^{n-2}$**টি। যদি সব এজের ওজন সমান হয়, তবে এই সবগুলো Spanning Tree-ই **MST (Minimum Spanning Tree)** হবে।
> এখানে $n = 4$ হলে:
> $$4^{4-2} = 4^2 = \mathbf{16}$$
> অর্থাৎ ৪টি নোডের Complete গ্রাফে সর্বোচ্চ **16**টি ভিন্ন MST তৈরি করা সম্ভব।

> **অন্যান্য অপশনের কাজ:**
> * **4, 8, 1:** ভুল গণনা (এজের ওজন আলাদা হলে সাধারণত ১টি MST থাকে, কিন্তু প্রশ্নে সর্বোচ্চ সংখ্যা চাওয়ায় উত্তর ১৬)।

---

<span style="color: #1D4ED8;">**Q77. Which of the following techniques/algorithms cannot be used to detect cycles in an undirected and unweighted graph?**</span> *[24. Officer(IT)- Sonali & Janata - 2020]*
* A. Disjoint Set Data Structure
* B. Breadth First Search
* C. Depth First Search
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Floyd-Warshall algorithm**</span>

> **ব্যাখ্যা:** **Floyd-Warshall Algorithm** হলো একটি **All-Pairs Shortest Path** অ্যালগরিদম, যা মূলত Weighted গ্রাফে সব জোড়া নোডের মধ্যে সংক্ষিপ্ততম পথ (এবং Directed গ্রাফে Negative Cycle) বের করতে ব্যবহৃত হয়—এটি Undirected ও Unweighted গ্রাফে সাধারণ সাইকেল শনাক্ত করার জন্য ব্যবহৃত হয় না। অন্যদিকে BFS, DFS এবং Disjoint Set (Union-Find) দিয়ে সহজেই Undirected গ্রাফে সাইকেল ধরা যায়। **উদাহরণ:** নেটওয়ার্কে লুপ (Cycle) তৈরি হয়েছে কি না তা ধরতে DFS বা Union-Find ব্যবহার করা হয়, Floyd-Warshall নয়।

> **অন্যান্য অপশনের কাজ:**
> * **Disjoint Set (Union-Find):** দুই নোডের প্যারেন্ট একই হলেই বোঝা যায় সেখানে সাইকেল আছে।
> * **BFS ও DFS:** ভিজিটেড কোনো নোডে প্যারেন্ট ছাড়া অন্য পথ দিয়ে পৌঁছালেই সাইকেল শনাক্ত হয়।

---

<span style="color: #1D4ED8;">**Q78. The degree of any vertex of a graph is:**</span> *[35. Janata Bank Limited — AEO- (IT) Preliminary Exam - 2015]*
```
   M---------A
   |        /|\
   |       / | \
   |      /  |  \
   |     /   |   \
   H----+----+----T
```
*(Diagram shows vertices M, A, H, T with edges M–A, M–H, two parallel curved edges between A and H, A–T, and H–T.)*
* A. Number of vertices in a graph
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Number of vertices incident with the vertex**</span>
* C. Number of vertices adjacent to the vertex
* D. Number of edges incident to the vertex of the graph

> **ব্যাখ্যা:** প্রচলিত গ্রাফ থিওরি অনুযায়ী, কোনো ভার্টেক্স বা নোডের **Degree** হলো ওই ভার্টেক্সের সাথে যুক্ত (incident) মোট এজের সংখ্যা (`Number of edges incident to the vertex`)—বিশেষ করে ছবিতে যেহেতু `A` ও `H`-এর মাঝে দুটি Parallel Edge আছে, তাই `A`-এর ডিগ্রি হবে ৪টি (M-A, দুটি A-H, A-T)। *(নোট: তবে জনতা ব্যাংকের ওই পরীক্ষার অফিসিয়াল প্রশ্ন/উত্তরপত্রে **B** অপশনটিকে সঠিক উত্তর হিসেবে গ্রহণ করা হয়েছিল; তাই পরীক্ষার জন্য B ও সঠিক সংজ্ঞা হিসেবে D উভয়ই জেনে রাখা জরুরি।)*

> **অন্যান্য অপশনের কাজ:**
> * **Number of vertices in a graph:** এটি গ্রাফের **Order ($|V|$)**, ডিগ্রি নয়।
> * **Number of vertices adjacent to the vertex:** Simple Graph-এ এটি ডিগ্রির সমান হলেও Multigraph (যেখানে Parallel Edge থাকে)-এ সংলগ্ন ভার্টেক্সের সংখ্যা এজের চেয়ে কম হয়।

---

## Part 5: Sorting Algorithms & Algorithm Design Paradigms (DP, Greedy, Divide & Conquer, Recursion) (36)

<span style="color: #1D4ED8;">**Q79. Which algorithm explores a graph level by level?**</span> *[AME (Combined Bank - <span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">27.11.2026</span>)]*
* A. DFS
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. BFS**</span>
* C. Greedy search
* D. Backtracking

> **ব্যাখ্যা:** **BFS (Breadth-First Search)** গ্রাফ বা ট্রি-এর শুরু (Root/Source) থেকে প্রথমে সরাসরি যুক্ত সব নোড (Level 1) ভিজিট করে, তারপর তাদের প্রতিবেশীদের (Level 2)—অর্থাৎ ধাপে ধাপে **Level-by-Level** এগোয়। এটি অভ্যন্তরীণভাবে **Queue (FIFO)** ডেটা স্ট্রাকচার ব্যবহার করে। **উদাহরণ:** ফেসবুক বা লিংকডইনে প্রথমে আপনার সরাসরি বন্ধু (1st-degree connections), তারপর বন্ধুদের বন্ধু (2nd-degree connections) খুঁজে বের করা হলো BFS-এর বাস্তব উদাহরণ।

> **অন্যান্য অপশনের কাজ:**
> * **DFS (Depth-First Search):** লেভেল অনুযায়ী না গিয়ে একটি পথ ধরে একদম শেষ গভীরতা পর্যন্ত যায়, তারপর ফিরে এসে (Backtrack) অন্য পথ দেখে (Stack ব্যবহার করে)।
> * **Greedy Search:** প্রতিটি ধাপে তাৎক্ষণিকভাবে সবচেয়ে লাভজনক বা ছোট পথটি বেছে নেয় (যেমন হিউরিস্টিক বা শর্টেস্ট ডিস্ট্যান্স দেখে এগোনো)।
> * **Backtracking:** কোনো পথে এগিয়ে সমাধান না পেলে বা ভুল প্রমাণিত হলে আগের ধাপে ফিরে এসে অন্য বিকল্প পথ চেষ্টা করে (যেমন সুডোকু বা N-Queens সমাধান)।

---

<span style="color: #1D4ED8;">**Q80. For coin denominations (1, 3, 4) and a target of 6, which statement is correct?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>]*
* A. The greedy method and the optimal solution both use 2 coins
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. The greedy method uses 3 coins, but the optimal solution uses 2 coins**</span>
* C. The greedy method uses 2 coins, but the optimal solution uses 3 coins
* D. The greedy method and the optimal solution both use 3 coins

> **ব্যাখ্যা:** **Greedy Method** সব সময় সবচেয়ে বড় কয়েনটি আগে নেওয়ার চেষ্টা করে। টার্গেট `6` বানাতে Greedy প্রথমে `4` নেবে, বাকি `2` বানাতে `1 + 1` নেবে—মোট **৩টি কয়েন** (`4 + 1 + 1 = 6`)। কিন্তু **Optimal Solution (Dynamic Programming বা DP)** সব সম্ভাবনা যাচাই করে দেখে যে `3 + 3 = 6` নিলে মাত্র **২টি কয়েনেই** কাজ হয়ে যায়। অর্থাৎ বিশেষ কিছু কয়েন সেটে Greedy অপটিমাল উত্তর দেয় না। **উদাহরণ:** ব্যাংকের এটিএম (ATM) বা ক্যাশ কাউন্টারে যদি ১০০০, ৫০০, ও ৮০০ টাকার নোট থাকে এবং ১৬০০ টাকা দিতে হয়, তবে লোভি (Greedy) পদ্ধতি `1000 + 500 + 100` (অথবা বেশি নোট) নিতে পারে, যেখানে `800 + 800` মাত্র ২টি নোটেই হয়।

> **অন্যান্য অপশনের কাজ:**
> * **A, C, D:** এগুলো কয়েন সংখ্যার ভুল হিসাব; কারণ Greedy-তে `4 + 1 + 1` (৩টি) এবং Optimal-এ `3 + 3` (২টি) কয়েন লাগে।

---

<span style="color: #1D4ED8;">**Q81. What data structure would you mostly likely see in non recursive implementation of a recursive algorithm?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Stack**</span>
* B. Linked List
* C. Tree
* D. Queue

> **ব্যাখ্যা:** রিকার্সিভ ফাংশন যখন নিজেকে কল করে, তখন কম্পিউটারের অপারেটিং সিস্টেম স্বয়ংক্রিয়ভাবে **Call Stack (LIFO - Last In, First Out)** ব্যবহার করে আগের স্টেট জমা রাখে। তাই কোনো রিকার্সিভ অ্যালগরিদমকে রিকার্সন ছাড়া (Iterative/Non-recursive উপায়ে) লিখতে হলে প্রোগ্রামারকে নিজে একটি **Stack** তৈরি করে সেই স্টেটগুলো জমা রাখতে হয়। **উদাহরণ:** গভীর ফোল্ডার কাঠামো বা ট্রি-এর ভেতর DFS (Depth-First Search) রিকার্সন ছাড়া লুপ দিয়ে করতে চাইলে Stack ব্যবহার করতে হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Linked List:** পয়েন্টার দিয়ে নোডগুলোকে চেইনের মতো যুক্ত করে রাখে; সরাসরি রিকার্সন স্টেট ম্যানেজ করার আদর্শ কাঠামো নয়।
> * **Tree:** হায়ারার্কিক্যাল বা শাখা-প্রশাখাযুক্ত ডেটা সাজিয়ে রাখে (যেমন ফাইল সিস্টেম)।
> * **Queue:** FIFO (First In, First Out) নিয়মে কাজ করে, যা রিকার্সনের বদলে BFS-এ ব্যবহৃত হয়।

---

<span style="color: #1D4ED8;">**Q82. Which sorting algorithm has an average time complexity of O(n log n)?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>]*
* A. Bubble sort
* B. Selection sort
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Merge sort**</span>
* D. Linear search

> **ব্যাখ্যা:** **Merge Sort** Divide & Conquer পদ্ধতিতে কাজ করে—ডেটাকে বারবার দুই ভাগে ভাগ করে ($\log n$ ধাপ) এবং প্রতি ধাপে $n$ সংখ্যক এলিমেন্ট মার্জ করে। ফলে এর Best, Average এবং Worst—সব ক্ষেত্রেই টাইম কমপ্লেক্সিটি $O(n \log n)$ থাকে। **উদাহরণ:** ব্যাংকের কয়েক লাখ ট্রানজ্যাকশন রেকর্ড দ্রুত ও নিশ্চিত সময়ের মধ্যে তারিখের ক্রমানুসারে সাজাতে Merge Sort অত্যন্ত কার্যকর।

> **অন্যান্য অপশনের কাজ:**
> * **Bubble Sort:** পাশের দুটি এলিমেন্ট তুলনা করে সর্ট করে; এর Average ও Worst-case টাইম কমপ্লেক্সিটি $O(n^2)$।
> * **Selection Sort:** প্রতি ধাপে সবচেয়ে ছোট এলিমেন্ট খুঁজে সামনে আনে; এরও Average টাইম কমপ্লেক্সিটি $O(n^2)$।
> * **Linear Search:** এটি কোনো সর্টিং অ্যালগরিদম নয়, বরং একটি সার্চিং অ্যালগরিদম, যার টাইম কমপ্লেক্সিটি $O(n)$।

---

<span style="color: #1D4ED8;">**Q83. Which algorithmic technique is commonly used to solve the 0/1 Knapsack problem optimally when the capacity is a manageable integer?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>]*
* A. Greedy selection by value-to-weight ratio
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Dynamic programming**</span>
* C. Depth-first search without pruning
* D. Binary search

> **ব্যাখ্যা:** **0/1 Knapsack** সমস্যায় কোনো বস্তুকে পুরোপুরি নিতে হবে (`1`) অথবা একেবারেই নেওয়া যাবে না (`0`), ভেঙে নেওয়া যায় না। ক্যাপাসিটি $W$ একটি গ্রহণযোগ্য পূর্ণসংখ্যা হলে **Dynamic Programming (DP)** ব্যবহার করে $O(nW)$ সময়ে একটি টেবিল তৈরি করে নিশ্চিতভাবে সর্বোচ্চ লাভ (Optimal Solution) পাওয়া যায়। **উদাহরণ:** একটি নির্দিষ্ট বাজেটের (Capacity) মধ্যে কোন কোন প্রজেক্ট পুরোপুরি হাতে নিলে ব্যাংকের সর্বোচ্চ মুনাফা হবে তা নির্ণয় করা।

> **অন্যান্য অপশনের কাজ:**
> * **Greedy selection by value-to-weight ratio:** এটি কেবল **Fractional Knapsack** (বস্তু ভেঙে নেওয়া যায় এমন) সমস্যায় সঠিক উত্তর দেয়, 0/1 Knapsack-এ নয়।
> * **Depth-first search without pruning:** সব কম্বিনেশন চেষ্টা করায় $O(2^n)$ সময় লাগে, যা বড় ইনপুটে অত্যন্ত ধীর।
> * **Binary Search:** সর্টেড ডেটা থেকে কোনো মান খুঁজতে ব্যবহৃত হয়, Knapsack-এর মতো অপটিমাইজেশন সমস্যায় নয়।

---

<span style="color: #1D4ED8;">**Q84. The space complexity of a recursive algorithm is mainly due to:**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. Input size
* B. Output size
* C. Variables inside loops
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Function call stack**</span>

> **ব্যাখ্যা:** রিকার্সিভ অ্যালগরিদমে প্রতিটি ফাংশন কল শেষ না হওয়া পর্যন্ত তার লোকাল ভেরিয়েবল, প্যারামিটার ও রিটার্ন অ্যাড্রেস মেমোরির **Function Call Stack**-এ জমা থাকে। রিকার্সন যত গভীর হয়, স্ট্যাকে তত বেশি মেমোরি খরচ হয়। **উদাহরণ:** ফ্যাক্টোরিয়াল $n!$ রিকার্সন দিয়ে বের করলে $n$ বার ফাংশন কল স্ট্যাকে জমা হয়, তাই অতিরিক্ত $O(n)$ স্পেস লাগে।

> **অন্যান্য অপশনের কাজ:**
> * **Input size / Output size:** এগুলো মূলত সমস্যার ইনপুট/আউটপুট ডেটার আকার বোঝায়, রিকার্সনের কারণে তৈরি অতিরিক্ত অক্সিলারি স্পেস নয়।
> * **Variables inside loops:** সাধারণ লুপে ভেরিয়েবলগুলো একই মেমোরি জায়গা বারবার ব্যবহার করে ($O(1)$ স্পেস), কল স্ট্যাক বাড়ায় না।

---

<span style="color: #1D4ED8;">**Q85. To solve a problem using recursion we should use a:**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. Linked list
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. stack**</span>
* C. queue
* D. array

> **ব্যাখ্যা:** রিকার্সন চালানোর মূল ভিত্তি হলো **Stack** ডেটা স্ট্রাকচার। কারণ সর্বশেষ কল হওয়া ফাংশনটি সবার আগে কাজ শেষ করে রিটার্ন করে (**LIFO - Last In, First Out**), যা স্ট্যাকের কাজের ধরনের সাথে হুবহু মিলে যায়। **উদাহরণ:** একটি ফাংশন `A()` ভেতরে `B()` এবং `B()` ভেতরে `C()` কল করলে, প্রথমে `C()` শেষ হয়, তারপর `B()`, সবশেষে `A()`—ঠিক প্লেটের স্তূপের মতো।

> **অন্যান্য অপশনের কাজ:**
> * **Linked list:** ডায়নামিকভাবে ডেটা সংরক্ষণের লিনিয়ার স্ট্রাকচার।
> * **Queue:** FIFO (First In, First Out) পদ্ধতিতে কাজ করে, যা রিকার্সনের উল্টো।
> * **Array:** ইনডেক্সের মাধ্যমে পাশাপাশি মেমোরিতে ডেটা রাখার সাধারণ স্ট্রাকচার।

---

<span style="color: #1D4ED8;">**Q86. ___ sort uses a divide and conquer approach.**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. Insertion
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Quick**</span>
* C. Bubble
* D. Selection

> **ব্যাখ্যা:** **Quick Sort** হলো **Divide and Conquer** (ভাগ করো ও জয় করো) পদ্ধতির একটি জনপ্রিয় সর্টিং অ্যালগরিদম। এটি একটি **Pivot** এলিমেন্ট বেছে নিয়ে অ্যারে-কে দুটি ছোট অংশে (Pivot-এর চেয়ে ছোট ও বড়) ভাগ করে এবং রিকার্সিভলি প্রতিটি অংশকে সর্ট করে। **উদাহরণ:** বিশাল একটি অ্যাকাউন্ট লিস্টকে মাঝামাঝি কোনো আইডি (Pivot) ধরে ছোট ও বড় দুই ভাগে ভাগ করে আলাদাভাবে দ্রুত সর্ট করা।

> **অন্যান্য অপশনের কাজ:**
> * **Insertion Sort:** কার্ড খেলার তাস সাজানোর মতো একটি করে এলিমেন্ট নিয়ে সঠিক জায়গায় বসায় (Incremental পদ্ধতি)।
> * **Bubble Sort:** পাশের এলিমেন্ট অদলবদল করে সর্ট করে (Brute-force/Comparison)।
> * **Selection Sort:** প্রতি ধাপে মিনিমাম বা ম্যাক্সিমাম খুঁজে এনে বসায় (Greedy/Incremental)।

---

<span style="color: #1D4ED8;">**Q87. Which of the following is not a characteristic of problems suited for Dynamic Programming (SP means sub problems)?**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. Overlapping SP
* B. Optimal substructure
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Independent SP**</span>
* D. Repeated computation of SP

> **ব্যাখ্যা:** **Dynamic Programming (DP)** ব্যবহার করার দুটি প্রধান শর্ত হলো: **(১) Optimal Substructure** (ছোট সমস্যার সেরা সমাধান দিয়ে বড় সমস্যার সেরা সমাধান পাওয়া) এবং **(২) Overlapping Subproblems** (একই ছোট সমস্যা বারবার আসা বা Repeated Computation হওয়া, যা মেমোরিতে সেভ করে রাখা যায়)। কিন্তু সাব-প্রবলেমগুলো যদি **Independent (স্বাধীন বা আলাদা)** হয়—অর্থাৎ একই ছোট সমস্যা বারবার না আসে—তবে সেখানে DP নয়, বরং **Divide & Conquer** (যেমন Merge Sort) ব্যবহৃত হয়। **উদাহরণ:** ফিবোনাচ্চি সিরিজে `fib(3)` বারবার আসে (Overlapping -> DP), কিন্তু Merge Sort-এ বাম ও ডান ভাগ সম্পূর্ণ আলাদা (Independent -> Divide & Conquer)।

> **অন্যান্য অপশনের কাজ:**
> * **Overlapping SP / Repeated computation of SP:** এগুলো DP-এর মূল বৈশিষ্ট্য, যার ফলে Memoization বা Tabulation করে সময় বাঁচানো যায়।
> * **Optimal substructure:** এটি DP ও Greedy উভয় পদ্ধতিরই একটি আবশ্যিক বৈশিষ্ট্য।

---

<span style="color: #1D4ED8;">**Q88. Greedy methods guarantee an optimal solution when:**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. Overlapping sub problems exist
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. problems have optimal substructure and greedy choice property**</span>
* C. divide and conquer can be applied
* D. Sub problems are independent

> **ব্যাখ্যা:** **Greedy Algorithm** সব সময় সেরা (Optimal) সমাধান দেওয়ার গ্যারান্টি দেয় কেবল তখনই, যখন সমস্যাটির দুটি বৈশিষ্ট্য থাকে: **(১) Greedy Choice Property** (প্রতি ধাপে তাৎক্ষণিক সেরা সিদ্ধান্ত নিলে তা বৈশ্বিক সেরা সমাধানে পৌঁছে দেয়, ভবিষ্যতের ওপর নির্ভর করতে হয় না) এবং **(২) Optimal Substructure**। **উদাহরণ:** গ্রাফের Minimum Spanning Tree (Prim's বা Kruskal's অ্যালগরিদম) কিংবা Huffman Coding-এ Greedy পদ্ধতি সব সময় নিশ্চিত সেরা উত্তর দেয়।

> **অন্যান্য অপশনের কাজ:**
> * **Overlapping sub problems exist:** এটি Dynamic Programming (DP)-এর বৈশিষ্ট্য।
> * **Divide and conquer / Sub problems are independent:** এটি Merge Sort বা Quick Sort-এর মতো Divide & Conquer অ্যালগরিদমের বৈশিষ্ট্য।

---

<span style="color: #1D4ED8;">**Q89. Which traversal will you perform to sort the elements of a binary search tree?**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. Preorder
* B. Postorder
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Inorder**</span>
* D. Level order

> **ব্যাখ্যা:** **BST (Binary Search Tree)**-এর নিয়ম হলো বাম সাব-ট্রিতে ছোট মান এবং ডান সাব-ট্রিতে বড় মান থাকে। **Inorder Traversal** (`Left -> Root -> Right`) করলে প্রথমে সবচেয়ে ছোট মানগুলো, তারপর রুট, এবং শেষে বড় মানগুলো ভিজিট হয়—ফলে ডেটা স্বয়ংক্রিয়ভাবে **Ascending (ছোট থেকে বড়)** ক্রমে সর্ট হয়ে যায়। **উদাহরণ:** ব্যাংকের কাস্টমার আইডি BST-তে রাখা থাকলে Inorder Traversal চালালেই আইডিগুলো সিরিয়াল অনুযায়ী (যেমন `101, 102, 105...`) পাওয়া যাবে।

> **অন্যান্য অপশনের কাজ:**
> * **Preorder (`Root -> Left -> Right`):** ট্রি-এর কপি তৈরি বা Prefix এক্সপ্রেশন বের করতে কাজে লাগে।
> * **Postorder (`Left -> Right -> Root`):** ট্রি ডিলিট করতে বা Postfix এক্সপ্রেশন বের করতে ব্যবহৃত হয়।
> * **Level order:** BFS-এর মাধ্যমে লেভেল অনুযায়ী নোডগুলো প্রিন্ট করে।

---

<span style="color: #1D4ED8;">**Q90. In the worst case, the number of comparisons in the Insertion sort algorithm is:**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. $n(n+1)$
* B. $n{\log }_{e}n$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. $n(n-1)/2$**</span>
* D. $n(n-1)/4$

> **ব্যাখ্যা:** **Insertion Sort**-এ Worst Case হয় যখন অ্যারে-টি সম্পূর্ণ উল্টো ক্রমে (Descending order) সাজানো থাকে। তখন ২য় এলিমেন্টের জন্য `1`টি, ৩য়টির জন্য `2`টি, ..., এবং $n$-তম এলিমেন্টের জন্য `(n-1)`টি তুলনা (Comparison) করতে হয়। এদের যোগফল $1 + 2 + \dots + (n-1) = \frac{n(n-1)}{2}$। **উদাহরণ:** ৫টি সংখ্যা উল্টো ক্রমে (`5, 4, 3, 2, 1`) থাকলে মোট $5 \times 4 / 2 = 10$ বার তুলনা করতে হবে।

> **অন্যান্য অপশনের কাজ:**
> * **$n(n+1)$ / $n{\log }_{e}n$ / $n(n-1)/4$:** এগুলো Insertion Sort-এর Worst-case তুলনার সঠিক সূত্র নয় (যেখানে $n(n-1)/4$ মূলত Average case-এর কাছাকাছি)।

---

<span style="color: #1D4ED8;">**Q91. ___ method is often used to prove lower bounds in sorting.**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. Recursion tree
* B. Master theorem
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Decision tree**</span>
* D. Dynamic programming

> **ব্যাখ্যা:** যেকোনো **Comparison-based Sorting** অ্যালগরিদম (যেমন Merge Sort, Quick Sort) কমপক্ষে কতগুলো তুলনা ছাড়া কাজ শেষ করতে পারে না—অর্থাৎ তার **Lower Bound ($\Omega(n \log n)$)**—তা গাণিতিকভাবে প্রমাণ করতে **Decision Tree** মডেল ব্যবহার করা হয়। একটি $n$ এলিমেন্টের অ্যারের $n!$ টি সম্ভাব্য বিন্যাসের জন্য বাইনারি ডিসিশন ট্রি-এর উচ্চতা কমপক্ষে $\log_2(n!) = \Omega(n \log n)$ হয়। **উদাহরণ:** তিনটি সংখ্যা $(a, b, c)$ সর্ট করতে কী কী তুলনা (`a < b?`, `b < c?`) করতে হবে তা একটি বাইনারি গাছের মতো ডিসিশন ট্রি এঁকে বোঝা যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Recursion tree & Master theorem:** এগুলো রিকারেন্স রিলেশন (যেমন $T(n) = 2T(n/2) + n$) সমাধান করে টাইম কমপ্লেক্সিটি বের করতে ব্যবহৃত হয়।
> * **Dynamic programming:** অপটিমাইজেশন সমস্যা সমাধানের অ্যালগরিদম ডিজাইন কৌশল।

---

<span style="color: #1D4ED8;">**Q92. Which sorting algorithm below is not comparison based?**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. Merge sort
* B. Heap sort
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Counting sort**</span>
* D. Quick sort

> **ব্যাখ্যা:** **Counting Sort** কোনো দুটি সংখ্যা বড় না ছোট তা তুলনা (`<` বা `>`) না করেই, প্রতিটি সংখ্যা ইনপুটে কতবার আছে তা গুনে (Frequency array) এবং তাদের অবস্থান হিসাব করে লিনিয়ার সময়ে $O(n+k)$ সর্ট করে। তাই এটি একটি **Non-comparison-based** সর্টিং অ্যালগরিদম (Radix Sort ও Bucket Sort-ও এই শ্রেণির)। **উদাহরণ:** কোনো পরীক্ষায় ১০,০০০ শিক্ষার্থীর ০ থেকে ১০০-এর মধ্যে পাওয়া নম্বর সর্ট করতে তুলনার চেয়ে প্রতিটি নম্বর কতজন পেয়েছে তা গুনে সাজানো অনেক দ্রুত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Merge sort, Heap sort, Quick sort:** এগুলো সবই এলিমেন্টগুলোর মধ্যে সরাসরি তুলনা করে সর্ট করে (Comparison-based), তাই এদের টাইম কমপ্লেক্সিটি $\Omega(n \log n)$-এর নিচে নামতে পারে না।

---

<span style="color: #1D4ED8;">**Q93. Which dynamic programming approach starts solving from the smallest sub problems?**</span> *[8. Officer IT-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">2026</span>]*
* A. Greedy approach
* B. Recursive approach
* C. Top-down approach
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Bottom-up approach**</span>

> **ব্যাখ্যা:** Dynamic Programming-এর **Bottom-up approach (Tabulation)** পদ্ধতিতে একদম ক্ষুদ্রতম বেস কেস (Smallest sub-problems) থেকে সমাধান শুরু করে ধাপে ধাপে টেবিল পূরণ করতে করতে মূল বড় সমস্যার সমাধানে পৌঁছানো হয়। এতে রিকার্সন নয়, বরং লুপ (Iteration) ব্যবহার করা হয়। **উদাহরণ:** ফিবোনাচ্চি `F(5)` বের করতে প্রথমে `F(0)=0, F(1)=1` থেকে শুরু করে `F(2), F(3), F(4)` হয়ে `F(5)` বের করা।

> **অন্যান্য অপশনের কাজ:**
> * **Top-down approach (Memoization):** এটি মূল বড় সমস্যা থেকে শুরু করে রিকার্সনের মাধ্যমে ছোট সমস্যায় নামে এবং সমাধানগুলো ক্যাশ/মেমোরিতে সেভ করে রাখে।
> * **Greedy approach:** তাৎক্ষণিক সেরা সিদ্ধান্ত নেয়, সব সাব-প্রবলেম সমাধান করে না।
> * **Recursive approach:** ফাংশন নিজেকে কল করে সমস্যা ভাঙে, যা Memoization ছাড়া DP নয়।

---

<span style="color: #1D4ED8;">**Q94. Which data structure is generally used for implementing recursion?**</span> *[8. Officer IT-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">2026</span>]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Stack**</span>
* B. Queue
* C. List
* D. Array

> **ব্যাখ্যা:** রিকার্সিভ ফাংশন বাস্তবায়নের জন্য সাধারণত **Stack** ডেটা স্ট্রাকচার ব্যবহৃত হয়। প্রতিটি ফাংশন কলের রিটার্ন অ্যাড্রেস ও লোকাল ভেরিয়েবল স্ট্যাকে Push হয় এবং কাজ শেষে LIFO নিয়মে Pop হয়। **উদাহরণ:** প্রোগ্রামে কোনো ফাংশন অতিরিক্ত গভীর হয়ে গেলে যে `Stack Overflow` এরর আসে, তা এই Call Stack পূর্ণ হয়ে যাওয়ার কারণেই হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Queue:** FIFO নিয়মে চলে; সাধারণত প্রিন্টিং কিউ বা BFS-এ ব্যবহৃত হয়।
> * **List / Array:** সাধারণ ডেটা সংগ্রহ ও সংরক্ষণের জন্য ব্যবহৃত হয়, ফাংশন কল ম্যানেজ করার জন্য নয়।

---

<span style="color: #1D4ED8;">**Q95. When sorting an array using randomized quicksort (pivot chosen randomly), what are its average-case and worst-case time complexities?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. $O(n\log n), O(n)$
* B. $O(n\log n), O(n)$
* C. $O(n\log n), O(n)$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. $O(n\log n), O(n^2)$**</span>

> **ব্যাখ্যা:** **Randomized Quicksort**-এ পিভট র‍্যান্ডমলি বেছে নেওয়া হয় যাতে আগে থেকে সর্টেড ইনপুটেও পারফরম্যান্স খারাপ না হয়। এর **Average-case (Expected) টাইম কমপ্লেক্সিটি** হলো $O(n \log n)$। তবে অত্যন্ত দুর্ভাগ্যবশত প্রতিবারই যদি র‍্যান্ডমলি সবচেয়ে ছোট বা সবচেয়ে বড় এলিমেন্ট পিভট হিসেবে নির্বাচিত হয়, তবে **Worst-case টাইম কমপ্লেক্সিটি** তাত্ত্বিকভাবে $O(n^2)$-ই থেকে যায়। **উদাহরণ:** লটারিতে প্রতিবারই সবচেয়ে ছোট নম্বরটি উঠে আসার সম্ভাবনা খুবই কম, তবুও তাত্ত্বিকভাবে অসম্ভব নয়।

> **অন্যান্য অপশনের কাজ:**
> * **A, B, C ($O(n\log n), O(n)$):** কোনো Comparison-based সর্টিং অ্যালগরিদমের Worst-case $O(n)$ হতে পারে না (কারণ Lower Bound হলো $\Omega(n \log n)$)।

---

<span style="color: #1D4ED8;">**Q96. Which of the following correctly describes the Bubble Sort algorithm?**</span> *[9. Senior Officer IT - Octber’2025]*
* A. It repeatedly selects the smallest element and swaps it with the first unsorted element.
* B. It divides the list into halves recursively and merges sorted halves.
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. It repeatedly compares adjacent elements and swaps them if out of order.**</span>
* D. It inserts each element into its correct position in the sorted part of the array.

> **ব্যাখ্যা:** **Bubble Sort** অ্যারের শুরু থেকে শেষ পর্যন্ত পাশাপাশি থাকা (Adjacent) দুটি এলিমেন্টের তুলনা করে; যদি প্রথমটি পরেরটির চেয়ে বড় হয়, তবে তাদের জায়গা বদল (Swap) করে। এভাবে সবচেয়ে বড় এলিমেন্টটি পানির বুদবুদের (Bubble) মতো ভাসতে ভাসতে একদম শেষে চলে যায়। **উদাহরণ:** ক্লাসে শিক্ষার্থীদের উচ্চতা অনুযায়ী দাঁড় করাতে পাশাপাশি দুজনের মধ্যে যে লম্বা তাকে পেছনে পাঠানো।

> **অন্যান্য অপশনের কাজ:**
> * **A:** এটি **Selection Sort**-এর বর্ণনা।
> * **B:** এটি **Merge Sort**-এর বর্ণনা।
> * **D:** এটি **Insertion Sort**-এর বর্ণনা।

---

<span style="color: #1D4ED8;">**Q97. How many swaps are required in bubble sort when N elements are sorted in reverse order?**</span> *[9. Senior Officer IT - Octber’2025]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. $N(N-1)/2$**</span>
* B. $N^2/2$
* C. $N(N-1)$
* D. $N$

> **ব্যাখ্যা:** $N$ টি উপাদান যদি সম্পূর্ণ উল্টো ক্রমে (Reverse order) থাকে, তবে ১ম পাস-এ সবচেয়ে বড় উপাদানটি শেষ প্রান্তে যেতে `N-1` বার সোয়াপ (Swap) হবে, ২য় পাস-এ `N-2` বার, ..., এভাবে শেষ পাস-এ `1` বার সোয়াপ হবে। মোট সোয়াপ সংখ্যা = $(N-1) + (N-2) + \dots + 1 = \frac{N(N-1)}{2}$। **উদাহরণ:** `4, 3, 2, 1` (যেখানে $N=4$) সর্ট করতে মোট $4 \times 3 / 2 = 6$টি সোয়াপ লাগবে।

> **অন্যান্য অপশনের কাজ:**
> * **$N^2/2$, $N(N-1)$, $N$:** এগুলো সোয়াপ সংখ্যার সঠিক গাণিতিক সূত্র নয় (যেখানে $N$ হতে পারে কেবল Comparison count-এর Best case যদি ইতিমধ্যেই সর্টেড থাকে)।

---

<span style="color: #1D4ED8;">**Q98. Which sorting algorithm guarantees $O(n\log n)$ time complexity in the worst case?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*
* A. Quick Sort
* B. Bubble Sort
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Merge Sort**</span>
* D. Insertion Sort

> **ব্যাখ্যা:** **Merge Sort** যেকোনো ইনপুট (সর্টেড, উল্টো বা এলোমেলো)কেই সমান দুই ভাগে ভাগ করে, তাই এর ট্রি-এর গভীরতা সব সময় $\log n$ থাকে এবং প্রতি লেভেলে $n$ টি কাজ হয়। এজন্য Worst-case-এও এটি নিশ্চিতভাবে $O(n \log n)$ সময় নেয়। **উদাহরণ:** বড় ফাইল বা এক্সটার্নাল স্টোরেজের ডেটা সর্ট করার সময় পারফরম্যান্স গ্যারান্টির জন্য Merge Sort ব্যবহৃত হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Quick Sort:** Average-এ $O(n \log n)$ হলেও Worst-case-এ $O(n^2)$ হয়ে যায়।
> * **Bubble Sort & Insertion Sort:** উভয়েরই Worst-case টাইম কমপ্লেক্সিটি $O(n^2)$।

---

<span style="color: #1D4ED8;">**Q99. Which of the following sorting algorithms can be used to sort a random linked list with minimum time complexity?**</span> *[Previous Bank / IT Exam]*
* A. Insertion sort
* B. Quick sort
* C. Heap sort
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. Merge sort**</span>

> **ব্যাখ্যা:** **Linked List**-এ অ্যারের মতো সরাসরি ইনডেক্স দিয়ে (Random access, $O(1)$) যেকোনো জায়গায় যাওয়া যায় না; কেবল পরপর পয়েন্টার ধরে এগোনো যায়। **Merge Sort**-এ কেবল পাশাপাশি নোডের পয়েন্টার পরিবর্তন করেই $O(n \log n)$ সময়ে এবং কোনো অতিরিক্ত অ্যারে স্পেস ছাড়াই ($O(1)$ auxiliary space, রিকার্সন স্ট্যাক বাদে) লিংকড লিস্ট সর্ট করা যায়। **উদাহরণ:** C++ STL-এর `std::list::sort()` বা জাভার লিংকড ডেটা স্ট্রাকচারে Merge Sort ব্যবহার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **Insertion sort:** লিংকড লিস্টে কাজ করলেও Worst-case-এ $O(n^2)$ সময় নেয়।
> * **Quick sort & Heap sort:** এগুলো ভালোভাবে কাজ করার জন্য ইনডেক্সিং বা Random access (যেমন `arr[i]`) প্রয়োজন হয়, যা লিংকড লিস্টে ধীরগতির।

---

<span style="color: #1D4ED8;">**Q100. When a function calls itself directly or indirectly?**</span> *[12. BCC-AP - 2023]*

> **উত্তর:** **Recursion**

> **ব্যাখ্যা:** যখন কোনো ফাংশন নিজের কাজের ভেতর থেকেই **সরাসরি নিজেকে** (Direct Recursion) অথবা অন্য একটি ফাংশনের মাধ্যমে **পরোক্ষভাবে নিজেকে** (Indirect Recursion) পুনরায় কল করে, তখন সেই প্রক্রিয়াকে **Recursion** বলে। অসীম লুপ এড়াতে এতে অবশ্যই একটি **Base Case** (থামার শর্ত) থাকতে হয়। **উদাহরণ:** দুটি আয়না মুখোমুখি ধরলে যেমন একটির ভেতর আরেকটির প্রতিবিম্ব বারবার দেখা যায়, বা $n! = n \times (n-1)!$ হিসাব করা।

---

<span style="color: #1D4ED8;">**Q101. What is the name of the technique in which a function uses multiple copies?**</span> *[12. BCC-AP - 2023]*

> **উত্তর:** **Recursion**

> **ব্যাখ্যা:** রিকার্সিভ ফাংশন যখন প্রতিবার নিজেকে কল করে, তখন Call Stack-এ ওই ফাংশনের নতুন একটি **কপি বা Activation Record (Stack Frame)** তৈরি হয়, যার নিজস্ব লোকাল ভেরিয়েবল ও প্যারামিটার থাকে। এভাবে একটি ফাংশন মেমোরিতে নিজের একাধিক কপি ব্যবহার করে সমস্যা সমাধান করে। **উদাহরণ:** ট্রি ট্রাভার্সালে একই ফাংশন `traverse(node)`-এর একাধিক কপি বাম ও ডান শাখার জন্য আলাদাভাবে মেমোরিতে সচল থাকে।

---

<span style="color: #1D4ED8;">**Q102. In which data structures is recursion used?**</span> *[12. BCC-AP - 2023]*

> **উত্তর:** **Trees (e.g. for traversal), Graphs (e.g. DFS), Divide and Conquer Algorithms, Heaps, etc.**

> **ব্যাখ্যা:** যেসব ডেটা স্ট্রাকচার বা অ্যালগরিদম প্রাকৃতিকভাবেই ছোট ছোট একই ধরনের অংশে বিভক্ত (Self-similar), সেখানে **Recursion** সবচেয়ে বেশি ব্যবহৃত হয়। যেমন: **Tree** (প্রতিটি সাব-ট্রি নিজেই একটি ট্রি), **Graph** (DFS ট্রাভার্সাল), **Heap** (Heapify করা), এবং **Divide & Conquer** অ্যালগরিদম (Merge Sort, Quick Sort)। **উদাহরণ:** কম্পিউটারের একটি ফোল্ডারের ভেতর থাকা সব সাব-ফোল্ডারের ফাইল খুঁজে বের করতে Tree-এর মতো রিকার্সন ব্যবহার করা হয়।

---

<span style="color: #1D4ED8;">**Q103. Which of the following is an example of dynamic programming approach?**</span> *[13. Nuclear Power Plant Company Bangladesh Limited (NPCBL)-2023]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Fibonacci Series**</span>
* B. Tower of Hanoi
* C. Dijkstra Shortest Path
* D. None of the above

> **ব্যাখ্যা:** **Fibonacci Series** (যেমন `F(n) = F(n-1) + F(n-2)`) হলো **Dynamic Programming (DP)**-এর সবচেয়ে সহজ ও ধ্রুপদী উদাহরণ। সাধারণ রিকার্সনে `F(3)` বা `F(2)` বারবার গণনা করা হয় ($O(2^n)$), কিন্তু DP-তে আগের মানগুলো সেভ করে রেখে মাত্র $O(n)$ সময়ে সমাধান করা যায়। **উদাহরণ:** আগের হিসাব করা সংখ্যা খাতায় লিখে রেখে পরের সংখ্যাগুলো দ্রুত যোগ করে বের করা।

> **অন্যান্য অপশনের কাজ:**
> * **Tower of Hanoi:** এটি সাধারণ **Recursion**-এর উদাহরণ (এখানে Overlapping subproblems নেই)।
> * **Dijkstra Shortest Path:** এটি মূলত **Greedy Algorithm**-এর একটি ক্লাসিক উদাহরণ (যদিও Bellman-Ford DP ব্যবহার করে)।

---

<span style="color: #1D4ED8;">**Q104. Which of the following sorting algorithms is a divide and conquer algorithm?**</span> *[13. Nuclear Power Plant Company Bangladesh Limited (NPCBL)-2023]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Merge sort**</span>
* B. Bubble sort
* C. Insertion sort
* D. Counting sort

> **ব্যাখ্যা:** **Merge Sort** প্রথমে অ্যারেটিকে অর্ধেক করে দুভাগে ভাগ করে (Divide), প্রতিটি ভাগকে রিকার্সিভলি সর্ট করে (Conquer) এবং শেষে সর্টেড অংশ দুটিকে একত্র করে (Combine/Merge)। তাই এটি **Divide and Conquer** অ্যালগরিদম। **উদাহরণ:** পরীক্ষার ১০০০টি খাতা ১০ জন শিক্ষকের মধ্যে ভাগ করে দিয়ে প্রত্যেকের সর্ট করা অংশ একসাথে সাজিয়ে ফেলা।

> **অন্যান্য অপশনের কাজ:**
> * **Bubble sort & Insertion sort:** এগুলো ইনক্রিমেন্টাল বা সাধারণ তুলনামূলক অ্যালগরিদম, Divide & Conquer নয়।
> * **Counting sort:** এটি Non-comparison-based লিনিয়ার সর্টিং অ্যালগরিদম।

---

<span style="color: #1D4ED8;">**Q105. Which of the following algorithm can not be designed without recursion?**</span> *[14. Assistant Maintenance Engineer (Multiple Ministry)]*
* A. Fibonacci series
* B. Tower of Hanoi
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. None**</span>
* D. Both

> **ব্যাখ্যা:** কম্পিউটার বিজ্ঞানের মূলনীতি অনুযায়ী, যেকোনো রিকার্সিভ অ্যালগরিদমকেই **Iteration (Loop) এবং নিজস্ব Stack** ব্যবহার করে নন-রিকার্সিভ উপায়ে লেখা সম্ভব। তাই Fibonacci Series বা Tower of Hanoi—কোনোটিই রিকার্সন ছাড়া অসম্ভব নয়; অর্থাৎ সঠিক উত্তর **None**। **উদাহরণ:** আমরা ফিবোনাচ্চি খুব সহজেই সাধারণ `for` লুপ দিয়ে করতে পারি, এবং Tower of Hanoi-ও ম্যানুয়াল Stack বা বিট-ম্যানিপুলেশন লুপ দিয়ে করা যায়।

> **অন্যান্য অপশনের কাজ:**
> * **Fibonacci series / Tower of Hanoi / Both:** এগুলো রিকার্সন দিয়ে সহজে লেখা যায় ঠিকই, কিন্তু রিকার্সন ছাড়াও লুপ/স্ট্যাক দিয়ে ডিজাইন করা সম্ভব।

---

<span style="color: #1D4ED8;">**Q106. If we have a very small amount of additional memory, but a large number of items to sort, which of the following sorting algorithm should we use?**</span> *[14. Assistant Maintenance Engineer (Multiple Ministry)]*
* A. Merge sort
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Heap sort**</span>
* C. Bubble sort
* D. Bogo sort

> **ব্যাখ্যা:** যখন বিশাল সংখ্যক ডেটা সর্ট করতে হবে কিন্তু অতিরিক্ত মেমোরি (RAM) খুব কম থাকবে, তখন **Heap Sort** সবচেয়ে ভালো সমাধান। কারণ এটি একটি **In-place** সর্টিং অ্যালগরিদম যার Space Complexity মাত্র $O(1)$ এবং সব ক্ষেত্রেই Time Complexity $O(n \log n)$। **উদাহরণ:** কম মেমোরির একটি এমবেডেড ডিভাইস বা এটিএম মেশিনে বড় ডেটা সেট দ্রুত সর্ট করা।

> **অন্যান্য অপশনের কাজ:**
> * **Merge sort:** দ্রুত হলেও এর $O(n)$ অতিরিক্ত মেমোরি লাগে, যা কম মেমোরিতে সমস্যা তৈরি করে।
> * **Bubble sort:** কম মেমোরি ($O(1)$) নিলেও এর সময় লাগে $O(n^2)$, যা বড় ডেটার জন্য প্রচণ্ড ধীর।
> * **Bogo sort:** এটি এলোমেলোভাবে শাফল করে সর্ট হওয়ার আশা করে; এর গড় সময় $O((n+1)!)$, যা বাস্তবে অকার্যকর।

---

<span style="color: #1D4ED8;">**Q107. Which of the following is not an in-place algorithm?**</span> *[1. AP’2021 - Combined Bank]*
* A. Insertion sort
* B. Selection sort
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Merge sort**</span>
* D. Heap sort

> **ব্যাখ্যা:** যে সর্টিং অ্যালগরিদমগুলো ডেটা সর্ট করতে প্রদত্ত অ্যারের বাইরে উল্লেখযোগ্য কোনো অতিরিক্ত মেমোরি নেয় না (মাত্র $O(1)$ বা $O(\log n)$ নেয়), তাদের **In-place** বলে। কিন্তু **Merge Sort**-এ দুটি অর্ধেক অংশ মার্জ করে রাখার জন্য মূল ডেটার সমান অর্থাৎ **$O(n)$** অতিরিক্ত অ্যারে প্রয়োজন হয়, তাই এটি **In-place নয়**। **উদাহরণ:** একটি টেবিলের বই সাজাতে যদি পাশের আরেকটি খালি টেবিল ব্যবহার করতে হয়, তবে তা In-place নয় (Merge Sort)।

> **অন্যান্য অপশনের কাজ:**
> * **Insertion sort, Selection sort, Heap sort:** এগুলো সবই মূল অ্যারের ভেতরেই সোয়াপ করে সর্ট করে ($O(1)$ অতিরিক্ত স্পেস), তাই এগুলো In-place অ্যালগরিদম।

---

<span style="color: #1D4ED8;">**Q108. The minimum number of comparisons required to determine if an integer appears more than n/2 times in a sorted array of n integers is:**</span> *[1. AP’2021 - Combined Bank]*
* A. O(n)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. O(log n)**</span>
* C. $O(\log^* n)$
* D. O(1)

> **ব্যাখ্যা:** যেহেতু অ্যারেটি আগে থেকেই **Sorted**, তাই কোনো সংখ্যা $x$ যদি $n/2$ বারের বেশি থাকে, তবে সেটি অবশ্যই অ্যারের মাঝখানের ইনডেক্স (`n/2`)-এ থাকবে। এখন **Binary Search** ব্যবহার করে $O(\log n)$ সময়ে সংখ্যাটি প্রথম কোথায় শুরু হয়েছে তা খুঁজে বের করে `first_index + n/2` ইনডেক্সের সাথে মিলালেই বোঝা যায় এটি $n/2$ বারের বেশি আছে কি না। **উদাহরণ:** ১ কোটি সর্টেড ডেটার মধ্যে কোনো একটি সংখ্যা অর্ধেকের বেশিবার আছে কি না তা মাত্র ~২৪টি তুলনাতেই ($O(\log n)$) বের করা সম্ভব।

> **অন্যান্য অপশনের কাজ:**
> * **O(n):** লিনিয়ার সার্চে পুরো অ্যারে স্ক্যান করলে লাগে, যা অপটিমাল নয়।
> * **$O(\log^* n)$ / O(1):** শুধু মাঝখানের এলিমেন্ট দেখেই তা কতবার আছে তা নিশ্চিত হওয়া যায় না, তাই $O(1)$-এ সম্ভব নয়।

---

<span style="color: #1D4ED8;">**Q109. Given a sequence, S = {1, 2, 3, 8, 15, 10}; which of the following algorithms will be the fastest to sort this sequence in ascending order?**</span> *[20. AP- September’2020]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Bubble sort**</span>
* B. Merge sort
* C. Quick sort
* D. Heap sort

> **ব্যাখ্যা:** প্রদত্ত সিকোয়েন্স `{1, 2, 3, 8, 15, 10}` প্রায় সম্পূর্ণ সর্টেড (Nearly sorted)—শুধু `15` ও `10` উল্টো আছে। অপ্টিমাইজড **Bubble Sort** (যেখানে কোনো সোয়াপ না হলে লুপ থেমে যায়) প্রথম পাস-এ `15` ও `10` সোয়াপ করবে এবং দ্বিতীয় পাস-এ কোনো সোয়াপ না পেয়ে $O(n)$ সময়েই থেমে যাবে। **উদাহরণ:** ব্যাংকের প্রায় সাজানো একটি ফাইলের স্তূপে শুধু শেষ দুটি ফাইল অদলবদল থাকলে ওপর থেকে একবার চোখ বুলিয়ে (Bubble Sort) ঠিক করে ফেলা সবচেয়ে দ্রুত।

> **অন্যান্য অপশনের কাজ:**
> * **Merge sort & Heap sort:** ডেটা প্রায় সর্টেড হলেও এরা সম্পূর্ণ $O(n \log n)$ ধাপই চালায়।
> * **Quick sort:** প্রায় সর্টেড ডেটায় সাধারণ পিভট নিলে এর পারফরম্যান্স বরং খারাপ হয়ে $O(n^2)$-এর দিকে যেতে পারে।

---

<span style="color: #1D4ED8;">**Q110. Which of the following algorithm implementations is similar to that of an insertion sort?**</span> *[24. Officer(IT)- Sonali & Janata - 2020]*
* A. Binary heap
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Quick sort**</span>
* C. Merge sort
* D. Radix sort

> **ব্যাখ্যা:** *(নোট: সরকারি ব্যাংকের এই পরীক্ষার অফিসিয়াল উত্তরমালায় **Quick sort** দেওয়া হয়েছিল; তবে তাত্ত্বিকভাবে **Binary heap**-এ নতুন উপাদান ইনসার্ট করার প্রক্রিয়া Insertion sort-এর মতোই উপাদান শিফট করে সঠিক স্থানে বসায়।)* Quick Sort-এর ক্ষেত্রে পার্টিশন ও ইন-প্লেস সোয়াপিংয়ের বিষয়টি অনেক সময় Insertion Sort-এর সাথে তুলনা করা হয়, আবার ছোট সাব-অ্যারেতে Quick Sort ভেতরে Insertion Sort ব্যবহার করে (যেমন Introsort)। **উদাহরণ:** হিপ বা সর্টিংয়ে নতুন ডেটা ঢোকানোর সময় পূর্বের ডেটার সাথে তুলনা করে সঠিক জায়গায় বসানো।

> **অন্যান্য অপশনের কাজ:**
> * **Binary heap:** ট্রি-ভিত্তিক Priority Queue কাঠামো, যেখানে উপাদান যোগ করতে `Sift-up` (Insertion sort-এর মতো তুলনা ও শিফট) ব্যবহৃত হয়।
> * **Merge sort:** নতুন মেমোরি নিয়ে দুটি সর্টেড লিস্ট মার্জ করে।
> * **Radix sort:** সংখ্যাকে ডিজিট অনুযায়ী বাকেটে ভাগ করে সর্ট করে।

---

<span style="color: #1D4ED8;">**Q111. Randomized quicksort is an extension of quicksort where the pivot is chosen randomly. What is the worst case complexity of sorting n numbers using randomized quicksort?**</span> *[26. Combined Bank — Sonali & Janata Bank Officer (IT/ICT) - 2019 (Exam Taker: AUST)]*
* A. O(n)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. $O(n^2)$**</span>
* C. O(n log n)
* D. O(n!)

> **ব্যাখ্যা:** Randomized Quicksort-এ পিভট র‍্যান্ডমলি নেওয়া হলেও এর **Worst-case Time Complexity** হলো **$O(n^2)$** (যদি প্রতিবারই সবচেয়ে ছোট বা বড় মানটি পিভট হিসেবে আসে)। *(নোট: অনেক পরীক্ষার প্রশ্নের উত্তরমালায় ভুলবশত Average/Expected case-কে ধরে `C. O(n log n)` উত্তর হিসেবে নেওয়া হয়, কিন্তু তাত্ত্বিকভাবে সঠিক উত্তর $O(n^2)$।)* **উদাহরণ:** র‍্যান্ডম পিভট নেওয়া অনেকটা চোখ বন্ধ করে কার্ড টানার মতো—গড়ে ভালো ফল ($O(n \log n)$) দিলেও সব সময় খারাপ কার্ড আসার ঝুঁকি ($O(n^2)$) তাত্ত্বিকভাবে শূন্য নয়।

> **অন্যান্য অপশনের কাজ:**
> * **O(n):** এটি Comparison-based সর্টিংয়ের জন্য অসম্ভব।
> * **O(n log n):** এটি Randomized Quicksort-এর Average/Expected-case কমপ্লেক্সিটি, Worst-case নয়।
> * **O(n!):** এটি Bogo Sort বা সব পারমুটেশন চেক করার কমপ্লেক্সিটি।

---

<span style="color: #1D4ED8;">**Q112. Quicksort can be categorized as:**</span> *[Previous Bank / IT Exam]*
* A. Brute force technique
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Divide and conquer**</span>
* C. Greedy algorithm
* D. Dynamic programming

> **ব্যাখ্যা:** **Quicksort** একটি **Divide and Conquer** অ্যালগরিদম। এটি অ্যারে-কে একটি পিভটের সাপেক্ষে দুটি ছোট সাব-অ্যারেতে ভাগ করে (Divide) এবং রিকার্সিভলি প্রতিটি অংশকে আলাদাভাবে সর্ট করে (Conquer)। **উদাহরণ:** একটি বড় প্রজেক্টের কাজকে মাঝামাঝি ভাগ করে দুটি টিমকে দিয়ে আলাদাভাবে শেষ করানো।

> **অন্যান্য অপশনের কাজ:**
> * **Brute force technique:** কোনো চালাকি বা ভাগ না করে সরাসরি সব সম্ভাবনা পরীক্ষা করে (যেমন Bubble Sort বা Selection Sort)।
> * **Greedy algorithm:** প্রতি ধাপে তাৎক্ষণিক সেরা অপশন বেছে নেয় (যেমন Dijkstra)।
> * **Dynamic programming:** সাব-প্রবলেমের রেজাল্ট সেভ করে রেখে পুনরায় ব্যবহার করে।

---

<span style="color: #1D4ED8;">**Q113. The complexity of Bubble sort algorithm is -------------**</span> *[28. Combined Bank — Assistant Maintenance Engineer MCQ Test - 30-11-2018 (Exam Taker : AUST)]*
* A. O(n)
* B. O(log n)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. $O(n^2)$**</span>
* D. O(n log n)

> **ব্যাখ্যা:** **Bubble Sort**-এ দুটি নেস্টেড লুপ (Nested Loop) থাকে—বাইরের লুপটি $n$ বার এবং ভেতরের লুপটি গড়ে $n/2$ বার চলে। তাই এর Average ও Worst-case টাইম কমপ্লেক্সিটি হলো **$O(n^2)$**। **উদাহরণ:** ১০টি সংখ্যা সর্ট করতে প্রায় $10^2 = 100$ টি অপারেশন লাগলে ১০০০টির জন্য $1000^2 = 10,00,000$ অপারেশন লাগবে।

> **অন্যান্য অপশনের কাজ:**
> * **O(n):** এটি কেবল অপ্টিমাইজড Bubble Sort-এর Best-case (যখন ডেটা আগে থেকেই সর্টেড থাকে)।
> * **O(log n):** এটি Binary Search-এর টাইম কমপ্লেক্সিটি।
> * **O(n log n):** এটি Merge Sort বা Heap Sort-এর টাইম কমপ্লেক্সিটি।

---

<span style="color: #1D4ED8;">**Q114. Which of these data types is used by operating system to manage the Recursion in Java?**</span> *[29. Combined Bank — Senior Officer (IT/ICT) MCQ Test - 31-11-2018 (Exam Taker: DU)]*
* A. Array
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. Stack**</span>
* C. Queue
* D. Tree

> **ব্যাখ্যা:** Java (এবং C, C++, Python-সহ প্রায় সব প্রোগ্রামিং ভাষা)-তে অপারেটিং সিস্টেম ও JVM (Java Virtual Machine) রিকার্সন ম্যানেজ করার জন্য **Stack (Call Stack)** ব্যবহার করে। প্রতিটি রিকার্সিভ কল স্ট্যাকের ওপরে জমা হয় এবং শেষ হলে ওপর থেকে মুছে যায়। **উদাহরণ:** জাভা প্রোগ্রামে বেস কেস ছাড়া রিকার্সন চালালে JVM `java.lang.StackOverflowError` থ্রো করে।

> **অন্যান্য অপশনের কাজ:**
> * **Array:** নির্দিষ্ট আকারের ইনডেক্সভিত্তিক ডেটা রাখতে ব্যবহৃত হয়।
> * **Queue:** FIFO ভিত্তিতে কাজ শিডিউলিং বা বাফারিংয়ের জন্য ব্যবহৃত হয়।
> * **Tree:** হায়ারার্কিক্যাল ডেটা (যেমন ডিরেক্টরি বা ডম ট্রি) সংরক্ষণে ব্যবহৃত হয়।

---
