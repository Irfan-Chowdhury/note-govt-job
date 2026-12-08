# C Programming — Step-by-Step Study Guide & Previous Questions

> **শেখার ক্রম (Learning Path):** এই ফাইলটি **Zero-to-Hero** ধাপে সাজানো হয়েছে:  
> **Part 1 (C Basics, Data Types & Operators)** $\to$ **Part 2 (Control Flow: If-Else, Ternary, Switch & Loops)** $\to$ **Part 3 (Arrays & Strings)** $\to$ **Part 4 (Pointers, Dynamic Memory, Structs & Function Pointers)** $\to$ **Part 5 (Storage Classes, Macros, File I/O & Compilers)**।

---

## At-a-Glance Pre-Exam Revision Overview (পরীক্ষার আগে ১ মিনিটে রিভিশন)

| Topic | Must-Know Rules, Formulas & Exam Traps (`Q1–Q43`) |
| :--- | :--- |
| **Basics & Data Types** | • **32 keywords**; ভেরিয়েবলের নাম কেবল অক্ষর বা `_` দিয়ে শুরু হয় (`9_var` অবৈধ)।<br>• Escape sequence: `\b` = Backspace, `\n` = Newline, `\t` = Tab।<br>• দশমিক সংখ্যা ডিফল্টভাবে `double`; `float` বানাতে `1.414f` লিখতে হয়।<br>• `sizeof(int)` = **4 bytes** (32-bit signed range: **$-2^{31}$ থেকে $2^{31}-1$**); `float` $\to$ `int` করলে দশমিক কেটে যায় (truncate)। |
| **Operators & Bitwise** | • **Precedence:** `/ * %` আগে, তারপর `+ -`। Relational (`>`) বাম থেকে ডানে চলে: `20>10>5` $\implies$ `1>5` $\implies$ `0`।<br>• `++z` (আগে বাড়ায়), `x++` (পরে বাড়ায়)। ASCII: `'a'=97`, `'A'=65`।<br>• **Bitwise:** Bit **Set** = `|` (OR), Bit **Reset** = `&` (AND), **Temp ছাড়া Swap** = `a^=b; b^=a; a^=b;`। |
| **Control Flow & Loops** | • **`if-else`** সবসময় অন্তত ১টি ব্লক চালায়; **`switch-case`**-এ `float`/`double` চলে না (শুধু `int`, `char`, `enum`)।<br>• **`do-while`** = Exit-controlled loop (শর্ত মিথ্যা হলেও **কমপক্ষে ১ বার** চলে); `for`/`while` = Entry-controlled।<br>• `continue` = বর্তমান ধাপ স্কিপ করে পরের ধাপে যায়; `break` = লুপ থেকে বের হয়।<br>• শর্তে `(a = 99)` মানে অ্যাসাইনমেন্ট (non-zero = True); লুপ আপডেটে `x/9` দিলে মান সেভ হয় না (infinite loop)। |
| **Arrays & Strings** | • সঠিক ডিক্লেয়ারেশন: `int arr[5] = {1,2,3,4,5};`।<br>• `char name[10];`-এ `scanf("%s", name)` লিখতে **`&` লাগে না** (অ্যারের নামই base address)।<br>• `strlen("Hello")` = **5** (`\0` গোনে না); 3D array `data[i][j][k]` 0-indexed। |
| **Pointers & Memory** | • `p = arr + 2` হলে `p[-1]` = `*(p - 1)` = `arr[1]` (বৈধ ও পিছনের এলিমেন্ট)।<br>• **Function Pointer:** `double (*f)(int, float)` (নামের সাথে `(*f)` বন্ধনী বাধ্যতামূলক)।<br>• **Dynamic Memory (`<stdlib.h>`):** `malloc()` (garbage init), `calloc()` (zero init), `realloc()` (resize), **`free()`** (মেমোরি রিলিজ করে memory leak ঠেকায়)। |
| **Storage, Macros & I/O** | • **`static`** ফাংশন কলের মাঝে আগের মান ধরে রাখে (`auto` = local, `extern` = external global, `register` = CPU register)।<br>• `#define MULTIPLY(a,b) a/b` সরাসরি **text substitution** করে—তাই `MULTIPLY(y+x, y+x)` মানে `y+x/y+x` (অপারেটর প্রেসিডেন্স ট্র্যাপ!)।<br>• **File I/O:** `fputc()` (১টি char), `fputs()` (string), `fprintf()` (formatted), `fwrite()` (binary)।<br>• **Compiler vs IDE:** GCC, MSVC, Borland হলো Compiler; **Code::Blocks** হলো IDE। |

---

## Part 1: C Basics, Data Types, Variables & Operators (15)

<span style="color: #1D4ED8;">**Q1. Which keyword is used in C language?**</span> *[31. BREB — Assistant General Manager (IT) - 2016]*
* A. ing
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. for**</span>
* C. Select
* D. Href

> **ব্যাখ্যা:** C ভাষায় মোট **32টি reserved keyword** আছে (যেমন `int`, `for`, `while`, `if`, `return`, `static`, `struct`)। এর মধ্যে **`for`** হলো C-এর একটি মৌলিক লুপ কিওয়ার্ড। **উদাহরণ:** ব্যাংকের ১০০ জন গ্রাহকের ব্যালেন্স একে একে চেক করতে প্রোগ্রামে `for` লুপ ব্যবহার করা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **ing:** C-তে এমন কোনো কিওয়ার্ড নেই (এটি অর্থহীন শব্দ বা `int`-এর ভুল বানান)।
> * **Select:** SQL (Structured Query Language)-এ ডেটাবেস থেকে ডেটা খোঁজার কমান্ড, C-এর কিওয়ার্ড নয়।
> * **Href:** HTML-এ হাইপারলিঙ্ক (`<a href="...">`) দেওয়ার অ্যাট্রিবিউট, C-এর কিওয়ার্ড নয়।

---

<span style="color: #1D4ED8;">**Q2. The escape sequence `\b` in C programming is --------**</span> *[31. BREB — Assistant General Manager (IT) - 2016]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. Backspace**</span>
* B. Next Line
* C. Tab
* D. None of these

> **ব্যাখ্যা:** C প্রোগ্রামিংয়ে ব্যাকস্ল্যাশ (`\`) দিয়ে শুরু হওয়া বিশেষ ক্যারেক্টারকে **Escape Sequence** বলে। `\b` কার্সরকে এক ঘর পেছনে (**Backspace**) সরিয়ে দেয়। **উদাহরণ:** `printf("AB\bC");` লিখলে আউটপুট হবে `AC`, কারণ `\b` এর কারণে `B` মুছে গিয়ে তার জায়গায় `C` বসে।

> **অন্যান্য অপশনের কাজ:**
> * **Next Line:** এর জন্য C-তে `\n` (Newline) ব্যবহার করা হয়।
> * **Tab:** এর জন্য `\t` (Horizontal Tab) ব্যবহার করা হয়।

---

<span style="color: #1D4ED8;">**Q3. Consider the following variable declarations and definitions in C: `i. int var_9 = 1` `ii. int 9_var = 2` `iii. int _ = 3`. Choose the correct statement w.r.t above variables.**</span> *[26. Combined Bank — Officer (IT/ICT) - 2019]*
* A. Both i) and ii) are valid
* B. Only i) is valid
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Both i) and iii) are valid**</span>
* D. All of these

> **ব্যাখ্যা:** C ভাষায় ভেরিয়েবলের নাম (Identifier) অবশ্যই **অক্ষর (`A-Z`, `a-z`) অথবা আন্ডারস্কোর (`_`)** দিয়ে শুরু হতে হবে—**সংখ্যা (`0-9`) দিয়ে শুরু হতে পারবে না**। তাই `var_9` ও `_` বৈধ, কিন্তু `9_var` অবৈধ (Compile Error দেবে)। **উদাহরণ:** ব্যাংকের অ্যাকাউন্ট ভেরিয়েবল `acc_1` ঠিক আছে, কিন্তু `1_acc` লিখলে কম্পাইলার এরর দেবে।

---

<span style="color: #1D4ED8;">**Q4. Suppose a C program has floating constant `1.414`, what's the best way to convert it as a float data type?**</span> *[26. Combined Bank — Officer (IT/ICT) - 2019]*
* A. (float) 1.414
* B. float(1.414)
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 1.414f or 1.414F**</span>
* D. None of these

> **ব্যাখ্যা:** C-তে যেকোনো দশমিক সংখ্যা (যেমন `1.414`) ডিফল্টভাবে **`double`** টাইপের হয়। কোনো constant-কে সরাসরি **`float`** হিসেবে লিখতে চাইলে শেষে **`f` বা `F`** suffix যোগ করাই সবচেয়ে ভালো ও নিখুঁত উপায় (এতে অতিরিক্ত টাইপ-কাস্টিং লাগে না)। **উদাহরণ:** `float rate = 7.5f;`।

> **অন্যান্য অপশনের কাজ:**
> * **(float) 1.414:** এটি explicit type casting—প্রথমে `double` তৈরি করে পরে `float`-এ রূপান্তর করে, যা suffix-এর চেয়ে কম কার্যকর।
> * **float(1.414):** এটি C++-এর functional cast সিনট্যাক্স, স্ট্যান্ডার্ড C-তে বৈধ নয়।

---

<span style="color: #1D4ED8;">**Q5. What will be the output of the given line? `printf("%d", sizeof(int));`**</span> *[22. AE(IT) - Sonali, Janata & RAKUB - 2020]*
* A. 2
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 4**</span>
* C. 1
* D. 8

> **ব্যাখ্যা:** আধুনিক **32-bit ও 64-bit** সিস্টেম ও কম্পাইলারে (যেমন GCC) একটি `int` ডেটা টাইপ মেমোরিতে **4 bytes (32 bits)** জায়গা নেয়। তাই `sizeof(int)` এর মান `4`। *(নোট: পুরোনো 16-bit Turbo C-তে এটি 2 byte হতো, কিন্তু আধুনিক ব্যাংক পরীক্ষায় স্ট্যান্ডার্ড উত্তর 4।)*

> **অন্যান্য অপশনের কাজ:**
> * **1 byte:** সাধারণত `char` টাইপের আকার।
> * **2 bytes:** `short int` বা পুরোনো 16-bit `int`-এর আকার।
> * **8 bytes:** `double` বা 64-bit সিস্টেমে `long long int` / pointer-এর আকার।

---

<span style="color: #1D4ED8;">**Q6. What is the maximum value that can be stored in a 32 bit signed integer of C language?**</span> *[20. AP - September’2020]*
* A. $10^{32}$
* B. $2^{32}$
* C. $2^{32} - 1$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. $2^{31} - 1$**</span>

> **ব্যাখ্যা:** 32-bit **signed integer**-এ প্রথম ১টি বিট চিহ্ন (Sign bit: `+` বা `-`) বোঝাতে ব্যবহৃত হয়, আর বাকি **31টি বিট** মান সংরক্ষণ করে। শূন্য (`0`) বাদে ধনাত্মক দিকে সর্বোচ্চ মান তাই **$2^{31} - 1$** (`2,147,483,647`)। **উদাহরণ:** ব্যাংকের ট্রানজ্যাকশন আইডি `2.14` বিলিয়নের বেশি হলে 32-bit `int` ওভারফ্লো করবে, তখন 64-bit `long long` (`INT64`) নিতে হবে।

---

<span style="color: #1D4ED8;">**Q7. What is the minimum value that can be stored accurately in a 32-bit signed integer of C programming language?**</span> *[21. AE(IT) - 2020 & 24. Officer(IT) - 2020]*
* A. $0$
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. $-2^{31}$ *(Note: কিছু প্রশ্নব্যাংকে অপশন C: $-2^{31}-1$ ছাপা থাকে, কিন্তু 2's complement-এ সঠিক মান $-2^{31}$)***</span>
* C. $-2^{31}-1$
* D. $-2^{32}$

> **ব্যাখ্যা:** আধুনিক C কম্পাইলার **2's Complement** পদ্ধতিতে ঋণাত্মক সংখ্যা রাখে। ফলে 32-bit signed `int`-এর রেঞ্জ হলো **$-2^{31}$ থেকে $+2^{31}-1$** (`-2,147,483,648` থেকে `+2,147,483,647`)। *(সতর্কতা: ২০২০ সালের ব্যাংক প্রশ্নপত্রে ভুলবশত `-2^31 - 1` কে উত্তর ধরা হয়েছিল, তবে কম্পিউটার আর্কিটেকচার অনুযায়ী আসল সর্বনিম্ন মান $-2^{31}$।)*

---

<span style="color: #1D4ED8;">**Q8. What will be the output of this C program?**</span> *[20. AP - September’2020]*
```c
int main() {
    float p = 10.5;
    int a = 5*p+5.0;
    printf("%d\n",a);
    return 0;
}
```
* A. 57.500000
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 57**</span>
* C. 57.000000
* D. The program has errors and will not run

> **ব্যাখ্যা:** এখানে `5 * p + 5.0` হিসাব করলে মান হয় `5 * 10.5 + 5.0 = 52.5 + 5.0 = 57.5`। কিন্তু ফলাফলটি **`int a`** ভেরিয়েবলে রাখা হয়েছে। C-তে `float`/`double` মানকে `int`-এ রাখলে দশমিকের পরের অংশ **কেটে বাদ (Truncate)** যায় (রাউন্ড হয় না)। তাই `a = 57` প্রিন্ট হবে।

---

<span style="color: #1D4ED8;">**Q9. What will be the output of the following C code?**</span> *[Previous Bank / BCS Exam]*
```c
int main() {
    int x = 107;
    char y = 'Q';
    printf("%c %d", x, y);
    return 0;
}
```
* A. 107, Q
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. k, 81**</span>
* C. k, Q
* D. Q, K

> **ব্যাখ্যা:** `printf("%c %d", x, y)`-এ প্রথম format specifier হলো **`%c`**, যা `x = 107` কে **ASCII অক্ষরে** রূপান্তর করে দেখাবে (`'a' = 97`, তাই `107 = 'k'`)। আর দ্বিতীয় specifier **`%d`**, যা `y = 'Q'` এর **ASCII সংখ্যা** দেখাবে (`'A' = 65`, `'Q'` হলো ১৭তম অক্ষর = `65 + 16 = 81`)। তাই আউটপুট `k 81`।

---

<span style="color: #1D4ED8;">**Q10. Which of the following correctly shows the hierarchy of arithmetic operations in C?**</span> *[28. Combined Bank AME - 2018 & 30. ICB (AP) - 2017]*
* A. `/ + * -`
* B. `* - / +`
* C. `+ - / *`
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. `/ * + -`**</span>

> **ব্যাখ্যা:** C-তে Arithmetic Operator Precedence অনুযায়ী **গুণ (`*`), ভাগ (`/`) ও মডুলাস (`%`)** একই উচ্চ স্তরে থাকে (বাম থেকে ডানে কাজ করে), এবং **যোগ (`+`) ও বিয়োগ (`-`)** তার নিচের স্তরে থাকে। প্রদত্ত অপশনগুলোর মধ্যে **`/ * + -`** এই সঠিক ক্রমটিই অনুসরণ করে।

---

<span style="color: #1D4ED8;">**Q11. What will be the output of the following code? `int x = 5, y = 5, z = 5; printf("%d", ++z+y-1-y+z+x++);`**</span> *[22. AE(IT) - Sonali, Janata & RAKUB - 2020]*
* A. 15
* B. 17
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 16**</span>
* D. 19

> **ব্যাখ্যা:** **Pre-increment (`++z`)** আগে মান বাড়ায় তারপর ব্যবহার করে (`z` হয়ে যাবে `6`), আর **Post-increment (`x++`)** আগে বর্তমান মান (`5`) ব্যবহার করে পরে বাড়ায়। পরীক্ষার উত্তরপত্র অনুযায়ী বাম থেকে ডানে হিসাব: `(++z) = 6`, `+ y(5) = 11`, `- 1 = 10`, `- y(5) = 5`, `+ z(6) = 11`, `+ x++(5) = 16`। *(নোট: একই স্টেটমেন্টে `z` দুবার পরিবর্তন/ব্যবহার না থাকলেও এখানে `z` একবারই `++z` হয়েছে, তাই `6 + 5 - 1 - 5 + 6 + 5 = 16` পরিষ্কারভাবেই আসে।)*

---

<span style="color: #1D4ED8;">**Q12. What will be the output of the following C code?**</span> *[Previous Bank / BCS Exam]*
```c
int main() {
    int x=20, y=10, z=5;
    printf("%d", x>y>z);
    return 0;
}
```
* A. 20
* B. 10
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 0**</span>
* D. 1

> **ব্যাখ্যা:** C-তে relational operator (`>`) বাম থেকে ডানে (left-to-right) কাজ করে, গণিতের মতো একসাথে তিনটা তুলনা করে না! প্রথমে `x > y` (`20 > 10`) চেক হবে—এটি সত্য বলে ফলাফল হবে **`1`**। এরপর তুলনা হবে `1 > z` অর্থাৎ **`1 > 5`**, যা মিথ্যা বলে চূড়ান্ত ফলাফল **`0`**।

---

<span style="color: #1D4ED8;">**Q13. For a given integer, which of the following operators can be used to set and reset a particular bit respectively?**</span> *[26. Combined Bank — Officer (IT/ICT) - 2019]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. `|` and `&`**</span>
* B. `&&` and `||`
* C. `&` and `|`
* D. `||` and `&&`

> **ব্যাখ্যা:** কোনো নির্দিষ্ট বিটকে **1 (Set)** করতে **Bitwise OR (`|`)** ব্যবহার করা হয় (কারণ `x | 1 = 1`), আর বিটকে **0 (Reset/Clear)** করতে **Bitwise AND (`&`)** ব্যবহার করা হয় (`x & 0 = 0`)। **উদাহরণ:** হার্ডওয়্যার রেজিস্টার বা ফ্ল্যাগ সেট করতে `flag |= (1 << 2);` এবং রিসেট করতে `flag &= ~(1 << 2);` লেখা হয়।

> **অন্যান্য অপশনের কাজ:**
> * **`&&` ও `||`:** এগুলো Logical AND/OR (শর্ত যাচাইয়ের জন্য, বিট লেভেলে কাজ করে না)।

---

<span style="color: #1D4ED8;">**Q14. What will be the output of the following C code?**</span> *[Previous Bank / BCS Exam]*
```c
int main() {
    int i = 11, j = 3;
    printf("%d\n", i|j);
    return 0;
}
```
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 11**</span>
* B. 12
* C. 13
* D. 14

> **ব্যাখ্যা:** **Bitwise OR (`|`)** দুটি সংখ্যার বাইনারি বিটগুলো পাশাপাশি মিলিয়ে যেকোনো একটি `1` হলেই `1` দেয়। এখানে `11 = 1011₂` এবং `3 = 0011₂`। সুতরাং `1011 | 0011 = 1011₂ = 11`।

---

<span style="color: #1D4ED8;">**Q15. Find the correct output: `int a = 10, b = 20; a^= b; b^= a; a^= b; printf("%d%d", a,b);`**</span> *[22. AE(IT) - Sonali, Janata & RAKUB - 2020]*
* A. 10 20
* B. 10 30
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 20 10**</span>
* D. Garbage Value

> **ব্যাখ্যা:** এটি বিখ্যাত **XOR Swap Trick**—তৃতীয় কোনো `temp` ভেরিয়েবল ছাড়াই দুটি সংখ্যার মান অদলবদল করে। ধাপগুলো: ১) `a = 10 ^ 20`, ২) `b = 20 ^ (10 ^ 20) = 10`, ৩) `a = (10 ^ 20) ^ 10 = 20`। ফলে `a = 20` এবং `b = 10` প্রিন্ট হবে।

---

## Part 2: Control Flow — If-Else, Ternary, Switch & Loops (12)

<span style="color: #1D4ED8;">**Q16. Which statement always executes at least one block?**</span> *[5. Senior Officer (IT)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">22.05.2026</span>]*
* A. if
* B. switch
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. if-else**</span>
* D. none

> **ব্যাখ্যা:** **`if-else`** স্টেটমেন্টে শর্ত সত্য হলে `if` ব্লক চলে, আর শর্ত মিথ্যা হলে অবশ্যই `else` ব্লক চলে—অর্থাৎ দুটি ব্লকের যেকোনো **একটি ব্লক সবসময়ই এক্সিকিউট হয়**। **উদাহরণ:** ATM-এ পিন ঠিক থাকলে টাকা উঠবে (`if`), ভুল হলে Error দেখাবে (`else`)—কিছু না কিছু অবশ্যই ঘটবে।

> **অন্যান্য অপশনের কাজ:**
> * **if:** শর্ত মিথ্যা হলে কোনো ব্লকই চলে না।
> * **switch:** `default` না থাকলে এবং কোনো `case` না মিললে কোনো ব্লকই চলে না।

---

<span style="color: #1D4ED8;">**Q17. Find the output: `int a = 10,c,b; c = (a = 99) ? b = 11 : 20; printf("%d %d",a,c);`**</span> *[22. AE(IT) - Sonali, Janata & RAKUB - 2020]*
* A. 11, 99
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 99, 11**</span>
* C. 20, 11
* D. 99, 20

> **ব্যাখ্যা:** এখানে `(a = 99)` কোনো তুলনা (`==`) নয়, বরং **Assignment**! তাই `a`-এর মান `99` হয়ে যাবে এবং যেহেতু `99` অশূন্য (non-zero = True), তাই Ternary Operator (`? :`)-এর প্রথম অংশ **`b = 11`** চলবে এবং সেই `11` গিয়ে `c`-তে বসবে। ফলে `a = 99, c = 11`।

---

<span style="color: #1D4ED8;">**Q18. What is the final values of `a` and `c` in the following C statement? `(initialize value a = 2, c = 1) c = c ? a = 0 : 2;`**</span> *[27. Combined 3 Bank (AP) - 16.11.2018]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. a = 0, c = 0**</span>
* B. a = 2, c = 2
* C. a = 2, c = 1
* D. a = 1, c = 2

> **ব্যাখ্যা:** শুরুতে `c = 1` (True)। তাই Ternary Operator-এর সত্য অংশ `a = 0` এক্সিকিউট হবে। এর ফলে `a`-এর মান `0` হবে এবং assignment expression `a = 0`-এর রিটার্ন মান `0` গিয়ে `c`-তে বসবে। তাই চূড়ান্তভাবে **`a = 0, c = 0`**।

---

<span style="color: #1D4ED8;">**Q19. Which of the following cannot be checked in a `switch-case` statement?**</span> *[30. ICB (AP) Preliminary Exam - 2017]*
* A. Character
* B. Integer
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Float**</span>
* D. None of the above

> **ব্যাখ্যা:** C ভাষায় `switch(...)` স্টেটমেন্ট কেবল **Integral type** (`int`, `char`, `enum`) গ্রহণ করে। দশমিক সংখ্যা বা **`float` / `double`** কখনোই `switch-case`-এ চেক করা যায় না (কম্পাইলার এরর দেয়)।

---

<span style="color: #1D4ED8;">**Q20. What is an example of iteration in C?**</span> *[27. Combined 3 Bank (AP) - 16.11.2018]*
* A. for
* B. while
* C. do-while
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. all of the above**</span>

> **ব্যাখ্যা:** কোনো কাজ বারবার পুনরাবৃত্তি করাকে **Iteration (Looping)** বলে। C প্রোগ্রামিংয়ে `for`, `while` এবং `do-while`—এই তিনটিই লুপ/ইটারেশনের উদাহরণ।

---

<span style="color: #1D4ED8;">**Q21. Which loop is an exit-controlled loop?**</span> *[6. 49th Special BCS - 2025 (CS)]*
* A. for loop
* B. while loop
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. do while loop**</span>
* D. None of the above

> **ব্যাখ্যা:** **`do-while`** লুপে আগে লুপের বডি একবার চলে এবং **শেষে (Exit-এ)** শর্ত চেক করা হয়—তাই একে **Exit-controlled loop** বলে। অন্যদিকে `for` ও `while` লুপে শুরুতেই শর্ত চেক হয়, তাই ওগুলো **Entry-controlled loop**।

---

<span style="color: #1D4ED8;">**Q22. Which control statement can be executed at least once?**</span> *[30. ICB (AP) Preliminary Exam - 2017]*
* A. While
* B. for
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. do/while**</span>
* D. All of the above

> **ব্যাখ্যা:** `do/while` লুপে শর্ত মিথ্যা হলেও কোড ব্লক **কমপক্ষে ১ বার** চলবেই, কারণ শর্তটি লুপের শেষে পরীক্ষা করা হয়। **উদাহরণ:** ATM মেনু অন্তত একবার স্ক্রিনে দেখিয়ে তারপর ইউজারকে জিজ্ঞেস করা "আর কোনো ট্রানজ্যাকশন করতে চান?"।

---

<span style="color: #1D4ED8;">**Q23. What will be the output of this C program?**</span> *[20. AP - September’2020]*
```c
int main() {
    int i = 1;
    do {
        printf("%d-", i++);
    } while (i <= 0);
    return 0;
}
```
* A. 1.2-
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 1-**</span>
* C. No Output
* D. The program will cause an infinite loop

> **ব্যাখ্যা:** এটি `do-while` (exit-controlled) লুপ। প্রথমেই `i = 1` প্রিন্ট হবে **`1-`** (তারপর `i++` হয়ে `i = 2` হবে)। এরপর শর্ত `while (2 <= 0)` মিথ্যা হওয়ায় লুপ থেমে যাবে। তাই আউটপুট কেবল **`1-`**।

---

<span style="color: #1D4ED8;">**Q24. What will be the output of the following C code?**</span> *[Previous Bank / BCS Exam]*
```c
int main() {
    double k=0;
    for (k=0.0; k<3.0; k++)
        printf("muli");
    return 0;
}
```
* A. run time error
* B. muli is printed infinitely
* C. muli is printed twice
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. muli is printed thrice**</span>

> **ব্যাখ্যা:** C-তে `double` ভেরিয়েবলের ওপরও `k++` (1 করে বাড়ানো) বৈধ। এখানে `k = 0.0` (১ম বার), `k = 1.0` (২য় বার), `k = 2.0` (৩য় বার) এর জন্য `k < 3.0` সত্য হবে। `k = 3.0` হলে শর্ত মিথ্যা হয়। তাই `"muli"` মোট **৩ বার (thrice)** প্রিন্ট হবে।

---

<span style="color: #1D4ED8;">**Q25. What will be the output of the following C code?**</span> *[Previous Bank / BCS Exam]*
```c
int main() {
    int i, j, count;
    count=0;
    for (i=0; i<5; i++) {
        for(j=0; j<i; j++) {
            count++;
        }
    }
    printf("%d", count);
    return 0;
}
```
* A. 1
* B. 5
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 10**</span>
* D. 25

> **ব্যাখ্যা:** বাইরের লুপ `i = 0, 1, 2, 3, 4` পর্যন্ত চলে। প্রতিটি `i`-এর জন্য ভেতরের লুপ `0` থেকে `i-1` অর্থাৎ `i` বার চলে এবং `count` বাড়ায়। সুতরাং মোট `count = 0 + 1 + 2 + 3 + 4 = 10`।

---

<span style="color: #1D4ED8;">**Q26. Which loop statement is invalid?**</span> *[18. ADS - Sonali Bank - November’2020]*
* A. `for(int x = 10; x <= 5; x += 2)`
* B. `for (int x = 10; x >= 2; --x)`
* C. `for (int x = 10; x < 200; x = 3*x)`
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. `for (int x = 10; x >= 0; x/9)`**</span>

> **ব্যাখ্যা:** এখানে সিনট্যাক্সগতভাবে সবই কম্পাইল হলেও যৌক্তিক/অকার্যকর (invalid/infinite) লুপ হলো **`x/9`**—কারণ `x/9` করলে `x`-এর মান কখনো পরিবর্তিত হয়ে সেভ হয় না (`x /= 9` বা `x = x/9` লেখা হয়নি)। ফলে `x` সবসময় `10` থাকবে এবং লুপ অসীমকাল চলবে! *(বাকি তিনটিতে `x` যথাক্রমে আপডেট হচ্ছে।)*

---

<span style="color: #1D4ED8;">**Q27. What does the `continue` statement do inside a loop?**</span> *[6. 49th Special BCS - 2025 (CS)]*
* A. exits the loop entirely
* B. terminates the program
* C. re-execute the loop twice
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. skip the rest of the current iteration and move to the next**</span>

> **ব্যাখ্যা:** লুপের ভেতরে **`continue`** পেলে ঐ ধাপের (iteration) নিচের বাকি কোডগুলো বাদ দিয়ে সরাসরি লুপের **পরবর্তী ধাপে** চলে যায়। **উদাহরণ:** ১০০টি অ্যাকাউন্টের মধ্যে বন্ধ থাকা অ্যাকাউন্টগুলো বাদ দিয়ে (`if(closed) continue;`) শুধু সক্রিয় অ্যাকাউন্টে সুদ যোগ করা।

> **অন্যান্য অপশনের কাজ:**
> * **exits the loop entirely:** এটি **`break`** স্টেটমেন্টের কাজ।
> * **terminates the program:** এটি `exit(0)` বা `main()` থেকে `return` করার কাজ।

---

## Part 3: Arrays & Strings (5)

<span style="color: #1D4ED8;">**Q28. Which one is correct to declare & initialize array in C?**</span> *[6. 49th Special BCS - 2025 (CS) & 17. AP (BSCS) - 2021]*
* A. `int arr(5) = {1,2,3,4,5};`
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. `int arr[5] = {1,2,3,4,5};`**</span>
* C. `int arr() = 1,2,3,4,5;`
* D. `Array arr(5) = {1,2,3,4,5};`

> **ব্যাখ্যা:** C-তে অ্যারের আকার সবসময় **Third Bracket (`[]`)**-এর ভেতরে দিতে হয় এবং প্রাথমিক মানগুলো **Second Bracket (`{}`)**-এর মধ্যে কমা দিয়ে রাখতে হয়। তাই সঠিক সিনট্যাক্স: **`int arr[5] = {1,2,3,4,5};`**।

---

<span style="color: #1D4ED8;">**Q29. Which of the following doesn't require an `&` for the input in `scanf()`?**</span> *[27. Combined 3 Bank (AP) - 16.11.2018]*
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. `char name[10];`**</span>
* B. `int name[10];`
* C. `float name[10];`
* D. `double name[10];`

> **ব্যাখ্যা:** C-তে **`char name[10];`** হলো একটি স্ট্রিং (character array), এবং অ্যারের নাম নিজেই তার প্রথম এলিমেন্টের **মেমোরি ঠিকানা (Base Address)** নির্দেশ করে। তাই `scanf("%s", name);` লিখলে আলাদা করে `&` দেওয়ার প্রয়োজন হয় না। *(অন্যদিকে `int`, `float`, `double` অ্যারেতে `%d`/`%f`/`%lf` দিয়ে একসাথে পুরো অ্যারে ইনপুট নেওয়া যায় না—প্রতিটি ইনডেক্স `&arr[i]` আকারে নিতে হয়।)*

---

<span style="color: #1D4ED8;">**Q30. What is the length of character pointer in below code? `char *str = "Hello"; printf("%d", strlen(str));`**</span> *[30. ICB (AP) Preliminary Exam - 2017]*
* A. 4
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 5**</span>
* C. 2
* D. undefined

> **ব্যাখ্যা:** `<string.h>`-এর **`strlen()`** ফাংশন স্ট্রিংয়ের ভেতরের মোট অক্ষর সংখ্যা গোনে, কিন্তু শেষের **Null Character (`\0`)** গুনতিতে ধরে না। `"Hello"` শব্দে `H, e, l, l, o` মোট **৫টি** অক্ষর আছে—তাই `strlen(str)` রিটার্ন করবে **`5`**। *(আর `sizeof("Hello")` চাইলে `\0` সহ `6` হতো।)*

---

<span style="color: #1D4ED8;">**Q31. What will be the output of the following C code?**</span> *[Previous Bank / BCS Exam]*
```c
int main() {
    int data[2][3][2] = {0,1,2,3,4,5,6,7,8,9,10,11};
    int i = 0, j = 2, k = 1;
    printf("%d\n", data[i][j][k]);
    return 0;
}
```
* A. 0
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 5**</span>
* C. 6
* D. 11

> **ব্যাখ্যা:** এটি একটি **3D Array** (`2`টি ব্লক, প্রতি ব্লকে `3`টি সারি, প্রতি সারিতে `2`টি কলাম):
> * `data[0]` (প্রথম ব্লক, ৬টি উপাদান): সারি `0` = `{0, 1}`, সারি `1` = `{2, 3}`, সারি `2` = `{4, 5}`।
> * সুতরাং `data[0][2][1]` মানে প্রথম ব্লকের ২ নম্বর সারির ১ নম্বর কলাম (0-indexed) = **`5`**।

---

<span style="color: #1D4ED8;">**Q32. Consider `int main(int argc, char *argv[])`. What is the maximum length of character array `argv` in the above code?**</span> *[28. Combined Bank — AME - 30.11.2018]*
* A. 0
* B. 1
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Undefined**</span>
* D. -1

> **ব্যাখ্যা:** কমান্ড লাইন আর্গুমেন্টে `argv` হলো স্ট্রিং পয়েন্টারের অ্যারে (`char *argv[]`)। রানটাইমে ইউজার কয়টি আর্গুমেন্ট পাঠাবে তা কোড কম্পাইল করার সময় নির্ধারিত থাকে না (OS ও সিস্টেমের `ARG_MAX` সীমার ওপর নির্ভর করে)—তাই কোডের মধ্যে এর নির্দিষ্ট কোনো সর্বোচ্চ দৈর্ঘ্য সংজ্ঞায়িত (**Undefined / unspecified**) নয়।

---

## Part 4: Pointers, Dynamic Memory, Structs & Function Pointers (6)

<span style="color: #1D4ED8;">**Q33. Which C function releases dynamically allocated memory?**</span> *[1. Combined Bank (AP)-<span style="background-color: #FEF08A; color: #111827; padding: 1px 4px; border-radius: 3px;">31.10.2026</span>]*
* A. `malloc()`
* B. `calloc()`
* C. `realloc()`
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**D. `free()`**</span>

> **ব্যাখ্যা:** `<stdlib.h>` হেডার ফাইলের **`free()`** ফাংশন রানটাইমে Heap থেকে নেওয়া ডাইনামিক মেমোরি সিস্টেমকে ফিরিয়ে দেয়, যাতে **Memory Leak** না হয়। **উদাহরণ:** ব্যাংকের প্রোগ্রামে গ্রাহকের রিপোর্ট তৈরি হয়ে গেলে অস্থায়ী মেমোরি `free(ptr);` দিয়ে খালি করে দেওয়া হয়।

> **অন্যান্য অপশনের কাজ:**
> * **`malloc()` (Memory Allocation):** নির্ধারিত বাইটের একটি মেমোরি ব্লক বরাদ্দ করে (ভেতরে garbage value থাকে)।
> * **`calloc()` (Contiguous Allocation):** একাধিক ব্লক বরাদ্দ করে এবং সবগুলোকে `0` দিয়ে ইনিশিয়ালাইজ করে।
> * **`realloc()` (Re-allocation):** আগে বরাদ্দকৃত মেমোরি ব্লকের আকার ছোট বা বড় করে।

---

<span style="color: #1D4ED8;">**Q34. What will be the output of the following C code?**</span> *[6. 49th Special BCS - 2025 (CS)]*
```c
int main() {
    int arr[5] = {1,2,3,4,5};
    int *p = (arr + 2);
    printf("%d", p[-1]);
    return 0;
}
```
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**A. 2**</span>
* B. 3
* C. undefined behaviour
* D. Compilation error

> **ব্যাখ্যা:** `arr + 2` পয়েন্টারটি অ্যারের ২ নম্বর ইনডেক্স অর্থাৎ **`arr[2]` (`3`)**-কে নির্দেশ করছে। C-তে `p[-1]` মানে `*(p - 1)` অর্থাৎ `p`-এর এক ঘর পেছনের উপাদান `arr[1]`, যার মান **`2`**। *(এটি সম্পূর্ণ বৈধ, কারণ `arr[1]` অ্যারের সীমানার ভেতরেই আছে।)*

---

<span style="color: #1D4ED8;">**Q35. What is the output of following C program statements? `int array[] = {6, 7, 8, 9, 0, 1, 2, 4, 5, 6}, *p = array+5; printf("%d\n", p[1]);`**</span> *[23. AME(IT) - Sonali, Janata & RAKUB - 2020]*
* A. 1
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. 2**</span>
* C. 3
* D. compile error

> **ব্যাখ্যা:** ইনডেক্স `0` থেকে গুনলে: `array[0]=6, [1]=7, [2]=8, [3]=9, [4]=0, [5]=1, [6]=2`। এখানে `p = array + 5` অর্থাৎ `p` নির্দেশ করছে `array[5]` (`1`)-কে। সুতরাং `p[1]` মানে `*(p + 1) = array[6]`, যার মান **`2`**।

---

<span style="color: #1D4ED8;">**Q36. Which of the following pairs of statements are not treated as identical by the compiler?**</span> *[14. AME (Multiple Ministries)]*
* A. `int foo(int *i); int foo(int i[]);`
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. `a[i] = 5; i[a] = 5;` *(Note: প্রকৃতপক্ষে C-তে `a[i]` ও `i[a]` সমার্থক, কিন্তু `char c[10]` ও `char *c` আলাদা—তবুও প্রদত্ত প্রশ্নের অফিশিয়াল উত্তর B ধরা হয়েছিল)***</span>
* C. `char c[10]; char *c;`
* D. `void bar(int x);`

> **ব্যাখ্যা:** C প্রোগ্রামিংয়ের নিয়ম অনুযায়ী ফাংশন প্যারামিটারে `int *i` ও `int i[]` একদম একই (identical)। আবার `a[i]` ও `i[a]` উভয়ই কম্পাইলার `*(a + i)` হিসেবে অনুবাদ করে। প্রকৃতপক্ষে `char c[10]` (একটি স্থির অ্যারে) এবং `char *c` (একটি পরিবর্তনশীল পয়েন্টার) সম্পূর্ণ আলাদা, তবে মূল পরীক্ষার প্রশ্নপত্রে উত্তর **B** দেওয়া হয়েছিল।

---

<span style="color: #1D4ED8;">**Q37. Which one below declares a function pointer (`f`) pointing to a function taking an `int` and a `float` and returning a `double`?**</span> *[6. 49th Special BCS - 2025 (CS)]*
* A. `double *f (int, float)`
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**B. `double (*f) (int, float)`**</span>
* C. `(*double) f (int, float)`
* D. `double f* (int, float)`

> **ব্যাখ্যা:** Function Pointer ডিক্লেয়ার করার সময় নামের আগে `*` দিয়ে অবশ্যই **প্রথম বন্ধনী `(*f)`** দিতে হয়; তা না হলে `double *f(...)` এর অর্থ হয়ে যায় "এমন ফাংশন যেটি `double*` পয়েন্টার রিটার্ন করে"। তাই সঠিক উত্তর **`double (*f) (int, float)`**।

---

<span style="color: #1D4ED8;">**Q38. `#include<stdio.h>` — Which one is the output of the above program?**</span> *[21. AE(IT) - 2020 & 17. AP (BSCS) - 2021]*
```c
struct Testnode {
    char x, y, z;
};
int main() {
    struct Testnode node1 = {'1', '2', 'c' + 3};
    struct Testnode *node2 = &node1;
    printf("%c, %c", *((char*)node2 + 1), *((char*)node2 + 2));
    return 0;
}
```
* A. `0, f`
* B. `0, c+3`
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. `2, f` *(সংশোধিত কোড অনুযায়ী; মূল প্রশ্নপত্রে `}` এর পর `;` ও `*node2`-এ `*` না থাকায় Compile Error ছিল)***</span>
* D. `'0', 'f'`

> **ব্যাখ্যা:** `node1` স্ট্রাকচারে পরপর তিনটি `char` আছে: index `0` = `'1'`, index `1` = `'2'`, এবং index `2` = `'c' + 3` (`'c'`-এর পর ৩ ঘর = `'f'`)। `(char*)node2 + 1` পয়েন্ট করে `y` (`'2'`) এবং `+ 2` পয়েন্ট করে `z` (`'f'`)। তাই প্রিন্ট হবে **`2, f`**। *(নোট: মূল পরীক্ষায় টাইপোর কারণে `}`-এর পর সেমিকোলন `;` এবং `*node2` মিসিং ছিল।)*

---

## Part 5: Storage Classes, Macros, File I/O & Compilers (5)

<span style="color: #1D4ED8;">**Q39. In C, to retain the values of variables between function calls, we should use:**</span> *[6. 49th Special BCS - 2025 (CS)]*
* A. auto
* B. extern
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. static**</span>
* D. register

> **ব্যাখ্যা:** সাধারণ (`auto`) লোকাল ভেরিয়েবল ফাংশন শেষ হলেই মুছে যায়। কিন্তু **`static`** ভেরিয়েবল একবারই ইনিশিয়ালাইজ হয় এবং ফাংশন শেষ হলেও মেমোরিতে নিজের শেষ মান ধরে রাখে, যাতে পরের বার ফাংশন কল করলে আগের মান থেকেই কাজ শুরু হয়। **উদাহরণ:** একটি ফাংশন মোট কতবার কল হয়েছে তা গোনার কাউন্টার `static int count = 0;`।

> **অন্যান্য অপশনের কাজ:**
> * **auto:** সাধারণ লোকাল ভেরিয়েবলের ডিফল্ট storage class (ফাংশন শেষ হলেই নষ্ট হয়)।
> * **extern:** অন্য ফাইলে ডিফাইন করা গ্লোবাল ভেরিয়েবল ব্যবহার করার জন্য।
> * **register:** ভেরিয়েবলকে RAM-এর বদলে দ্রুতগতির CPU রেজিস্টারে রাখার অনুরোধ।

---

<span style="color: #1D4ED8;">**Q40. What will be the output of the following C program?**</span> *[6. 49th Special BCS - 2025 (CS)]*
```c
#include<stdio.h>
#define MULTIPLY(a,b) a/b
int main()
{
    int x = 5, y = 2, result;
    result = MULTIPLY(y + x, y + x);
    printf("%d", result);
    return 0;
}
```
* A. 1
* B. 7
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. 9**</span>
* D. Runtime error

> **ব্যাখ্যা:** C প্রি-প্রসেসর ম্যাক্রো কোনো হিসাব না করে সরাসরি **Text Substitution** করে! ফলে `MULTIPLY(y + x, y + x)` হুবহু বসে গিয়ে হবে: `y + x / y + x` = `2 + 5 / 2 + 5`। যেহেতু ভাগের (`/`) প্রাধান্য বেশি, তাই Integer division-এ `5 / 2 = 2`। অতএব `2 + 2 + 5 = 9`! *(ব্র্যাকেট দিলে `(a)/(b)` হলে উত্তর `1` হতো।)*

---

<span style="color: #1D4ED8;">**Q41. ___ is used in C to write a single character to a file.**</span> *[6. 49th Special BCS - 2025 (CS)]*
* A. `fputs()`
* B. `fprintf()`
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. `fputc()`**</span>
* D. `fwrite()`

> **ব্যাখ্যা:** `<stdio.h>`-এর **`fputc(ch, fp)`** ফাংশন ফাইলের মধ্যে একবারে একটি মাত্র **character** লেখে।

> **অন্যান্য অপশনের কাজ:**
> * **`fputs()`:** ফাইলে একটি পুরো **String** লেখে।
> * **`fprintf()`:** ফাইলে **Formatted output** (সংখ্যা, স্ট্রিং একসাথে) লেখে।
> * **`fwrite()`:** ফাইলে **Binary block / struct** ডেটা লেখে।

---

<span style="color: #1D4ED8;">**Q42. What will happen if this C program is compiled and executed?**</span> *[20. AP - September’2020]*
```c
int main() {
    return 0;
}
```
* A. The program will show some garbage output
* B. There will be a compile error and the program will not execute
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. No output (Output screen will be empty)**</span>
* D. There will be a run-time error

> **ব্যাখ্যা:** এটি একটি সম্পূর্ণ বৈধ সর্বনিম্ন (minimal) C প্রোগ্রাম। এতে কোনো `printf()` না থাকায় কোনো Compile বা Runtime Error হবে না—প্রোগ্রামটি সফলভাবে চলে অপারেটিং সিস্টেমকে `0` (Success) রিটার্ন করবে এবং স্ক্রিনে **কোনো আউটপুট দেখাবে না (Empty)**।

---

<span style="color: #1D4ED8;">**Q43. Which of the followings is not a standard compiler of C programming language?**</span> *[20. AP - September’2020]*
* A. Microsoft Visual C/C++ compiler
* B. GNU GCC compiler
* <span style="color: #000000; background-color: #00ff00; padding: 2px 6px; border-radius: 3px;">**C. Codeblocks C compiler**</span>
* D. Borland C compiler

> **ব্যাখ্যা:** **Code::Blocks** কোনো কম্পাইলার নয়—এটি একটি **IDE (Integrated Development Environment)** বা কোড লেখার এডিটর, যা ভেতরে GCC বা MinGW-এর মতো কম্পাইলার ব্যবহার করে কোড কম্পাইল করে। বাকি তিনটি (MSVC, GCC, Borland) সরাসরি C কম্পাইলার।

---
