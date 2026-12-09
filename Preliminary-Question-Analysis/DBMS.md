# DBMS (Database Management System) — Previous Questions (Topic-Wise with Bangla Explanations)

---

## Part 1: Database Fundamentals, Keys, ER Model & Relational Algebra (34)

<span style="color: #1D4ED8;">**1. A column that refers to the primary key of another table is called a-**</span> *[1. Combined Bank (AP)-31.10.2026]*  
(a) Candidate key | (b) Foreign key | (c) Super key | (d) Composite key  
<span style="color: #15803D;">**Answer: (b) Foreign key**</span>  
**ব্যাখ্যা:** **Foreign Key** একটি টেবিলের এমন একটি কলাম যা অন্য টেবিলের **Primary Key**-কে নির্দেশ করে দুই টেবিলের মধ্যে সম্পর্ক (Referential Integrity) তৈরি করে।

<span style="color: #1D4ED8;">**2. In a relational database, which of the following represents a foreign key?**</span> *[9. Senior Officer IT - Octber’2025]*  
(a) A field that uniquely identifies a record within its own table. | (b) A field that links one table to another by referencing the primary key of the other table. | (c) A field that stores calculated results of expressions. | (d) A field that stores non-key attributes.  
<span style="color: #15803D;">**Answer: (b) A field that links one table to another by referencing the primary key of the other table.**</span>  
**ব্যাখ্যা:** Foreign Key দুটি রিলেশনাল টেবিলকে লিংক করে এবং অন্য টেবিলের Primary Key রেফারেন্স করে।

<span style="color: #1D4ED8;">**3. Which of the following is a database key used to link one table to another?**</span> *[9. Senior Officer IT - Octber’2025]*  
(a) Primary key | (b) Candidate key | (c) Foreign key | (d) Composite key  
<span style="color: #15803D;">**Answer: (c) Foreign key**</span>  
**ব্যাখ্যা:** এক টেবিলের সাথে আরেক টেবিলের সম্পর্ক যুক্ত করতে **Foreign key** ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**4. Which one is used to uniquely identify a record in a database table?**</span> *[5. Senior Officer (IT)-22.05.2026]*  
(a) Foreign Key | (b) Primary Key | (c) Candidate Key | (d) Composite Key  
<span style="color: #15803D;">**Answer: (b) Primary Key**</span>  
**ব্যাখ্যা:** টেবিলের প্রতিটি সারি (Row/Tuple)-কে স্বতন্ত্রভাবে চিহ্নিত করতে **Primary Key** ব্যবহৃত হয় (এতে Duplicate বা NULL মান থাকতে পারে না)।

<span style="color: #1D4ED8;">**5. A primary key:**</span> *[6. 49th Special BCS-2025 (Computer Science)]*  
(a) Can have NULL | (b) Uniquely identifies each row | (c) must be a foreign key | (d) Can have duplicates  
<span style="color: #15803D;">**Answer: (b) Uniquely identifies each row**</span>  
**ব্যাখ্যা:** Primary Key-তে `NOT NULL` এবং `UNIQUE` উভয় constraint থাকে, যা প্রতিটি record-কে অনন্যভাবে শনাক্ত করে।

<span style="color: #1D4ED8;">**6. A primary key must also be —**</span> *[29. Combined Bank — Senior Officer (IT/ICT) - 31-11-2018]*  
(a) Foreign key | (b) Unique | (c) Identical | (d) Case sensitive  
<span style="color: #15803D;">**Answer: (b) Unique**</span>  
**ব্যাখ্যা:** Primary Key-এর প্রতিটি মান অবশ্যই **Unique** (অদ্বিতীয়) ও Non-NULL হতে হবে।

<span style="color: #1D4ED8;">**7. Which key is known as the minimal super key?**</span> *[6. 49th Special BCS-2025 (Computer Science)]*  
(a) Primary key | (b) Secondary key | (c) Foreign key | (d) Candidate key  
<span style="color: #15803D;">**Answer: (d) Candidate key**</span>  
**ব্যাখ্যা:** কোনো Super Key-এর আর কোনো অপ্রয়োজনীয় অ্যাট্রিবিউট না থাকলে (অর্থাৎ কোনো প্রকৃত উপসেট Super Key না হলে) তাকে **Candidate Key** বা Minimal Super Key বলে।

<span style="color: #1D4ED8;">**8. The subset of super key is a candidate key under what condition?**</span> *[27. Combined 3 Bank (AP) - 16-11-2018]*  
(a) No proper subset is a super key | (b) All subsets are super keys | (c) Subset is a super key | (d) Each subset is a super key  
<span style="color: #15803D;">**Answer: (a) No proper subset is a super key**</span>  
**ব্যাখ্যা:** একটি Super Key তখনই **Candidate Key** হয় যখন এর কোনো proper subset নিজে Super Key না হয়।

<span style="color: #1D4ED8;">**9. Which of the following is a group of one or more attributes that uniquely identifies a row?**</span> *[30. ICB (AP) Preliminary Exam-2017]*  
(a) Key | (b) Determinant | (c) Tuple | (d) Relation  
<span style="color: #15803D;">**Answer: (a) Key**</span>  
**ব্যাখ্যা:** এক বা একাধিক অ্যাট্রিবিউটের যে সমষ্টি একটি সারি (row)-কে স্বতন্ত্রভাবে শনাক্ত করে তাকে **Key** বলে।

<span style="color: #1D4ED8;">**10. Which one of the following statements is valid for a Database Management System?**</span> *[16. SO (IT) - September’2021]*  
(a) Super key and candidate keys are similar | (b) Candidate Keys and Unique Keys are similar | (c) Unique Keys and Primary Keys are similar | (d) Candidate Keys and Primary Keys are similar  
<span style="color: #15803D;">**Answer: (c) Unique Keys and Primary Keys are similar**</span>  
**ব্যাখ্যা:** প্রদত্ত অপশনগুলোর মধ্যে Unique Key ও Primary Key উভয়ই uniqueness নিশ্চিত করে (যদিও Unique Key-তে একটি NULL থাকতে পারে, Primary Key-তে পারে না)।

<span style="color: #1D4ED8;">**11. In a hospital, a patient file stores name, disease, date of admission, room number, bed number, as information. Which should be the primary key in this case?**</span> *[7. 49th Special BCS-2025 (ICT)]*  
(a) Name | (b) Date of admission | (c) Disease | (d) None of the above  
<span style="color: #15803D;">**Answer: (d) None of the above**</span>  
**ব্যাখ্যা:** রোগীর নাম, রোগ বা ভর্তির তারিখ কোনোটিই স্বতন্ত্র (unique) নয়; তাই **Patient ID**-এর মতো একটি স্বতন্ত্র আইডি প্রয়োজন (প্রদত্ত কোনোটিই নয়)।

<span style="color: #1D4ED8;">**12. In an ER diagram, a rectangle represents:**</span> *[3. Officer (IT)-27.07.2026]*  
(a) Relationship | (b) Attribute | (c) Entity | (d) Primary Key  
<span style="color: #15803D;">**Answer: (c) Entity**</span>  
**ব্যাখ্যা:** ER ডায়াগ্রামে **আয়তক্ষেত্র (Rectangle)** = Entity, উপবৃত্ত (Oval) = Attribute, এবং রম্বস (Diamond) = Relationship।

<span style="color: #1D4ED8;">**13. Which one is an entity?**</span> *[19. Officer (IT) - 2020 & 24. Officer(IT) - 2020]*  
(a) Roll no | (b) Student | (c) Passport no | (d) Department ID  
<span style="color: #15803D;">**Answer: (b) Student**</span>  
**ব্যাখ্যা:** **Student** একটি স্বতন্ত্র বস্তু/সত্তা (**Entity**); আর Roll no, Passport no, Department ID হলো তার বৈশিষ্ট্য বা Attribute।

<span style="color: #1D4ED8;">**14. Assume that a table named “student” the cgpa is calculated using the all course's gpa. What kind of attribute cgpa is?**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) Multivalued | (b) Derived | (c) Simple | (d) Composite  
<span style="color: #15803D;">**Answer: (b) Derived**</span>  
**ব্যাখ্যা:** যে অ্যাট্রিবিউটের মান অন্য অ্যাট্রিবিউট থেকে হিসাব করে বের করা যায় (যেমন Course GPA থেকে CGPA বা জন্মতারিখ থেকে বয়স), তাকে **Derived Attribute** বলে।

<span style="color: #1D4ED8;">**15. Consider the following relation Employee (ID, name, first_name, last_name, address, city, zip, birth_date, age()). Which is the composite attribute in the “employee” relation?**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) age, ID | (b) age, birth_date | (c) name, address | (d) name, age  
<span style="color: #15803D;">**Answer: (c) name, address**</span>  
**ব্যাখ্যা:** যে অ্যাট্রিবিউটকে একাধিক ক্ষুদ্রতর অংশে ভাগ করা যায় (যেমন `name` $\to$ `first_name, last_name`; `address` $\to$ `city, zip`), তাকে **Composite Attribute** বলে।

<span style="color: #1D4ED8;">**16. What is the min and max number of tables required to convert an ER diagram with 2 entities and 1 relationship between them with partial participation constraints of both entities?**</span> *[16. SO (IT) - September’2021]*  
(a) Min 1 and max 2 | (b) Min 1 and max 3 | (c) Min 2 and max 3 | (d) Min 2 and max 2  
<span style="color: #15803D;">**Answer: (c) Min 2 and max 3**</span>  
**ব্যাখ্যা:** ২টি Entity-তে উভয়ের Partial participation থাকলে: Many-to-One বা One-to-One হলে ন্যূনতম **২টি** টেবিল (অপশন অনুযায়ী Foreign Key এক পাশে রাখলে ২টি) এবং Many-to-Many বা আলাদা রিলেশন টেবিল করলে সর্বোচ্চ **৩টি** টেবিল লাগে।

<span style="color: #1D4ED8;">**17. A relation is given below in ER diagram. How many tables can be created (preferred) from below diagram**</span> *[18. ADS - Sonali Bank- November’2020, 20. AP - 2020 & 22. AE(IT) - 2020]*  
(a) No definite number | (b) Two | (c) Three | (d) Two or Three  
<span style="color: #15803D;">**Answer: (b) Two**</span>  
**ব্যাখ্যা:** 1-to-Many রিলেশনে (যেখানে Many পাশে Total participation থাকে) Relationship-এর জন্য আলাদা টেবিল না বানিয়ে Foreign Key যুক্ত করে **২টি** টেবিলই সবচেয়ে কার্যকর (preferred)।

<span style="color: #1D4ED8;">**18. A relationship given below in an ER diagram (Instructor — Advisor — Instructor). How many tables can be created (preferred) from below diagram?**</span> *[23. AME(IT)- Sonali, Janata & RAKUB- 2020]*  
(a) One | (b) Two | (c) Three | (d) No definite numbers  
<span style="color: #15803D;">**Answer: (b) Two**</span>  
**ব্যাখ্যা:** চিত্রে দুটি Instructor Entity ও একটি Advisor (M:N বা পৃথক) সম্পর্ক থাকায় প্রদত্ত ER ডায়াগ্রাম থেকে আদর্শভাবে **২টি** (Instructor ও Advisor/Student) টেবিল তৈরি করা যায়।

<span style="color: #1D4ED8;">**19. In an Entity-Relationship many-to-many relationship corresponds to a ___ in actual database**</span> *[35. Janata Bank — AEO-(IT) - 2015]*  
(a) Table | (b) field | (c) row | (d) primary key  
<span style="color: #15803D;">**Answer: (a) Table**</span>  
**ব্যাখ্যা:** ER মডেলের **Many-to-Many (M:N)** রিলেশনশিপ বাস্তব রিলেশনাল ডেটাবেজে একটি আলাদা **Junction/Bridge Table** হিসেবে রূপান্তরিত হয়।

<span style="color: #1D4ED8;">**20. Consider an Entity-relationship (ER) model where R is defined as a many-to-one relationship from entity set E1 to entity set E2. If E1 and E2 participate totally in R and cardinality of E1 is greater than the cardinality of E2, which of the following is true about R?**</span> *[23. AME(IT)- Sonali, Janata & RAKUB- 2020]*  
(a) Every entity in E1 is associated with exactly one entity in E2 | (b) Some entity in E1 is associated with more than one entity in E2 | (c) Every entity in E2 is associated with exactly one entity in E1 | (d) Every entity in E2 is associated with at most one entity in E1  
<span style="color: #15803D;">**Answer: (a) Every entity in E1 is associated with exactly one entity in E2**</span>  
**ব্যাখ্যা:** E1 থেকে E2-তে **Many-to-One** এবং **Total participation** থাকায় E1-এর প্রতিটি উপাদান E2-এর ঠিক একটি উপাদানের সাথে যুক্ত থাকবে।

<span style="color: #1D4ED8;">**21. Consider an Entity-relationship (ER) model where R is defined as a many-to-many relationship from entity set E1 to Entity set E2. If E1 and E2 participate totally in R and cardinality of E1 is greater than the cardinality of E2, which of the following is true about R?**</span> *[17. AP (BSCS) - March’2021]*  
(a) Every entity in E1 is associated with exactly one entity in E2 | (b) Some entity in E1 is associated with more than one entity in E2 | (c) Every entity in E2 is associated with exactly one entity in E1 | (d) Every entity in E2 is associated with at most one entity in E1  
<span style="color: #15803D;">**Answer: (a) Every entity in E1 is associated with exactly one entity in E2**</span>  
<span style="color: #DC2626;">**Warning (Printed Question Typo):**</span> প্রশ্নপত্রে "many-to-many" ছাপা হলেও মূল GATE প্রশ্নটি ছিল "many-to-one", তাই উত্তর **(a)** দেওয়া হয়েছে।

<span style="color: #1D4ED8;">**22. For every relationship, how many possible sets of minimum cardinalities are there?**</span> *[30. ICB (AP) Preliminary Exam-2017]*  
(a) Two | (b) Three | (c) Four | (d) Six  
<span style="color: #15803D;">**Answer: (c) Four**</span>  
**ব্যাখ্যা:** দুটি Entity-র মধ্যে minimum cardinality (0 বা 1) হতে পারে, তাই মোট $(0,0), (0,1), (1,0), (1,1)$ — এই **৪টি** সম্ভাব্য সেট হয়।

<span style="color: #1D4ED8;">**23. What is the degree of relation?**</span> *[12. BCC-AP - 2023]*  
**Answer: The degree of a relation (table) is the number of attributes (columns) in the given table**  
**ব্যাখ্যা:** কোনো রিলেশন (টেবিল)-এ মোট কলাম বা অ্যাট্রিবিউটের সংখ্যাকে **Degree** (আর সারির সংখ্যাকে **Cardinality**) বলে।

<span style="color: #1D4ED8;">**24. What represents a row in a relational database?**</span> *[29. Combined Bank — Senior Officer (IT/ICT) - 31-11-2018]*  
(a) variable | (b) tuple | (c) entity | (d) field  
<span style="color: #15803D;">**Answer: (b) tuple**</span>  
**ব্যাখ্যা:** রিলেশনাল ডেটাবেজে প্রতিটি সারিকে (Row) **Tuple** এবং কলামকে **Attribute** বলে।

<span style="color: #1D4ED8;">**25. In database, a field is ......**</span> *[31. BREB — AGM (IT) - 2016]*  
(a) Label | (b) Category of Information | (c) Group of related records | (d) Table of information  
<span style="color: #15803D;">**Answer: (c) Group of related records**</span>  
<span style="color: #DC2626;">**Warning (Printed Key Note):**</span> প্রিন্টেড উত্তরপত্রে (c) দেওয়া থাকলেও প্রকৃতপক্ষে **Field** হলো একটি কলাম বা **Category of Information** (আর Group of related records হলো Table/File)।

<span style="color: #1D4ED8;">**26. The collection of information stored in the database at a particular moment is called -**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) Schema | (b) Instance | (c) Relation | (d) Record  
<span style="color: #15803D;">**Answer: (b) Instance**</span>  
**ব্যাখ্যা:** ডেটাবেজের সামগ্রিক গঠনকে **Schema** এবং কোনো নির্দিষ্ট মুহূর্তে ডেটাবেজে সংরক্ষিত ডেটার সমষ্টিকে **Instance** বলে।

<span style="color: #1D4ED8;">**27. Which level of abstraction specifies the data and relationships between data?**</span> *[12. BCC-AP - 2023]*  
**Answer: Logical Level (or Logical Schema)**  
**ব্যাখ্যা:** ডেটাবেজের তিন স্তরের (Physical, Logical, View) মধ্যে **Logical Level** নির্ধারণ করে কী কী ডেটা থাকবে এবং তাদের মধ্যে সম্পর্ক কেমন হবে।

<span style="color: #1D4ED8;">**28. Data ___ is the ability to modify a schema definition in a level without affecting the next higher level.**</span> *[6. 49th Special BCS-2025 (Computer Science)]*  
(a) binding | (b) abstraction | (c) mapping | (d) independence  
<span style="color: #15803D;">**Answer: (d) independence**</span>  
**ব্যাখ্যা:** **Data Independence** (Physical ও Logical) নিশ্চিত করে যে নিচের স্তরের স্কিমা পরিবর্তন করলে উপরের স্তরের স্কিমা বা অ্যাপ্লিকেশন প্রভাবিত হবে না।

<span style="color: #1D4ED8;">**29. ___ refers to information about data.**</span> *[6. 49th Special BCS-2025 (Computer Science) & 11. Officer IT - OCT’2024]*  
(a) Hyper data | (b) Tera data | (c) Meta data | (d) Big data  
<span style="color: #15803D;">**Answer: (c) Meta data**</span>  
**ব্যাখ্যা:** ডেটা সম্পর্কে ডেটা (যেমন কলামের নাম, ডেটা টাইপ, সাইজ) হলো **Metadata**, যা Data Dictionary-তে সংরক্ষিত থাকে।

<span style="color: #1D4ED8;">**30. If attribute A determines both attributes B and C then, it is also true that —**</span> *[11. Officer IT - OCT’2024]*  
(a) $A\rightarrow B$ | (b) $B\rightarrow A$ | (c) $C\rightarrow A$ | (d) $(B,C)\rightarrow A$  
<span style="color: #15803D;">**Answer: (a) $A\rightarrow B$**</span>  
**ব্যাখ্যা:** Armstrong's Axioms-এর **Decomposition Rule** অনুযায়ী যদি $A \to BC$ হয়, তবে $A \to B$ এবং $A \to C$ সত্য।

<span style="color: #1D4ED8;">**31. Translate the following query into relational algebra: `SELECT marks from STUDENTS WHERE MARKS > 80`**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) ${\pi }_{marks}({\sigma }_{marks>80}(student))$ | (b) ${\sigma }_{marks}({\pi }_{marks>80}(student))$ | (c) ${\pi }_{student}({\sigma }_{marks>80}(student))$ | (d) ${\pi }_{student}({\sigma }_{marks>80}(mark))$  
<span style="color: #15803D;">**Answer: (a) ${\pi }_{marks}({\sigma }_{marks>80}(student))$**</span>  
**ব্যাখ্যা:** Relational Algebra-তে শর্ত দিয়ে সারি বাছাই হলো Selection ($\sigma$) এবং নির্দিষ্ট কলাম নেওয়া হলো Projection ($\pi$)।

<span style="color: #1D4ED8;">**32. Which one is not unary operation in relational algebra?**</span> *[19. Officer (IT) - 2020 & 24. Officer(IT) - 2020]*  
(a) Select | (b) Project | (c) Union | (d) Rename  
<span style="color: #15803D;">**Answer: (c) Union**</span>  
**ব্যাখ্যা:** Select ($\sigma$), Project ($\pi$), এবং Rename ($\rho$) একটি টেবিলের ওপর কাজ করা **Unary** অপারেশন; আর **Union ($\cup$)** দুটি টেবিলের ওপর কাজ করা **Binary** অপারেশন।

<span style="color: #1D4ED8;">**33. Which one below is an example of a NoSQL database?**</span> *[6. 49th Special BCS-2025 (Computer Science) & 16. SO (IT) - September’2021]*  
(a) MySQL | (b) MongoDB | (c) Oracle | (d) PostgreSQL  
<span style="color: #15803D;">**Answer: (b) MongoDB**</span>  
**ব্যাখ্যা:** **MongoDB** একটি ডকুমেন্ট-ভিত্তিক **NoSQL** ডেটাবেজ; MySQL, Oracle ও PostgreSQL হলো Relational (RDBMS)।

<span style="color: #1D4ED8;">**34. Flat file databases are most useful for ___**</span> *[19. Officer (IT) - 2020 & 24. Officer(IT) - 2020]*  
(a) Large scale users | (b) Banking | (c) Small group situation | (d) Chain stores  
<span style="color: #15803D;">**Answer: (c) Small group situation**</span>  
**ব্যাখ্যা:** Flat-file ডেটাবেজে একটিমাত্র টেবিল থাকে, তাই এটি ছোট পরিসরের ডেটা বা **Small group situation**-এর জন্য উপযোগী।

---

## Part 2: SQL Commands (DDL, DML, DCL, TCL), Queries, Joins & Views (34)

<span style="color: #1D4ED8;">**35. What is the full meaning of SQL?**</span> *[31. BREB — AGM (IT) - 2016]*  
(a) Search and Query Language | (b) Simulation for Query Language | (c) Standard Query Language | (d) Structured Query Language  
<span style="color: #15803D;">**Answer: (d) Structured Query Language**</span>  
**ব্যাখ্যা:** **SQL** = **Structured Query Language**।

<span style="color: #1D4ED8;">**36. Which language is used to manage databases?**</span> *[8. Officer IT-2026]*  
(a) HTML | (b) SQL | (c) XML | (d) JAVA  
<span style="color: #15803D;">**Answer: (b) SQL**</span>  
**ব্যাখ্যা:** রিলেশনাল ডেটাবেজ তৈরি, পরিচালনা ও কুয়েরি করার স্ট্যান্ডার্ড ভাষা হলো **SQL**।

<span style="color: #1D4ED8;">**37. Which SQL command retrieves data from a database?**</span> *[1. Combined Bank (AP)-31.10.2026 & 5. Senior Officer (IT)-22.05.2026]*  
(a) UPDATE | (b) DELETE | (c) SELECT | (d) INSERT  
<span style="color: #15803D;">**Answer: (c) SELECT**</span>  
**ব্যাখ্যা:** ডেটাবেজ থেকে ডেটা পড়ে আনার (retrieve) জন্য `SELECT` স্টেটমেন্ট ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**38. Which clause is required in an SQL query for getting information from a database?**</span> *[11. Officer IT - OCT’2024 & 30. ICB (AP) - 2017]*  
(a) Update | (b) Select | (c) Create | (d) Isolation  
<span style="color: #15803D;">**Answer: (b) Select**</span>  
**ব্যাখ্যা:** ডেটাবেজ থেকে তথ্য আনতে `SELECT` ক্লজ বাধ্যতামূলক।

<span style="color: #1D4ED8;">**39. The ___ clause is used to list the attributes desired in the result of a query.**</span> *[27. Combined 3 Bank (AP) - 16-11-2018]*  
(a) Where | (b) Select | (c) From | (d) Distinct  
<span style="color: #15803D;">**Answer: (b) Select**</span>  
**ব্যাখ্যা:** ফলাফলে কোন কোন কলাম/অ্যাট্রিবিউট প্রদর্শিত হবে তা `SELECT` ক্লজে লেখা হয়।

<span style="color: #1D4ED8;">**40. The result of a SQL SELECT statement is a —**</span> *[28. Combined Bank — AME - 30-11-2018]*  
(a) Report | (b) form | (c) file | (d) table  
<span style="color: #15803D;">**Answer: (d) table**</span>  
**ব্যাখ্যা:** SQL-এর **Closure Property** অনুযায়ী প্রতিটি `SELECT` কুয়েরির আউটপুট একটি একক **Table** (relation)।

<span style="color: #1D4ED8;">**41. What is the wrong statement for SQL?**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) Non procedural language | (b) Input can be several table | (c) Output is always a single table | (d) Output can be multiple table  
<span style="color: #15803D;">**Answer: (d) Output can be multiple table**</span>  
**ব্যাখ্যা:** SQL একটি Non-procedural ভাষা, যা একাধিক টেবিল ইনপুট নিতে পারে কিন্তু আউটপুট সবসময় একটি **Single table** হয় (একাধিক টেবিল নয়)।

<span style="color: #1D4ED8;">**42. Which clause is executed first in an SQL query?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*  
(a) WHERE | (b) SELECT | (c) FROM | (d) ORDER BY  
<span style="color: #15803D;">**Answer: (c) FROM**</span>  
**ব্যাখ্যা:** SQL Logical Execution Order: `FROM` $\to$ `WHERE` $\to$ `GROUP BY` $\to$ `HAVING` $\to$ `SELECT` $\to$ `DISTINCT` $\to$ `ORDER BY`।

<span style="color: #1D4ED8;">**43. Which SQL clause is used to filter rows (records) in a query?**</span> *[5. Senior Officer (IT)-22.05.2026]*  
(a) SELECT | (b) WHERE | (c) ORDER BY | (d) GROUP BY  
<span style="color: #15803D;">**Answer: (b) WHERE**</span>  
**ব্যাখ্যা:** নির্দিষ্ট শর্ত অনুযায়ী সারি (row) ফিল্টার করতে **WHERE** ক্লজ ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**44. Which SQL clause filters grouped results based on an aggregate condition?**</span> *[1. Combined Bank (AP)-31.10.2026 & 8. Officer IT-2026]*  
(a) WHERE | (b) ORDER BY | (c) HAVING | (d) DISTINCT  
<span style="color: #15803D;">**Answer: (c) HAVING**</span>  
**ব্যাখ্যা:** `GROUP BY`-এর পর গ্রুপগুলোর ওপর aggregate শর্ত (যেমন `SUM`, `COUNT`, `AVG`) প্রয়োগ করতে **HAVING** ক্লজ ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**45. In SQL, aggregate functions can be used in the select list or the ___ clause of a select statement or subquery. They cannot be used in a ___ clause.**</span> *[27. Combined 3 Bank (AP) - 16-11-2018]*  
(a) Where, having | (b) Having, where | (c) Group by, Having | (d) Group by, Where  
<span style="color: #15803D;">**Answer: (b) Having, where**</span>  
**ব্যাখ্যা:** Aggregate function (`COUNT`, `SUM`, `MAX`) **HAVING** ক্লজে ব্যবহার করা যায়, কিন্তু **WHERE** ক্লজে সরাসরি ব্যবহার করা যায় না।

<span style="color: #1D4ED8;">**46. To remove the duplicate rows from the result of an SQL Select statement, the ___ qualifier specified include.**</span> *[28. Combined Bank — AME - 30-11-2018]*  
(a) Only | (b) distinct | (c) Unique | (d) Single  
<span style="color: #15803D;">**Answer: (b) distinct**</span>  
**ব্যাখ্যা:** `SELECT DISTINCT` ব্যবহার করলে ফলাফল থেকে ডুপ্লিকেট সারিগুলো বাদ যায়।

<span style="color: #1D4ED8;">**47. Which one of the following sorts rows in SQL?**</span> *[13. NPCBL-2023]*  
(a) SORT BY | (b) ALIGN BY | (c) ORDER BY | (d) GROUP BY  
<span style="color: #15803D;">**Answer: (c) ORDER BY**</span>  
**ব্যাখ্যা:** SQL-এ ফলাফলের সারিগুলো ছোট থেকে বড় (`ASC`) বা বড় থেকে ছোট (`DESC`) সাজাতে **ORDER BY** ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**48. If you want to sort the results of a student list query based on their GPA from highest to lowest, which clause would you append?**</span> *[3. Officer (IT)-27.07.2026]*  
(a) GROUP BY GPA ASC | (b) ORDER BY GPA DESC | (c) SORT BY GPA | (d) HAVING GPA HIGHEST  
<span style="color: #15803D;">**Answer: (b) ORDER BY GPA DESC**</span>  
**ব্যাখ্যা:** সর্বোচ্চ থেকে সর্বনিম্ন ক্রমে সাজাতে `ORDER BY column DESC` (Descending) ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**49. Which symbol is used as a wildcard in SQL LIKE operator?**</span> *[5. Senior Officer (IT)-22.05.2026]*  
(a) # | (b) % | (c) & | (d) @  
<span style="color: #15803D;">**Answer: (b) %**</span>  
**ব্যাখ্যা:** SQL-এ `LIKE` অপারেটরে `%` (শূন্য বা একাধিক অক্ষর) এবং `_` (একটি অক্ষর) ওয়াইল্ডকার্ড হিসেবে ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**50. All of the following logical connectives are included in SQL except —**</span> *[29. Combined Bank — Senior Officer (IT/ICT) - 31-11-2018]*  
(a) And | (b) or | (c) nor | (d) not  
<span style="color: #15803D;">**Answer: (c) nor**</span>  
**ব্যাখ্যা:** SQL-এ `AND`, `OR` এবং `NOT` লজিক্যাল অপারেটর আছে; **NOR** নামে কোনো অপারেটর নেই।

<span style="color: #1D4ED8;">**51. Which one of the following is not a command/keyword in SQL?**</span> *[7. 49th Special BCS-2025 (ICT)]*  
(a) REMOVE | (b) ORDER BY | (c) SELECT | (d) WHERE  
<span style="color: #15803D;">**Answer: (a) REMOVE**</span>  
**ব্যাখ্যা:** SQL-এ ডেটা/টেবিল মুছতে `DELETE`, `TRUNCATE`, বা `DROP` ব্যবহৃত হয়; **REMOVE** কোনো SQL কিওয়ার্ড নয়।

<span style="color: #1D4ED8;">**52. Which of the following is a command of Data Definition Language (DDL)?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*  
(a) SELECT | (b) INSERT | (c) UPDATE | (d) CREATE  
<span style="color: #15803D;">**Answer: (d) CREATE**</span>  
**ব্যাখ্যা:** **DDL** কমান্ডগুলো হলো `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`।

<span style="color: #1D4ED8;">**53. Which statements are used to create the database structure?**</span> *[11. Officer IT - OCT’2024]*  
(a) DML | (b) DDL | (c) BNF | (d) None of these  
<span style="color: #15803D;">**Answer: (b) DDL**</span>  
**ব্যাখ্যা:** ডেটাবেজের স্কিমা ও টেবিল স্ট্রাকচার তৈরি/পরিবর্তন করতে **DDL (Data Definition Language)** ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**54. CREATE TABLE employee (name VARCHAR, id INTEGER). What type of statement is this?**</span> *[13. NPCBL-2023 & 27. Combined 3 Bank (AP) - 2018]*  
(a) DML | (b) DDL | (c) View | (d) Integrity constraint  
<span style="color: #15803D;">**Answer: (b) DDL**</span>  
**ব্যাখ্যা:** `CREATE TABLE` একটি **DDL** স্টেটমেন্ট।

<span style="color: #1D4ED8;">**55. Which of the following is not a DDL statement?**</span> *[11. Officer IT - OCT’2024]*  
(a) CREATE | (b) ALTER | (c) DROP | (d) SELECT  
<span style="color: #15803D;">**Answer: (d) SELECT**</span>  
**ব্যাখ্যা:** `SELECT` একটি DQL/DML স্টেটমেন্ট, DDL নয়।

<span style="color: #1D4ED8;">**56. Which of the following is a DML (Data Manipulation Language) command?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*  
(a) CREATE | (b) DELETE | (c) DROP | (d) ALTER  
<span style="color: #15803D;">**Answer: (b) DELETE**</span>  
**ব্যাখ্যা:** **DML** কমান্ডগুলো হলো `INSERT`, `UPDATE`, `DELETE` (এবং `SELECT`)।

<span style="color: #1D4ED8;">**57. Which SQL statement removes all rows from a table while retaining the table structure?**</span> *[1. Combined Bank (AP)-31.10.2026]*  
(a) DROP TABLE | (b) TRUNCATE TABLE | (c) ALTER TABLE | (d) CREATE TABLE  
<span style="color: #15803D;">**Answer: (b) TRUNCATE TABLE**</span>  
**ব্যাখ্যা:** `TRUNCATE TABLE` টেবিলের সব সারি দ্রুত মুছে দেয় কিন্তু টেবিলের স্ট্রাকচার (কলাম/ডাটা টাইপ) রেখে দেয়।

<span style="color: #1D4ED8;">**58. Which command is used to remove a table?**</span> *[8. Officer IT-2026]*  
(a) DELETE | (b) DROP | (c) REMOVE | (d) Truncate  
<span style="color: #15803D;">**Answer: (b) DROP**</span>  
**ব্যাখ্যা:** `DROP TABLE` কমান্ড ডেটাবেজ থেকে সম্পূর্ণ টেবিল (ডেটা ও স্ট্রাকচারসহ) স্থায়ীভাবে মুছে ফেলে।

<span style="color: #1D4ED8;">**59. Which of the following will delete all records from the table with the table structure?**</span> *[6. 49th Special BCS-2025 (Computer Science)]*  
(a) ALTER | (b) DELETE | (c) DROP | (d) TRUNCATE  
<span style="color: #15803D;">**Answer: (c) DROP**</span>  
**ব্যাখ্যা:** প্রশ্নের ইংরেজি *"with the table structure"* বলতে "টেবিল স্ট্রাকচারসহ সব রেকর্ড মুছে ফেলা" বোঝানো হয়েছে, যা **DROP** করে।

<span style="color: #1D4ED8;">**60. Which SQL command is used to give user permission to access a table?**</span> *[5. Senior Officer (IT)-22.05.2026, 18. ADS-2020 & 22. AE(IT)-2020]*  
(a) GRANT | (b) REVOKE | (c) COMMIT | (d) CREATE  
<span style="color: #15803D;">**Answer: (a) GRANT**</span>  
**ব্যাখ্যা:** **DCL (Data Control Language)**-এর `GRANT` দিয়ে ব্যবহারকারীকে অনুমতি দেওয়া হয় এবং `REVOKE` দিয়ে তা ফিরিয়ে নেওয়া হয়।

<span style="color: #1D4ED8;">**61. USER150, USER153 can do certain tasks and USER151, USER152 can also do certain tasks as depicted in the picture. For this reason, two ___ have been created.**</span> *[21. AE(IT)- Sonali, Janata & RAKUB- 2020]*  
(a) Roles | (b) Privileges | (c) Functions | (d) Stored Procedures  
<span style="color: #15803D;">**Answer: (a) Roles**</span>  
**ব্যাখ্যা:** ডায়াগ্রামে `Account MGR` ও `Inventory MGR` নামে দুটি **Role** তৈরি করে সেগুলোতে privilege দিয়ে ইউজারদের assign করা হয়েছে।

<span style="color: #1D4ED8;">**62. Which SQL join returns only rows that satisfy the join condition in both tables?**</span> *[1. Combined Bank (AP)-31.10.2026]*  
(a) LEFT JOIN | (b) RIGHT JOIN | (c) FULL OUTER JOIN | (d) INNER JOIN  
<span style="color: #15803D;">**Answer: (d) INNER JOIN**</span>  
**ব্যাখ্যা:** **INNER JOIN** কেবল দুই টেবিলের ম্যাচিং (সত্য শর্ত পূরণকারী) সারিগুলোই রিটার্ন করে।

<span style="color: #1D4ED8;">**63. What type of join is needed when you wish to include rows that do not have matching values?**</span> *[13. NPCBL-2023 & 12. BCC-AP-2023]*  
(a) Equal join | (b) Natural join | (c) Outer join | (d) Inner join  
<span style="color: #15803D;">**Answer: (c) Outer join**</span>  
**ব্যাখ্যা:** **Outer Join** (Left, Right, Full) ব্যবহার করলে ম্যাচিং না থাকা সারিগুলোও `NULL` মানসহ আউটপুটে আসে।

<span style="color: #1D4ED8;">**64. Which of the following statements correctly explains the function of SQL's JOIN clause?**</span> *[9. Senior Officer IT - Octber’2025]*  
(a) It combines rows from two or more tables based on related columns | (b) It groups records with identical values in specified columns | (c) It retrieves only records that satisfy a given condition | (d) It deletes redundant rows from a result set  
<span style="color: #15803D;">**Answer: (a) It combines rows from two or more tables based on related columns**</span>  
**ব্যাখ্যা:** `JOIN` ক্লজ সম্পর্কিত কলামের (সাধারণত Primary Key–Foreign Key) ওপর ভিত্তি করে একাধিক টেবিলের সারি একত্রিত করে।

<span style="color: #1D4ED8;">**65. What will be the output of the following SQL: `SELECT ROUND(232.420, -2) AS RoundValue`?**</span> *[16. SO (IT) - September’2021]*  
(a) 240 | (b) 200 | (c) 233 | (d) Syntax error  
<span style="color: #15803D;">**Answer: (b) 200**</span>  
**ব্যাখ্যা:** `-2` মানে দশমিকের বামে ২য় অঙ্ক অর্থাৎ **শতকের ঘরে (hundreds place)** রাউন্ড করা। `232.420` শতকের ঘরে রাউন্ড করলে **200** হয়।

<span style="color: #1D4ED8;">**66. Table `programmer` has 10 records. It has a non-NULL `SALARY` column which is also unique. What will be the output of: `SELECT COUNT(*) FROM programmer WHERE SALARY > ALL (SELECT SALARY FROM programmer)`?**</span> *[17. AP (BSCS) - March’2021]*  
(a) 0 | (b) 5 | (c) 9 | (d) 10  
<span style="color: #15803D;">**Answer: (a) 0**</span>  
**ব্যাখ্যা:** কোনো সংখ্যাই নিজের সমান বা সব সংখ্যার চেয়ে বড় (`> ALL`) হতে পারে না (সর্বোচ্চ বেতনটিও নিজের চেয়ে বড় নয়)। তাই শর্তটি কখনোই সত্য হবে না এবং `COUNT(*)` হবে **0**।

<span style="color: #1D4ED8;">**67. Consider the following Employee Table `{(1, 2020-10-18, 8), (1, 2020-10-17, 8), (1, 2020-10-16, 9), (2, 2020-10-18, 7), (2, 2020-10-16, 8), (3, 2020-10-16, 6)}` and the SQL query: `SELECT id, sum(work_hour) FROM Employee WHERE work_hour > 6 GROUP BY id;` How many rows are returned by the SQL query?**</span> *[23. AME(IT)- Sonali, Janata & RAKUB- 2020]*  
(a) 3 | (b) 4 | (c) 2 | (d) 0  
<span style="color: #15803D;">**Answer: (c) 2**</span>  
**ব্যাখ্যা:** `WHERE work_hour > 6` শর্তে `id = 3` (work_hour = 6) বাদ যাবে; বাকি থাকবে কেবল `id = 1` এবং `id = 2`। `GROUP BY id` করায় মোট **২টি** সারি রিটার্ন হবে।

<span style="color: #1D4ED8;">**68. Following table shows the delivery record of an online shop `(Product ID, Date, Quantity: (F101, 2020-10-17, 3), (H201, 2020-10-17, 2), (F101, 2020-10-16, 1), (H201, 2020-10-16, 2))`. Which of the SQL statements results in the largest value?**</span> *[17. AP (BSCS) - 2021 & 23. AME(IT) - 2020]*  
(a) `SELECT AVG(Quantity) FROM DeliveryRecord WHERE ProductId = 'F101'` | (b) `SELECT COUNT(*) FROM DeliveryRecord` | (c) `SELECT MAX(Quantity) FROM DeliveryRecord` | (d) `SELECT SUM(Quantity) FROM DeliveryRecord WHERE Date = '2020-10-16'`  
<span style="color: #15803D;">**Answer: (b) `SELECT COUNT(*) FROM DeliveryRecord`**</span>  
**ব্যাখ্যা:** (a) AVG = $(3+1)/2 = 2$, (b) **COUNT(\*) = 4**, (c) MAX = 3, (d) SUM = $1+2 = 3$। তাই সর্বোচ্চ মান **4**।

---

## Part 3: Normalization, Data Types, Views, Triggers & SQL Processing (23)

<span style="color: #1D4ED8;">**69. What is normalization?**</span> *[35. Janata Bank — AEO-(IT) - 2015]*  
(a) To Remove Redundancy | (b) To make Database | (c) To make data meaningful | (d) To make database Consistency  
<span style="color: #15803D;">**Answer: (a) To Remove Redundancy**</span>  
**ব্যাখ্যা:** **Normalization**-এর মূল উদ্দেশ্য হলো ডেটার পুনরাবৃত্তি (Redundancy) কমানো এবং Update/Insert/Delete anomaly দূর করা।

<span style="color: #1D4ED8;">**70. ___ reduces redundancy and improves integrity:**</span> *[6. 49th Special BCS-2025 (Computer Science)]*  
(a) Indexing | (b) Normalization | (c) Denormalization | (d) Partitioning  
<span style="color: #15803D;">**Answer: (b) Normalization**</span>  
**ব্যাখ্যা:** Normalization ডেটার অসামঞ্জস্য ও অপ্রয়োজনীয় পুনরাবৃত্তি দূর করে Data Integrity নিশ্চিত করে।

<span style="color: #1D4ED8;">**71. Which one is correct in case of normalization —**</span> *[11. Officer IT - OCT’2024]*  
(a) Normalization maximizes duplicates | (b) Normalization reduces duplicates | (c) Normalization eliminates duplicates | (d) Normalization increases duplicates  
<span style="color: #15803D;">**Answer: (b) Normalization reduces duplicates**</span>  
**ব্যাখ্যা:** Normalization ডুপ্লিকেট ডেটা কমায় (Foreign Key রেফারেন্সের কারণে সম্পূর্ণ শূন্য হয় না, বরং সর্বনিম্ন পর্যায়ে কমায়)।

<span style="color: #1D4ED8;">**72. Repeated data exist at —**</span> *[33. Bangladesh Bank — (AP) Preliminary Exam - 2016]*  
(a) unnormalized | (b) 1NF | (c) 2NF | (d) 3NF  
<span style="color: #15803D;">**Answer: (a) unnormalized**</span>  
**ব্যাখ্যা:** Unnormalized টেবিলে Repeating groups ও পুনরাবৃত্তিমূলক ডেটা বিদ্যমান থাকে।

<span style="color: #1D4ED8;">**73. In the normal form, a composite attribute is ___ converted to individual attributes.**</span> *[27. Combined 3 Bank (AP) - 16-11-2018]*  
(a) First | (b) Second | (c) Third | (d) Fourth  
<span style="color: #15803D;">**Answer: (a) First**</span>  
**ব্যাখ্যা:** **1NF (First Normal Form)**-এ প্রতিটি সেলে কেবল Atomic (একক) মান থাকে এবং Composite বা Multi-valued অ্যাট্রিবিউট ভেঙে ফেলা হয়।

<span style="color: #1D4ED8;">**74. Consider the following table named “Course” — (Course Title: Web Programming, Content: Python, CSS, JS). What is the main problem/anomalies in the Course table?**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) Attribute name is not correct | (b) Table is larger | (c) Attribute has multiple value | (d) It has functional dependency  
<span style="color: #15803D;">**Answer: (c) Attribute has multiple value**</span>  
**ব্যাখ্যা:** Content কলামে একাধিক মান (`Python, CSS, JS`) থাকায় এটি 1NF লঙ্ঘন করেছে (Multi-valued attribute সমস্যা)।

<span style="color: #1D4ED8;">**75. If you are told to remove the inconsistency from the COURSE table which normalization technique will you use?**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) 1NF | (b) 2NF | (c) 3NF | (d) BCNF  
<span style="color: #15803D;">**Answer: (a) 1NF**</span>  
**ব্যাখ্যা:** উপরের Course টেবিলের Multi-valued অ্যাট্রিবিউট সমস্যা দূর করতে **1NF** প্রয়োগ করতে হবে।

<span style="color: #1D4ED8;">**76. Which normal form primarily eliminates partial functional dependencies on a candidate key?**</span> *[1. Combined Bank (AP)-31.10.2026, 2. ANE/ANSE-2026, 5. SO(IT)-2026, 14. AME & 23. AME(IT)-2020]*  
(a) First Normal Form (1NF) | (b) Second Normal Form (2NF) | (c) Third Normal Form (3NF) | (d) Boyce-Codd Normal Form (BCNF)  
<span style="color: #15803D;">**Answer: (b) Second Normal Form (2NF)**</span>  
**ব্যাখ্যা:** 1NF-এ থাকার পাশাপাশি কোনো Non-prime attribute যদি Candidate Key-এর একটি অংশের ওপর নির্ভরশীল থাকে (**Partial Dependency**), তবে **2NF** দিয়ে তা দূর করা হয়।

<span style="color: #1D4ED8;">**77. Which normal form eliminates transitive dependencies of non-key attributes on candidate keys?**</span> *[1. Combined Bank (AP)-31.10.2026]*  
(a) First Normal Form (1NF) | (b) Second Normal Form (2NF) | (c) Third Normal Form (3NF) | (d) Fourth Normal Form (4NF)  
<span style="color: #15803D;">**Answer: (c) Third Normal Form (3NF)**</span>  
**ব্যাখ্যা:** Non-key attribute যদি আরেকটি Non-key attribute-এর ওপর নির্ভর করে ($A \to B \to C$, **Transitive Dependency**), তবে **3NF** দিয়ে তা দূর করা হয়।

<span style="color: #1D4ED8;">**78. The table in below violates the normal forms. Which normal form it violates**</span> *[20. AP- September’2020]*  
(a) All of normal forms listed here | (b) 3NF | (c) 2NF | (d) 1NF  
<span style="color: #15803D;">**Answer: (b) 3NF**</span>  
**ব্যাখ্যা:** টেবিলটিতে Non-key-এর মধ্যে Transitive Dependency থাকায় এটি **3NF** লঙ্ঘন করে।

<span style="color: #1D4ED8;">**79. If a table is normalized so that all its determinants are candidate keys then, the table is in?**</span> *[11. Officer IT - OCT’2024]*  
(a) 1NF | (b) 2NF | (c) 3NF | (d) BCNF  
<span style="color: #15803D;">**Answer: (d) BCNF**</span>  
**ব্যাখ্যা:** **BCNF (Boyce-Codd Normal Form)**-এর শর্ত হলো প্রতিটি Non-trivial functional dependency $X \to Y$-এর জন্য $X$ অবশ্যই একটি **Super Key / Candidate Key** হতে হবে।

<span style="color: #1D4ED8;">**80. Which normalizations use functional dependency?**</span> *[12. BCC-AP - 2023]*  
**Answer: Second Normal Form (2NF), Third Normal Form (3NF) and BCNF (Boyce-Codd Form)**  
**ব্যাখ্যা:** 1NF কাজ করে Atomic value নিয়ে; **2NF, 3NF ও BCNF** মূলত Functional Dependency (FD) ভিত্তিক (4NF কাজ করে Multi-valued dependency নিয়ে)।

<span style="color: #1D4ED8;">**81. What is the maximum length of the varchar of the database?**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) 35000 | (b) 100 | (c) 65535 | (d) 255  
<span style="color: #15803D;">**Answer: (c) 65535**</span>  
**ব্যাখ্যা:** MySQL-এ `VARCHAR`-এর সর্বোচ্চ সারি-সীমা হলো **65,535 bytes** (Exam 22-এ টাইপো হয়ে 65515 ছাপা হয়েছিল)।

<span style="color: #1D4ED8;">**82. In a table attribute named interest is defined as follows `interest numeric(2,1)` then which one is the correct format for the interest column?**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) 65.2 | (b) 7.2 | (c) 19.02 | (d) 1.03  
<span style="color: #15803D;">**Answer: (b) 7.2**</span>  
**ব্যাখ্যা:** `numeric(2, 1)` মানে মোট **২টি** অঙ্ক (precision = 2) এবং দশমিকের পর **১টি** অঙ্ক (scale = 1), অর্থাৎ **7.2**।

<span style="color: #1D4ED8;">**83. Which one is not the step of SQL query processing?**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) Parsing | (b) Translation | (c) Optimization | (d) none  
<span style="color: #15803D;">**Answer: (d) none**</span>  
**ব্যাখ্যা:** SQL query processing-এর ধাপগুলো হলো: Parsing & Translation $\to$ Optimization $\to$ Evaluation। অর্থাৎ উপরের সবগুলোই ধাপ।

<span style="color: #1D4ED8;">**84. What is the advantage of using CASE while doing the update operation?**</span> *[20. AP- September’2020]*  
(a) No proper sequence is required to maintain | (b) It is much easier to write code with Case keyword | (c) Update with case provides significant time improvement | (d) None of this above  
<span style="color: #15803D;">**Answer: (c) Update with case provides significant time improvement**</span>  
**ব্যাখ্যা:** `CASE` ব্যবহার করে একাধিক `UPDATE` স্টেটমেন্টের বদলে একসাথে সিঙ্গেল টেবিল-স্ক্যানে আপডেট করা যায়, ফলে **সময় বাঁচে (significant time improvement)**।

<span style="color: #1D4ED8;">**85. We can create a “View” of a relation using the “create view_name” command in SQL. Analyze the following information about view and find which option is correct?**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) View is not visible to user | (b) It is not a virtual table | (c) It is not a part of the logical model | (d) View cannot be updated  
<span style="color: #15803D;">**Answer: (c) It is not a part of the logical model**</span>  
<span style="color: #DC2626;">**Warning (Printed Key Note):**</span> Exam 18-এ উত্তর **(c)** (View হলো External/View level-এর অংশ, মূল Logical Schema-র অংশ নয়) দেওয়া হয়েছে, আর Exam 22-এ ভুলক্রমে (a) ছাপা হয়েছে।

<span style="color: #1D4ED8;">**86. In SQL, the ___ command is used to recompile a view.**</span> *[26. Combined Bank — Sonali & Janata Officer (IT) - 2019]*  
(a) COMPILE VIEW | (b) DEFINE VIEW | (c) ALTER VIEW | (d) CREATE VIEW  
<span style="color: #15803D;">**Answer: (c) ALTER VIEW**</span>  
**ব্যাখ্যা:** Oracle/SQL-এ বিদ্যমান View পরিবর্তন বা রিকম্পাইল করতে `ALTER VIEW` (`ALTER VIEW view_name COMPILE`) ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**87. ___ is a statement that is executed automatically by the system.**</span> *[28. Combined Bank — AME - 30-11-2018]*  
(a) Trigger constraint | (b) assertion | (c) durability | (d) integrity  
<span style="color: #15803D;">**Answer: (a) Trigger constraint**</span>  
**ব্যাখ্যা:** কোনো নির্দিষ্ট ডেটাবেজ ইভেন্ট (`INSERT`, `UPDATE`, `DELETE`) ঘটলে সিস্টেম স্বয়ংক্রিয়ভাবে **Trigger** নির্বাহ করে।

<span style="color: #1D4ED8;">**88. Which of the following is an SQL trigger supported by Oracle?**</span> *[30. ICB (AP) Preliminary Exam-2017]*  
(a) BEFORE | (b) INSTEAD OF | (c) After | (d) All the above  
<span style="color: #15803D;">**Answer: (d) All the above**</span>  
**ব্যাখ্যা:** Oracle-এ **BEFORE**, **AFTER**, এবং View-এর জন্য **INSTEAD OF** — এই তিন ধরনের ট্রিগারই সমর্থিত।

<span style="color: #1D4ED8;">**89. What does a COMMIT statement do to a CURSOR?**</span> *[28. Combined Bank — AME - 30-11-2018]*  
(a) Open the cursor | (b) Fetch the cursor | (c) Close the cursor | (d) None of this  
<span style="color: #15803D;">**Answer: (d) None of this**</span>  
**ব্যাখ্যা:** সাধারণত `COMMIT` ট্রানজ্যাকশন স্থায়ী করে; এটি Cursor open বা fetch করে না (Standard SQL-এ `WITH HOLD` ছাড়া close করতে পারে, কিন্তু Oracle-এ open থাকে — প্রিন্টেড উত্তর `d`)।

<span style="color: #1D4ED8;">**90. A major challenge in mixing SQL with a general-purpose language is mismatching in the:**</span> *[25. AP- Probashi Kallyan Bank-September'2019]*  
(a) Definition of data | (b) Manipulation of data | (c) Execution of data | (d) Output of data  
<span style="color: #15803D;">**Answer: (b) Manipulation of data**</span>  
**ব্যাখ্যা:** SQL সেট-ভিত্তিক (set-oriented) আর C/Java-এর মতো ভাষা record-ভিত্তিক (tuple-at-a-time), একে **Impedance Mismatch** (Manipulation of data) বলে।

<span style="color: #1D4ED8;">**91. Once connection is set up, program can send SQL commands to database by using:**</span> *[25. AP- Probashi Kallyan Bank-September'2019]*  
(a) SQLExcelConn | (b) SQLDirect | (c) SQLExcelDirect | (d) SQLConnect  
<span style="color: #15803D;">**Answer: (d) SQLConnect**</span>  
**ব্যাখ্যা:** ODBC-তে ডেটাবেজ সংযোগ স্থাপন করে SQL কমান্ড পাঠানোর মূল ফাংশন হলো `SQLConnect`।

---

## Part 4: Transactions, ACID Properties, Concurrency Control & Recovery (17)

<span style="color: #1D4ED8;">**92. What does ACID stand for in database transactions?**</span> *[8. Officer IT-2026]*  
(a) All Columns in Database | (b) Atomicity, Consistency, Isolation, Durability | (c) Automated Commit in Database | (d) Association of Conditions in Data  
<span style="color: #15803D;">**Answer: (b) Atomicity, Consistency, Isolation, Durability**</span>  
**ব্যাখ্যা:** ডেটাবেজ ট্রানজ্যাকশনের ৪টি মৌলিক বৈশিষ্ট্য হলো **ACID** (**A**tomicity, **C**onsistency, **I**solation, **D**urability)।

<span style="color: #1D4ED8;">**93. Which one is not an ACID property?**</span> *[6. 49th Special BCS-2025 (Computer Science)]*  
(a) Authenticity | (b) Consistency | (c) Isolation | (d) Durability  
<span style="color: #15803D;">**Answer: (a) Authenticity**</span>  
**ব্যাখ্যা:** **Authenticity** সাইবার সিকিউরিটির ধারণা, ACID প্রপার্টি নয়।

<span style="color: #1D4ED8;">**94. Which one of these is not included in ACID properties of database?**</span> *[11. Officer IT - OCT’2024 & 23. AME(IT) - 2020]*  
(a) Atomicity | (b) Consistency | (c) Durability | (d) Display  
<span style="color: #15803D;">**Answer: (d) Display**</span>  
**ব্যাখ্যা:** **Display** (বা Exam 23-এর **Quality**) ACID প্রপার্টির অংশ নয়।

<span style="color: #1D4ED8;">**95. "Either all of its operations are executed or none." — this refers to:**</span> *[6. 49th Special BCS-2025 (Computer Science)]*  
(a) Consistency | (b) Isolation | (c) Atomicity | (d) Durability  
<span style="color: #15803D;">**Answer: (c) Atomicity**</span>  
**ব্যাখ্যা:** **Atomicity** (All-or-Nothing নীতি) নিশ্চিত করে যে একটি ট্রানজ্যাকশনের সব ধাপ সম্পন্ন হবে, নতুবা সম্পূর্ণ Rollback হবে।

<span style="color: #1D4ED8;">**96. A bank transfer crashes after debiting one account but before crediting the other; the system rolls back the debit. Which ACID property ensures this?**</span> *[1. Combined Bank (AP)-31.10.2026 & 10. Bangladesh Bank AD (ICT) - February’2025]*  
(a) Isolation | (b) Consistency | (c) Durability | (d) Atomicity  
<span style="color: #15803D;">**Answer: (d) Atomicity**</span>  
**ব্যাখ্যা:** টাকা ডেবিট হওয়ার পর ক্রেডিট হওয়ার আগেই সিস্টেম ক্র্যাশ করলে **Atomicity** স্বয়ংক্রিয়ভাবে ডেবিটটি বাতিল (Rollback) করে দেয়।

<span style="color: #1D4ED8;">**97. Which property of ACID guarantees that a transaction's changes are committed completely or rolled back?**</span> *[2. ANE/ANSE-25109 (BSCS)-16.10.2026]*  
(a) Consistency | (b) Isolation | (c) Atomicity | (d) Durability  
<span style="color: #15803D;">**Answer: (c) Atomicity**</span>  
**ব্যাখ্যা:** সম্পূর্ণ Commit অথবা সম্পূর্ণ Rollback নিশ্চিত করে **Atomicity**।

<span style="color: #1D4ED8;">**98. It is a necessary requirement that the transaction is guaranteed to complete or is never started, so that an inconsistent state would not be visible except during the execution of the transaction. Such a property of transaction is known as-**</span> *[20. AP- September’2020]*  
(a) Atomicity | (b) Consistency | (c) Isolation | (d) Durability  
<span style="color: #15803D;">**Answer: (a) Atomicity**</span>  
**ব্যাখ্যা:** ট্রানজ্যাকশন আংশিক অবস্থায় স্থায়ী না হওয়া নিশ্চিত করে **Atomicity**।

<span style="color: #1D4ED8;">**99. After a transaction completed successfully, the changes it has made to the database persist, even if there are system failures. This property of transaction is known as-**</span> *[23. AME(IT)- Sonali, Janata & RAKUB- 2020 & 12. BCC-AP - 2023]*  
(a) Atomicity | (b) Consistency | (c) Isolation | (d) Durability  
<span style="color: #15803D;">**Answer: (d) Durability**</span>  
**ব্যাখ্যা:** ট্রানজ্যাকশন `COMMIT` হওয়ার পর পাওয়ার ফেইল বা সিস্টেম ক্র্যাশ হলেও ডেটা স্থায়ীভাবে সংরক্ষিত থাকাকে **Durability** বলে।

<span style="color: #1D4ED8;">**100. A transaction completes its execution is said to be —**</span> *[13. NPCBL-2023]*  
(a) Committed | (b) Aborted | (c) Rolled back | (d) Successful  
<span style="color: #15803D;">**Answer: (a) Committed**</span>  
**ব্যাখ্যা:** ট্রানজ্যাকশন সফলভাবে শেষ হলে তাকে **Committed** অবস্থা বলে।

<span style="color: #1D4ED8;">**101. Which command can we use to save all transactions?**</span> *[6. 49th Special BCS-2025 (Computer Science)]*  
(a) save point | (b) commit | (c) save | (d) rollback  
<span style="color: #15803D;">**Answer: (b) commit**</span>  
**ব্যাখ্যা:** TCL (Transaction Control Language)-এ পরিবর্তন স্থায়ীভাবে সেভ করতে `COMMIT` এবং বাতিল করতে `ROLLBACK` ব্যবহৃত হয়।

<span style="color: #1D4ED8;">**102. Two transactions execute concurrently. One transaction updates an account balance, while another reads the balance before the first transaction commits. Which anomaly may occur if the second transaction reads the uncommitted value?**</span> *[1. Combined Bank (AP)-31.10.2026]*  
(a) Lost update | (b) Dirty read | (c) Phantom read | (d) Deadlock  
<span style="color: #15803D;">**Answer: (b) Dirty read**</span>  
**ব্যাখ্যা:** কোনো ট্রানজ্যাকশন `COMMIT` করার আগেই তার অপরিবর্তিত বা অস্থায়ী ডেটা আরেকটি ট্রানজ্যাকশন পড়ে ফেললে তাকে **Dirty Read** (Uncommitted Dependency) বলে।

<span style="color: #1D4ED8;">**103. Cascadeless schedules prevent:**</span> *[7. 49th Special BCS-2025 (ICT)]*  
(a) deadlocks | (b) aborts | (c) reading uncommitted data | (d) Long transactions  
<span style="color: #15803D;">**Answer: (c) reading uncommitted data**</span>  
**ব্যাখ্যা:** **Cascadeless Schedule**-এ একটি ট্রানজ্যাকশন অন্যটির commit হওয়ার আগে তার লেখা ডেটা পড়তে পারে না; ফলে **Dirty Read** এবং Cascading Abort বন্ধ হয়।

<span style="color: #1D4ED8;">**104. In database transaction scheduling, a schedule is conflict-serializable if and only if its precedence graph is:**</span> *[1. Combined Bank (AP)-31.10.2026]*  
(a) Complete | (b) Connected | (c) Acyclic | (d) Strongly connected  
<span style="color: #15803D;">**Answer: (c) Acyclic**</span>  
**ব্যাখ্যা:** একটি Schedule তখনই **Conflict-Serializable** হয় যখন তার Precedence Graph-এ কোনো চক্র থাকে না অর্থাৎ এটি **Acyclic (DAG)** হয়।

<span style="color: #1D4ED8;">**105. The two phase locking protocol consists of ___**</span> *[1. Combined Bank (AP)-31.10.2026 & 2. ANE/ANSE-25109 (BSCS)-16.10.2026]*  
(a) growing & shrinking phase | (b) shrinking & creation phase | (c) creation & growing phase | (d) destruction & creation phase  
<span style="color: #15803D;">**Answer: (a) growing & shrinking phase**</span>  
**ব্যাখ্যা:** **2PL (Two-Phase Locking)**-এ দুটি ধাপ থাকে: **Growing Phase** (শুধু lock নেওয়া যায়, ছাড়া যায় না) এবং **Shrinking Phase** (শুধু lock ছাড়া যায়, নতুন নেওয়া যায় না)।

<span style="color: #1D4ED8;">**106. Strict two-phase locking holds —**</span> *[7. 49th Special BCS-2025 (ICT)]*  
(a) All locks | (b) Only read locks | (c) only write locks | (d) No locks  
<span style="color: #15803D;">**Answer: (a) All locks**</span>  
**ব্যাখ্যা:** **Rigorous/Strict 2PL**-এ ট্রানজ্যাকশন commit বা abort না হওয়া পর্যন্ত **সব Exclusive (ও Shared) লক** ধরে রাখা হয়।

<span style="color: #1D4ED8;">**107. A shared lock allows which of the following type of transaction to occur?**</span> *[28. Combined Bank — AME - 30-11-2018]*  
(a) Delete | (b) Insert | (c) Read | (d) Update  
<span style="color: #15803D;">**Answer: (c) Read**</span>  
**ব্যাখ্যা:** **Shared Lock (S-Lock)** শুধু **Read** অপারেশনের অনুমতি দেয়; Write/Update/Delete-এর জন্য **Exclusive Lock (X-Lock)** লাগে।

<span style="color: #1D4ED8;">**108. Write-ahead logging requires:**</span> *[7. 49th Special BCS-2025 (ICT)]*  
(a) Data first, log later | (b) No redo phase | (c) log record flushed before data page | (d) None of the above  
<span style="color: #15803D;">**Answer: (c) log record flushed before data page**</span>  
**ব্যাখ্যা:** **WAL (Write-Ahead Logging)** নিয়ম অনুযায়ী মূল ডেটা পেজ ডিস্কে লেখার আগেই সংশ্লিষ্ট **Log record** ডিস্কে flush করতে হয়, যাতে ক্র্যাশ রিকভারি সম্ভব হয়।

---

## Part 5: Indexing, Storage, Data Warehousing, Data Mining & Architecture (13)

<span style="color: #1D4ED8;">**109. What is the role of an index in a database?**</span> *[6. 49th Special BCS-2025 (Computer Science)]*  
(a) To store large binary objects | (b) To store data integrity constraints | (c) To boost the speed of data retrieval operations | (d) To group the related table together  
<span style="color: #15803D;">**Answer: (c) To boost the speed of data retrieval operations**</span>  
**ব্যাখ্যা:** ডেটাবেজে **Index** ব্যবহার করলে পুরো টেবিল স্ক্যান না করে দ্রুত ডেটা খুঁজে পাওয়া যায় (Query retrieval speed বাড়ে)।

<span style="color: #1D4ED8;">**110. Which one makes data access from a database faster?**</span> *[10. Bangladesh Bank AD (ICT) - February’2025]*  
(a) Indexing | (b) Normalization | (c) Denormalization | (d) All of the above  
<span style="color: #15803D;">**Answer: (a) Indexing**</span>  
**ব্যাখ্যা:** ডেটা দ্রুত অ্যাক্সেস বা সার্চ করার প্রধান কৌশল হলো **Indexing**।

<span style="color: #1D4ED8;">**111. Which data structure is used for indexing?**</span> *[28. Combined Bank — AME - 30-11-2018]*  
(a) Binary tree | (b) B+ tree | (c) Stack | (d) Link List  
<span style="color: #15803D;">**Answer: (b) B+ tree**</span>  
**ব্যাখ্যা:** আধুনিক RDBMS-এ ইনডেক্সিংয়ের জন্য **B+ Tree** স্ট্যান্ডার্ড হিসেবে ব্যবহৃত হয় (ডিস্ক I/O কমায় ও range query দ্রুত করে)।

<span style="color: #1D4ED8;">**112. Which one is true for a B+ tree?**</span> *[6. 49th Special BCS-2025 (Computer Science)]*  
(a) Internal nodes store only actual data | (b) Leaf nodes store actual data | (c) Does not maintain sorted data | (d) Retrieval of data is slower  
<span style="color: #15803D;">**Answer: (b) Leaf nodes store actual data**</span>  
**ব্যাখ্যা:** **B+ Tree**-তে Internal node-এ শুধু key/pointer থাকে, আর **Leaf node**-এ প্রকৃত ডেটা (বা record pointer) থাকে এবং leaf-গুলো linked list-এ যুক্ত থাকে।

<span style="color: #1D4ED8;">**113. A B tree can contain a maximum of 7 pointers in a node. What is the minimum number of keys in leaves?**</span> *[13. NPCBL-2023]*  
(a) 6 | (b) 3 | (c) 4 | (d) 7  
<span style="color: #15803D;">**Answer: (b) 3**</span>  
**ব্যাখ্যা:** Order $p = 7$ হলে একটি B-Tree পাতায় ন্যূনতম key সংখ্যা = $\lceil p/2 \rceil - 1 = \lceil 7/2 \rceil - 1 = 4 - 1 = \mathbf{3}$।

<span style="color: #1D4ED8;">**114. Bitmap indexes are particularly well-suited for:**</span> *[7. 49th Special BCS-2025 (ICT)]*  
(a) High-cardinality columns | (b) Low-cardinality columns | (c) large text fields | (d) JSON  
<span style="color: #15803D;">**Answer: (b) Low-cardinality columns**</span>  
**ব্যাখ্যা:** **Bitmap Index** সবচেয়ে কার্যকর হয় **Low-cardinality** কলামে (যেখানে ভিন্ন মানের সংখ্যা কম, যেমন Gender: Male/Female বা Account_Status: Active/Inactive)।

<span style="color: #1D4ED8;">**115. Related records of the different relations can be stored on the same block using which file organization technique?**</span> *[21. AE(IT)- Sonali, Janata & RAKUB- 2020]*  
(a) Heap file organization | (b) Sequential file organization | (c) Hashing file organization | (d) Clustering file organization  
<span style="color: #15803D;">**Answer: (d) Clustering file organization**</span>  
**ব্যাখ্যা:** দুটি ভিন্ন টেবিলের সম্পর্কিত রেকর্ডগুলোকে (যেমন `Department` ও `Employee`) একসাথে একই ডিস্ক ব্লকে রাখাকে **Clustering File Organization** বলে (Join দ্রুত হয়)।

<span style="color: #1D4ED8;">**116. Why RAID is used in database storage?**</span> *[18. ADS - Sonali Bank- November’2020 & 22. AE(IT) - 2020]*  
(a) Improve performance | (b) Reduce cost | (c) Both a & b | (d) none  
<span style="color: #15803D;">**Answer: (c) Both a & b**</span>  
**ব্যাখ্যা:** **RAID** (Redundant Array of Independent Disks) একাধিক ছোট/সস্তা ডিস্ক যুক্ত করে I/O পারফরম্যান্স বাড়ায় এবং খরচ কমায়।

<span style="color: #1D4ED8;">**117. In Oracle DBMS, the LGWR process is a —**</span> *[16. SO (IT) - September’2021]*  
(a) Foreground Process | (b) Background Process | (c) High Priority Process | (d) Batch Process  
<span style="color: #15803D;">**Answer: (b) Background Process**</span>  
**ব্যাখ্যা:** Oracle DBMS-এ **LGWR (Log Writer)** একটি **Background Process**, যা Redo Log Buffer থেকে Redo Log File-এ ডেটা লেখে।

<span style="color: #1D4ED8;">**118. Finding valuable patterns from the data in a database is known as —**</span> *[16. SO (IT) - September’2021]*  
(a) Data Visualization | (b) Data Mining | (c) Data Analytics | (d) All of the above  
<span style="color: #15803D;">**Answer: (b) Data Mining**</span>  
**ব্যাখ্যা:** বিশাল ডেটাবেজ থেকে লুকানো মূল্যবান প্যাটার্ন ও সম্পর্ক খুঁজে বের করাকে **Data Mining** বলে।

<span style="color: #1D4ED8;">**119. Which one of the following statements is false?**</span> *[16. SO (IT) - September’2021]*  
(a) Data mining is considered a process of extracting data from large data sets | (b) Data warehouse is the process of pooling all the relevant data together. | (c) Data warehouse is created with the data generated by Data Mining for future use. | (d) None of the above statements is false  
<span style="color: #15803D;">**Answer: (c) Data warehouse is created with the data generated by Data Mining for future use.**</span>  
**ব্যাখ্যা:** বিবৃতি **(c)** মিথ্যা; কারণ আগে বিভিন্ন উৎস থেকে ডেটা এনে **Data Warehouse** তৈরি করা হয় এবং *তারপর* সেই Data Warehouse-এর ওপর **Data Mining** চালানো হয় (উল্টোটা নয়)।

<span style="color: #1D4ED8;">**120. Market basket analysis is part of:**</span> *[19. Officer (IT) - 2020 & 24. Officer(IT) - 2020]*  
(a) Classification | (b) regression | (c) clustering | (d) association  
<span style="color: #15803D;">**Answer: (d) association**</span>  
**ব্যাখ্যা:** কোন পণ্যগুলো গ্রাহকরা একসাথে কিনে থাকেন (যেমন পাউরুটি + মাখন), তা বিশ্লেষণ করা **Association Rule Mining** (Apriori অ্যালগরিদম)-এর অংশ।

<span style="color: #1D4ED8;">**121. Dark data represents —**</span> *[29. Combined Bank — Senior Officer (IT/ICT) - 31-11-2018]*  
(a) Unused data | (b) Harmful data | (c) Highlighted data | (d) Important data  
<span style="color: #15803D;">**Answer: (a) Unused data**</span>  
**ব্যাখ্যা:** যে ডেটা প্রতিষ্ঠান সংগ্রহ ও সংরক্ষণ করে কিন্তু কখনো বিশ্লেষণ বা ব্যবহার করে না, তাকে **Dark Data (Unused data)** বলে।

---

## Quick Exam Revision Summary (একনজরে সব DBMS Concept, SQL, Formulas & Real Scenarios)

---

### 1. Relational Model, Keys & ER Diagram
| Concept / Term | Core Rule & Definition | Real-Life Banking Scenario |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**Table / Tuple / Attribute**</span> | **Relation** = Table; **Tuple** = Row (Record); **Attribute** = Column (Field); **Degree** = কলাম সংখ্যা; **Cardinality** = সারি সংখ্যা। | `Accounts` টেবিলে ৫টি কলাম থাকলে Degree = 5; ১০,০০০ গ্রাহকের সারি থাকলে Cardinality = 10,000। |
| <span style="color: #1D4ED8;">**Super / Candidate / Primary Key**</span> | **Super Key** = রো শনাক্তকারী যেকোনো সেট; **Candidate Key** = Minimal Super Key; **Primary Key** = নির্বাচিত (`UNIQUE + NOT NULL`)। | `{Account_No, NID}` Super Key; `{Account_No}` ও `{NID}` Candidate Key; `Account_No` Primary Key। |
| <span style="color: #1D4ED8;">**Foreign Key**</span> | এক টেবিলের কলাম যা অন্য টেবিলের **Primary Key**-কে রেফারেন্স করে (Referential Integrity)। | `Transactions.Account_No` রেফারেন্স করে `Accounts.Account_No`-কে। |
| <span style="color: #1D4ED8;">**ER Symbols & Mapping**</span> | **Rectangle** = Entity, **Oval** = Attribute, **Diamond** = Relationship; **Derived** = হিসাবলব্ধ (`Age/CGPA`); **Composite** = বিভাজ্য (`Name/Address`); **M:N** $\to$ নতুন Table। | `Customer` (Entity) $\leftrightarrow$ `Loan` (Entity) যদি M:N হয়, তবে `Customer_Loan` নামে ৩য় টেবিল তৈরি হবে। |
| <span style="color: #1D4ED8;">**Schema vs Instance & Data Independence**</span> | **Schema** = নকশা (স্থির); **Instance** = নির্দিষ্ট মুহূর্তের ডেটা; **Logical/Physical Independence** = নিচের স্তর বদলালে উপরের স্তর অক্ষত থাকে। | টেবিলে নতুন কলাম যোগ করলেও পুরোনো মোবাইল অ্যাপ কুয়েরি ভেঙে না যাওয়াই **Logical Data Independence**। |

---

### 2. SQL Commands, Execution Order & Joins
| SQL Category / Clause | Commands & Exact Rule | Quick Exam Example |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**DDL vs DML vs DCL vs TCL**</span> | **DDL** (Structure): `CREATE, ALTER, DROP, TRUNCATE`; **DML** (Data): `SELECT, INSERT, UPDATE, DELETE`; **DCL** (Access): `GRANT, REVOKE`; **TCL** (Tx): `COMMIT, ROLLBACK, SAVEPOINT`। | `TRUNCATE` সব সারি মোছে কিন্তু স্ট্রাকচার রাখে; `DROP` টেবিলসহ সব মোছে। |
| <span style="color: #1D4ED8;">**SQL Execution Order**</span> | `FROM` $\to$ `WHERE` $\to$ `GROUP BY` $\to$ `HAVING` $\to$ `SELECT` $\to$ `DISTINCT` $\to$ `ORDER BY` | `WHERE` সারিকে ফিল্টার করে (`SUM/COUNT` চলে না); `HAVING` গ্রুপকে ফিল্টার করে (`SUM/COUNT` চলে)। |
| <span style="color: #1D4ED8;">**SQL Joins**</span> | **INNER** = কেবল ম্যাচিং; **LEFT/RIGHT/FULL OUTER** = অমিল সারিও (`NULL` সহ) দেখায়। | সব গ্রাহক ও তাদের লোন (যাদের লোন নেই তারাও) দেখতে **LEFT JOIN**। |
| <span style="color: #1D4ED8;">**Relational Algebra**</span> | **Unary**: $\sigma$ (Select), $\pi$ (Project), $\rho$ (Rename); **Binary**: $\cup$ (Union), $-$ (Diff), $\times$ (Cartesian), $\bowtie$ (Join)। | `SELECT marks FROM Students WHERE marks > 80` $\equiv \pi_{marks}(\sigma_{marks>80}(Students))$। |

---

### 3. Normalization & Functional Dependencies (1NF $\to$ BCNF)
| Normal Form | Eliminates What? (Rule) | Example / Violation |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**1NF (First Normal Form)**</span> | **Multi-valued / Composite attributes** ও Repeating groups দূর করে (প্রতি সেলে ১টি Atomic মান)। | `Content: Python, CSS, JS` এক সেলে থাকলে 1NF ভঙ্গ হয়। |
| <span style="color: #1D4ED8;">**2NF (Second Normal Form)**</span> | 1NF + **Partial Functional Dependency** দূর করে (Non-key কলাম Composite Key-র অংশের ওপর নির্ভর করবে না)। | `(StudentID, CourseID) -> CourseName` হলে Partial Dependency। |
| <span style="color: #1D4ED8;">**3NF (Third Normal Form)**</span> | 2NF + **Transitive Dependency** দূর করে ($A \to B \to C$ যেখানে $B, C$ Non-key)। | `EmpID -> DeptID -> DeptName` হলে 3NF ভঙ্গ হয়। |
| <span style="color: #1D4ED8;">**BCNF (Boyce-Codd NF)**</span> | প্রতিটি Non-trivial FD $X \to Y$-এর বামপাশ (**Determinant $X$**) অবশ্যই **Candidate/Super Key** হতে হবে। | ৩টি শর্তের মধ্যে সবচেয়ে শক্তিশালী (3NF-এর চেয়ে কঠোর)। |

---

### 4. ACID, Transactions, Concurrency & Indexing
| Concept / Mechanism | Key Rule / Formula | Banking & Exam Scenario |
| :--- | :--- | :--- |
| <span style="color: #1D4ED8;">**ACID Properties**</span> | **Atomicity** (All or Nothing), **Consistency** (Valid state), **Isolation** (Concurrent safety), **Durability** (Persists after `COMMIT` + WAL)। | ডেবিট হওয়ার পর ক্র্যাশ হলে **Atomicity** Rollback করে; `COMMIT`-এর পর পাওয়ার গেলে **Durability** ডেটা বাঁচায়। |
| <span style="color: #1D4ED8;">**Concurrency & 2PL**</span> | **Dirty Read** = Uncommitted ডেটা পড়া; **Conflict-Serializable** $\iff$ Precedence Graph **Acyclic**; **2PL** = Growing + Shrinking phase; **Strict 2PL** = Commit পর্যন্ত সব lock ধরে রাখা। | একাউন্ট ব্যালেন্স আপডেট `COMMIT` হওয়ার আগেই অন্যজন পড়লে **Dirty Read** হয়। |
| <span style="color: #1D4ED8;">**Indexing (B+ Tree & Bitmap)**</span> | **B+ Tree** = Leaf node-এ ডেটা/pointer থাকে (Range query দ্রুত); **B-Tree** min keys $= \lceil p/2 \rceil - 1$; **Bitmap Index** = **Low-cardinality** কলামের জন্য সেরা। | `Gender` বা `Account_Status`-এ **Bitmap Index**; `Account_No` রেঞ্জ সার্চে **B+ Tree**। |
| <span style="color: #1D4ED8;">**Data Warehouse vs Mining**</span> | **Data Warehouse** = একাধিক উৎস থেকে ডেটা একত্র করা; **Data Mining** = প্যাটার্ন খোঁজা (Market Basket = **Association**); **Dark Data** = সংরক্ষিত কিন্তু অব্যবহৃত ডেটা। | আগে **Data Warehouse** তৈরি হয়, তারপর তার ওপর **Data Mining** চালানো হয়। |





## Database Management System (DBMS) — Comprehensive Revision Guide for Bangladesh Bank AD (ICT)

আপলোডকৃত ফাইলের **মোট ১২১টি বিগত পরীক্ষার প্রশ্ন** বিশ্লেষণ করে **Bangladesh Bank Assistant Director (ICT)** প্রিলিমিনারি পরীক্ষার উপযোগী একটি পূর্ণাঙ্গ, টপিক-ভিত্তিক এবং কনসেপ্ট-নির্ভর রিভিশন গাইড নিচে উপস্থাপন করা হলো।

---

## ১. Database Architecture, Abstraction ও Data Models (প্রশ্ন: ২৬–২৯, ৩৩–৩৪)

### ১.১ মৌলিক পরিভাষা ও ডেটাবেজ প্রকারভেদ

* **Metadata (মেটাডেটা):** "Data about data" বা ডেটা সম্পর্কে বর্ণনামূলক তথ্যকে Metadata বলে (যেমন: কলামের নাম, Data Type, সাইজ, Constraint)। এটি **Data Dictionary** বা System Catalog-এ সংরক্ষিত থাকে।


* **Schema vs. Instance:**
* **Database Schema:** ডেটাবেজের সামগ্রিক যৌক্তিক নকশা বা কাঠামো (Blueprint), যা সচরাচর পরিবর্তন হয় না।
* **Database Instance (Snapshot):** কোনো একটি নির্দিষ্ট মুহূর্তে ডেটাবেজে সংরক্ষিত প্রকৃত ডেটার সমষ্টি।




* **Flat-File Database:** একটিমাত্র টেবিল বা টেক্সট ফাইলে (যেমন CSV) ডেটা সংরক্ষণের পদ্ধতি। এতে রিলেশনশিপ বা জটিল ইন্ডেক্সিং থাকে না, তাই এটি কেবল **Small group situation** বা সীমিত পরিসরের ডেটার জন্য উপযোগী।


* **Relational (RDBMS) vs. NoSQL Database:**

| বৈশিষ্ট্য | Relational Database (RDBMS) | NoSQL Database |
| --- | --- | --- |
| **ডেটা মডেল** | Structured (Row ও Column ভিত্তিক টেবিল) | Unstructured / Semi-structured (Document, Key-Value, Graph, Column-family) |
| **স্কিমা (Schema)** | Pre-defined ও Rigid Schema | Dynamic / Flexible Schema |
| **প্রধান বৈশিষ্ট্য** | **ACID** Compliance নিশ্চিত করে | **BASE** (Basically Available, Soft state, Eventual consistency) অনুসরণ করে |
| **উদাহরণ** | MySQL, Oracle, PostgreSQL, MS SQL Server | **MongoDB** (Document), Redis (Key-Value), Cassandra (Column), Neo4j (Graph)

 |

### ১.২ Three-Schema Architecture ও Data Independence

ডেটাবেজের অভ্যন্তরীণ জটিলতা ব্যবহারকারীর কাছ থেকে আড়াল করতে (**Data Abstraction**) তিনটি স্তর ব্যবহৃত হয়:

1. **Physical Level (Internal Level):** হার্ডডিস্কে ডেটা কীভাবে বাইট আকারে সংরক্ষিত আছে এবং কোন File Organization বা Index ব্যবহৃত হচ্ছে তা নির্ধারণ করে (সর্বনিম্ন স্তর)।
2. **Logical Level (Conceptual Level):** ডেটাবেজে **কী কী ডেটা সংরক্ষিত আছে এবং তাদের মধ্যে কী সম্পর্ক (Relationships)** রয়েছে তা নির্ধারণ করে। DBA মূলত এই স্তরে কাজ করেন।


3. **View Level (External Level):** নিরাপত্তা ও সুবিধার জন্য প্রতিটি ব্যবহারকারী গ্রুপকে ডেটাবেজের নির্দিষ্ট অংশ দেখায় (সর্বোচ্চ স্তর)।

> **Data Independence (ডেটা স্বাধীনতা):** নিচের স্তরের স্কিমা পরিবর্তন করলে তার ঠিক উপরের স্তরের স্কিমা বা অ্যাপ্লিকেশন প্রোগ্রাম পরিবর্তন করার প্রয়োজন না হওয়াকে Data Independence বলে।
> 
> 
> * **Physical Data Independence:** Physical schema পরিবর্তন (যেমন—SSD-তে স্থানান্তর বা নতুন B+ Tree ইন্ডেক্স যোগ) করলে Logical schema অপরিবর্তিত থাকে।
> * **Logical Data Independence:** Logical schema পরিবর্তন (যেমন—টেবিলে নতুন কলাম যোগ) করলে External View বা অ্যাপ্লিকেশন কোড পরিবর্তন করতে হয় না (এটি অর্জন করা তুলনামূলক কঠিন)।
> 
> 

---

## ২. Relational Model, Keys ও Functional Dependency (প্রশ্ন: ১–১১, ২৩–২৫, ৩০)

### ২.১ রিলেশনাল মডেলের উপাদান ও পরিভাষা

* **Relation:** একটি দ্বিমাত্রিক টেবিল।
* **Tuple:** টেবিলের প্রতিটি সারি বা **Row / Record**।


* **Attribute:** টেবিলের প্রতিটি কলাম বা **Field / Category of Information**। *(বি.দ্র.: প্রশ্ন ২৫-এ প্রিন্টেড উত্তরপত্রে ভুলবশত "Group of related records" ছাপা থাকলেও তাত্ত্বিকভাবে Field হলো কলাম বা Category of Information, আর Group of related records হলো Table/File)*।


* **Domain:** একটি অ্যাট্রিবিউটের জন্য অনুমোদিত বৈধ মানের সমষ্টি।
* **Degree (Arity) vs. Cardinality:**
* $\text{Degree} = \text{টেবিলের মোট কলাম (Attribute) সংখ্যা}$


* $\text{Cardinality} = \text{টেবিলের মোট সারি (Tuple/Row) সংখ্যা}$



### ২.২ Database Keys (অত্যন্ত গুরুত্বপূর্ণ)

১. **Super Key:** এক বা একাধিক অ্যাট্রিবিউটের যেকোনো সেট যা একটি টেবিলের প্রতিটি সারি (Row)-কে স্বতন্ত্রভাবে শনাক্ত করতে পারে। (যেকোনো Super Key-এর সাথে অতিরিক্ত যেকোনো অ্যাট্রিবিউট যোগ করলেও সেটি Super Key থাকে)।
২. **Candidate Key (Minimal Super Key):** এমন একটি Super Key যার কোনো **Proper Subset নিজে Super Key নয়**। অর্থাৎ, এটিই ন্যূনতম অ্যাট্রিবিউট সেট যা দিয়ে রেকর্ডকে অনন্যভাবে চেনা যায়।
৩. **Primary Key:** একাধিক Candidate Key-এর মধ্য থেকে ডেটাবেজ ডিজাইনার যেটিকে মূল শনাক্তকারী হিসেবে নির্বাচন করেন।

* **শর্তাবলি:** এটি অবশ্যই **Unique** হতে হবে এবং এতে কোনো **NULL** মান থাকতে পারবে না (`UNIQUE + NOT NULL`)।


* **বাস্তব প্রয়োগ (প্রশ্ন ১১):** হাসপাতালে রোগীর `Name`, `Disease`, বা `Date of admission` ডুপ্লিকেট হতে পারে; তাই এগুলোর কোনোটিই Primary Key হতে পারে না—এর জন্য আলাদা `Patient_ID` তৈরি করতে হবে।
৪. **Alternate Key:** যেসব Candidate Key-কে Primary Key হিসেবে নির্বাচন করা হয়নি, সেগুলোকে Alternate Key বলে।
৫. **Unique Key:** এটিও কলামের প্রতিটি মানের স্বতন্ত্রতা (Uniqueness) নিশ্চিত করে। **পার্থক্য:** Primary Key-তে কোনো `NULL` থাকতে পারে না এবং একটি টেবিলে একটিই Primary Key থাকে; কিন্তু Unique Key-তে একটি `NULL` মান থাকতে পারে এবং একাধিক Unique Key থাকতে পারে।
৬. **Composite Key:** দুই বা ততোধিক অ্যাট্রিবিউটের সমন্বয়ে গঠিত Primary Key বা Candidate Key (যেমন: `{Student_ID, Course_ID}`)।
৭. **Foreign Key:** একটি টেবিলের এমন একটি কলাম যা অন্য কোনো টেবিলের (বা নিজের টেবিলের) **Primary Key**-কে নির্দেশ (Reference) করে।


* এটি দুটি টেবিলের মধ্যে সম্পর্ক স্থাপন করে এবং **Referential Integrity** রক্ষা করে।


* Foreign Key কলামে Duplicate মান এবং `NULL` মান থাকতে পারে।

### ২.৩ Functional Dependency ও Armstrong's Axioms

যদি কোনো রিলেশনে অ্যাট্রিবিউট $X$-এর মান জানা থাকলে অ্যাট্রিবিউট $Y$-এর মান নির্ভুলভাবে নির্ণয় করা যায়, তবে $Y$ ফাংশনালি $X$-এর ওপর নির্ভরশীল ($X \to Y$)। এখানে $X$ হলো **Determinant** এবং $Y$ হলো **Dependent**।

* **Armstrong's Inference Rules:**
* **Reflexivity:** যদি $Y \subseteq X$, তবে $X \to Y$।
* **Augmentation:** যদি $X \to Y$, তবে $XZ \to YZ$।
* **Transitivity:** যদি $X \to Y$ এবং $Y \to Z$, তবে $X \to Z$।
* **Decomposition (প্রশ্ন ৩০):** যদি $A \to BC$ হয়, তবে $A \to B$ এবং $A \to C$ উভয়ই সত্য।





---

## ৩. Entity-Relationship (ER) Model ও Relational Mapping (প্রশ্ন: ১২–২২)

### ৩.১ ER Diagram-এর প্রতীক ও উপাদান

| উপাদান (Component) | ER প্রতীক (Symbol) | উদাহরণ ও ব্যাখ্যা |
| --- | --- | --- |
| **Entity (সত্তা)** | **Rectangle (আয়তক্ষেত্র)**

 | বাস্তব জগতের স্বতন্ত্র বস্তু বা ধারণা, যেমন: `Student`, `Employee`, `Account`। *(Roll no বা Passport no কোনো Entity নয়, এগুলো Attribute)*।

 |
| **Weak Entity** | **Double Rectangle** | যার নিজস্ব Primary Key নেই এবং অস্তিত্বের জন্য Strong Entity-র ওপর নির্ভরশীল (যেমন: `Dependent` বা `Loan_Payment`)। |
| **Attribute** | **Oval / Ellipse (উপবৃত্ত)** | Entity-র বৈশিষ্ট্য (যেমন: `Roll_no`, `Salary`)। Primary Key-র নিচে Underline থাকে। |
| **Relationship** | **Diamond (রম্বস)** | দুটি Entity-র মধ্যকার সম্পর্ক (যেমন: `Enrolls`, `Works_For`)। |

### ৩.২ অ্যাট্রিবিউটের প্রকারভেদ

* **Simple vs. Composite Attribute:** যে অ্যাট্রিবিউটকে আর ছোট অর্থপূর্ণ অংশে ভাগ করা যায় না তা **Simple** (যেমন: `ID`, `Age`)। আর যেটিকে একাধিক উপ-অংশে ভাগ করা যায় তা **Composite Attribute** (যেমন: `Name` $\to$ `first_name, last_name`; `Address` $\to$ `city, zip`)।


* **Single-valued vs. Multivalued Attribute:** একটি Entity-র জন্য একটিই মান থাকলে Single-valued (`NID`), আর একাধিক মান থাকতে পারলে **Multivalued** (যেমন: `Phone_Numbers`, `Skills`—ডাবল ওভাল দিয়ে দেখানো হয়)।
* **Stored vs. Derived Attribute:** ডেটাবেজে সরাসরি সংরক্ষিত মান হলো Stored (`birth_date`), আর অন্য অ্যাট্রিবিউট থেকে হিসাব করে বের করা মান হলো **Derived Attribute** (যেমন: `birth_date` থেকে `age()`, অথবা সব কোর্সের GPA থেকে `CGPA`—ড্যাশড ওভাল দিয়ে দেখানো হয়)।



### ৩.৩ Cardinality, Participation ও টেবিল রূপান্তর (ER to Relational Table Mapping)

* **Cardinality Ratio:** দুটি Entity সেটের মধ্যে সম্পর্কের সংখ্যাগত অনুপাত—$1:1$, $1:N$, $N:1$, এবং $M:N$। দুটি Entity-র মধ্যে সম্ভাব্য Minimum Cardinality সেট হতে পারে $(0,0), (0,1), (1,0), (1,1)$ — মোট **৪টি**।


* **Participation Constraint:**
* **Total Participation (Double Line):** Entity সেটের প্রতিটি সদস্যই সম্পর্কে অংশ নিতে বাধ্য (প্রশ্ন ২০ অনুযায়ী, $E_1$ থেকে $E_2$-তে Many-to-One এবং Total participation থাকলে $E_1$-এর প্রতিটি সত্তা $E_2$-এর ঠিক একটি সত্তার সাথে যুক্ত থাকে)।


* **Partial Participation (Single Line):** কিছু সদস্য সম্পর্কে অংশ নাও নিতে পারে।



> **ER Diagram থেকে ন্যূনতম ও আদর্শ টেবিল সংখ্যা নির্ণয়ের সূত্র (প্রশ্ন ১৬–১৯):**
> * **1:1 Relationship:** সাধারণত **২টি** টেবিল (একটির Primary Key অন্যটিতে Foreign Key হিসেবে যায়; উভয় পাশে Total participation হলে ১টি টেবিলেও মার্জ করা যায়)।
> * **1:N (One-to-Many) Relationship:** আদর্শভাবে **২টি** টেবিল (One পাশের Primary Key-কে Many পাশের টেবিলে Foreign Key হিসেবে যুক্ত করা হয়)।
> 
> 
> * **M:N (Many-to-Many) Relationship:** সবসময় **৩টি** টেবিল লাগে—দুটি Entity-র জন্য ২টি এবং Relationship-এর জন্য একটি আলাদা **Junction/Bridge Table**।
> 
> 
> * **Partial Participation সহ ২টি Entity (প্রশ্ন ১৬):** ১টি রিলেশনশিপসহ ২টি Entity-তে উভয়ের Partial participation থাকলে Foreign Key পদ্ধতিতে ন্যূনতম **২টি** এবং আলাদা রিলেশন টেবিল করলে সর্বোচ্চ **৩টি** টেবিল প্রয়োজন হয়।
> 
> 
> 
> 

---

## ৪. Relational Algebra (প্রশ্ন: ৩১–৩২)

Relational Algebra হলো একটি **Procedural Query Language**, যা রিলেশনাল টেবিলের ওপর গাণিতিক অপারেশন প্রয়োগ করে নতুন রিলেশন তৈরি করে।

* **Unary Operations (একটিমাত্র টেবিলের ওপর কাজ করে):**


1. **Selection ($\sigma$):** শর্ত (`WHERE`) সাপেক্ষে নির্দিষ্ট সারি (Row) বাছাই করে।
2. **Projection ($\pi$):** নির্দিষ্ট কলাম (Column) বাছাই করে এবং ডুপ্লিকেট বাদ দেয়।
3. **Rename ($\rho$):** রিলেশন বা অ্যাট্রিবিউটের নাম পরিবর্তন করে।


* **Binary Operations (দুটি টেবিলের ওপর কাজ করে):**
* **Union ($\cup$), Set Difference ($-$), Cartesian Product ($\times$), Intersection ($\cap$), Join ($\bowtie$)**। *(বি.দ্র.: Union, Intersection, Set Difference-এর জন্য দুটি টেবিলকে অবশ্যই Union-Compatible হতে হবে অর্থাৎ কলাম সংখ্যা ও ডেটা টাইপ সমান হতে হবে)।*





**SQL থেকে Relational Algebra রূপান্তর (প্রশ্ন ৩১):**
`SELECT marks FROM STUDENTS WHERE marks > 80`


$$\equiv \pi_{\text{marks}}\left(\sigma_{\text{marks} > 80}(\text{STUDENTS})\right)$$


*(প্রথমে ভেতরে $\sigma$ দিয়ে শর্তসাপেক্ষ সারি ফিল্টার হয়, তারপর বাইরে $\pi$ দিয়ে কলাম প্রজেক্ট হয়)*।

---

## ৫. SQL (Structured Query Language) ও Query Processing (প্রশ্ন: ৩৫–৬৮, ৮১–৯১)

### ৫.১ SQL Sub-languages (DDL, DML, DCL, TCL)

1. **DDL (Data Definition Language):** ডেটাবেজের স্কিমা ও টেবিল স্ট্রাকচার তৈরি, পরিবর্তন বা মুছতে ব্যবহৃত হয় (Auto-committed)।


* কমান্ডসমূহ: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`।




2. **DML (Data Manipulation Language):** টেবিলের ভেতরের ডেটা পরিচালনা ও কুয়েরি করতে ব্যবহৃত হয়।


* কমান্ডসমূহ: `SELECT` (অনেক ক্ষেত্রে DQL বলা হয়), `INSERT`, `UPDATE`, `DELETE`।




3. **DCL (Data Control Language):** ব্যবহারকারীর অ্যাক্সেস ও অনুমতি নিয়ন্ত্রণ করে।


* কমান্ডসমূহ: `GRANT` (অনুমতি দেওয়া), `REVOKE` (অনুমতি ফিরিয়ে নেওয়া)। একাধিক ব্যবহারকারীকে সহজে অনুমতি দিতে **Role** তৈরি করে তাতে privilege দেওয়া হয়।




4. **TCL (Transaction Control Language):** DML পরিবর্তনগুলো স্থায়ী বা বাতিল করে।


* কমান্ডসমূহ: `COMMIT`, `ROLLBACK`, `SAVEPOINT`।





> **পরীক্ষার সবচেয়ে কমন ফাঁদ: `DELETE` vs. `TRUNCATE` vs. `DROP` (প্রশ্ন ৫৭–৫৯)**
> * **`DELETE` (DML):** `WHERE` ক্লজ দিয়ে নির্দিষ্ট সারি বা সব সারি মোছে; এটি লগ রাখে এবং `ROLLBACK` করা যায়।
> * **`TRUNCATE` (DDL):** টেবিলের **সব সারি একসাথে মুছে দেয় কিন্তু টেবিলের স্ট্রাকচার (কলাম ও ডেটা টাইপ) অক্ষুণ্ণ রাখে**। এটি `DELETE`-এর চেয়ে দ্রুত এবং সাধারণত `ROLLBACK` করা যায় না।
> 
> 
> * **`DROP` (DDL):** টেবিলের সব ডেটাসহ **সম্পূর্ণ টেবিল স্ট্রাকচারটিই ডেটাবেজ থেকে স্থায়ীভাবে মুছে ফেলে**।
> 
> 
> 
> 

### ৫.২ SQL Query Execution Order ও Filtering Clauses

SQL কুয়েরি লেখার ক্রম এবং ডেটাবেজ ইঞ্জিনে নির্বাহের ক্রম ভিন্ন। **Logical Execution Order:**


$$\text{FROM} \longrightarrow \text{WHERE} \longrightarrow \text{GROUP BY} \longrightarrow \text{HAVING} \longrightarrow \text{SELECT} \longrightarrow \text{DISTINCT} \longrightarrow \text{ORDER BY}$$

* সর্বপ্রথম **`FROM`** ক্লজ নির্বাহ হয় (যাতে ইঞ্জিন জানতে পারে কোন টেবিল থেকে ডেটা আনতে হবে)।


* **`WHERE` vs. `HAVING` (প্রশ্ন ৪৩–৪৫):**
* `WHERE` ক্লজ গ্রুপিংয়ের *আগে* একক সারি (Row) ফিল্টার করে; এতে কোনো Aggregate Function (`SUM`, `COUNT`, `AVG`, `MAX`, `MIN`) ব্যবহার করা যায় না।


* `HAVING` ক্লজ `GROUP BY`-এর *পরে* গঠিত গ্রুপগুলোকে ফিল্টার করে; এতে Aggregate Function ব্যবহার করা যায়।




* **`DISTINCT`:** আউটপুট থেকে ডুপ্লিকেট সারি বাদ দেয় (`SELECT DISTINCT dept FROM emp`)।


* **`ORDER BY`:** ফলাফলকে ছোট থেকে বড় (`ASC`—ডিফল্ট) বা বড় থেকে ছোট (`DESC`) ক্রমে সাজায়।


* **SQL Closure Property (প্রশ্ন ৪০–৪১):** SQL একটি **Non-procedural** ভাষা; এর ইনপুট একাধিক টেবিল হতে পারে, কিন্তু প্রতিটি `SELECT` কুয়েরির আউটপুট সবসময় একটি **একক টেবিল (Single Table)** হয়।


* **Operators:** লজিক্যাল অপারেটরগুলো হলো `AND`, `OR`, `NOT` (`NOR` নামে কোনো অপারেটর SQL-এ নেই)। `LIKE` অপারেটরে `%` (০ বা ততোধিক অক্ষর) এবং `_` (ঠিক ১টি অক্ষর) ওয়াইল্ডকার্ড হিসেবে ব্যবহৃত হয়।



### ৫.৩ SQL Joins

দুই বা ততোধিক টেবিলের সম্পর্কিত কলামের ভিত্তিতে সারি একত্রিত করতে `JOIN` ব্যবহৃত হয়:

* **INNER JOIN:** উভয় টেবিলে শর্ত পূরণকারী কেবল **ম্যাচিং সারিগুলো** রিটার্ন করে।


* **LEFT (OUTER) JOIN:** বাম টেবিলের সব সারি এবং ডান টেবিলের ম্যাচিং সারি দেখায় (অমিল থাকলে ডান পাশে `NULL` বসে)।


* **RIGHT (OUTER) JOIN:** ডান টেবিলের সব সারি এবং বাম টেবিলের ম্যাচিং সারি দেখায়।


* **FULL OUTER JOIN:** উভয় টেবিলের ম্যাচিং ও নন-ম্যাচিং সব সারি দেখায়।


* **CROSS JOIN:** দুটি টেবিলের Cartesian Product ($m \times n$ সারি) তৈরি করে।

### ৫.৪ গাণিতিক ও ট্রিকি SQL কুয়েরি বিশ্লেষণ (প্রশ্ন ৬৫–৬৮)

১. **`ROUND(number, decimals)` ফাংশন (প্রশ্ন ৬৫):**

* `SELECT ROUND(232.420, -2)` $\rightarrow$ দ্বিতীয় প্যারামিটার `-2` মানে দশমিকের বামে ২য় অঙ্ক অর্থাৎ **শতকের ঘরে (hundreds place)** রাউন্ড করা। `232.420` সংখ্যাটি ২০০ ও ৩০০-এর মধ্যে ২০০-এর নিকটবর্তী, তাই উত্তর **200**।
২. **`> ALL` Subquery ট্র্যাপ (প্রশ্ন ৬৬):**


* `SELECT COUNT(*) FROM programmer WHERE SALARY > ALL (SELECT SALARY FROM programmer)`
* কোনো সংখ্যাই টেবিলের *সকল* সংখ্যার চেয়ে বড় হতে পারে না (কারণ সর্বোচ্চ বেতনটিও নিজের চেয়ে বড় নয়, সমান)। তাই শর্তটি কখনোই সত্য হবে না এবং উত্তর হবে **0**।
৩. **`WHERE` + `GROUP BY` গণনা (প্রশ্ন ৬৭):**


* টেবিলে `id` = 1 (hours: 8, 8, 9), `id` = 2 (hours: 7, 8), এবং `id` = 3 (hour: 6)।
* কুয়েরি: `SELECT id, sum(work_hour) FROM Employee WHERE work_hour > 6 GROUP BY id;`
* প্রথমে `WHERE work_hour > 6` কার্যকর হওয়ায় `id = 3` (hour = 6) বাদ পড়বে। বাকি থাকবে `id = 1` ও `id = 2`। ফলে `GROUP BY id` করলে মোট **২টি** সারি রিটার্ন হবে।



### ৫.৫ Data Types, Views, Triggers ও Embedded SQL

* **Data Types:** MySQL-এ `VARCHAR`-এর সর্বোচ্চ সারি-সীমা **65,535 bytes**। `numeric(p, s)` বা `DECIMAL(2, 1)`-এ $p = \text{মোট অঙ্ক (Precision)}$ এবং $s = \text{দশমিকের পরের অঙ্ক (Scale)}$; তাই `numeric(2,1)`-এর বৈধ উদাহরণ হলো **7.2** (মোট ২ অঙ্ক, দশমিকের পর ১ অঙ্ক)।


* **SQL Query Processing Steps:** ১. **Parsing & Translation** (সিনট্যাক্স চেক ও Relational Algebra-তে রূপান্তর) $\rightarrow$ ২. **Optimization** (সবচেয়ে সাশ্রয়ী Execution Plan নির্বাচন) $\rightarrow$ ৩. **Evaluation**।


* **CASE in UPDATE:** একাধিক আলাদা `UPDATE` কুয়েরি চালানোর বদলে `CASE` ব্যবহার করে একসাথে আপডেট করলে একবার টেবিল স্ক্যানেই কাজ শেষ হয় এবং উল্লেখযোগ্য সময় সাশ্রয় হয়।


* **View:** View হলো একটি **Virtual Table**, যা মূল Logical Model-এর অংশ নয় বরং External/View Level-এর অংশ। Oracle-এ View রিকম্পাইল করতে `ALTER VIEW view_name COMPILE` ব্যবহৃত হয়।


* **Trigger:** কোনো টেবিলে `INSERT`, `UPDATE`, বা `DELETE` ইভেন্ট ঘটলে সিস্টেম কর্তৃক স্বয়ংক্রিয়ভাবে নির্বাহ হওয়া ব্লককে Trigger বলে। Oracle-এ **BEFORE**, **AFTER** এবং View-এর জন্য **INSTEAD OF** ট্রিগার সমর্থিত।


* **Impedance Mismatch ও ODBC:** SQL হলো Set-oriented (একসাথে অনেক সারি নিয়ে কাজ করে), আর C/Java হলো Record-oriented (একটি করে রেকর্ড প্রসেস করে)—এই পার্থক্যকে **Impedance Mismatch (Manipulation of data)** বলে। ODBC-তে ডেটাবেজ সংযোগের জন্য `SQLConnect` ব্যবহৃত হয়।



---

## ৬. Normalization ও Functional Dependencies (প্রশ্ন: ৬৯–৮০)

**Normalization** হলো ডেটাবেজ ডিজাইনের এমন একটি ধাপভিত্তিক প্রক্রিয়া যা ডেটার অপ্রয়োজনীয় পুনরাবৃত্তি (**Data Redundancy**) কমায় এবং **Insertion, Update ও Deletion Anomaly** দূর করে **Data Integrity** নিশ্চিত করে। *(মনে রাখবেন: Normalization ডুপ্লিকেট ডেটা সর্বনিম্ন পর্যায়ে কমায়—reduces duplicates, কিন্তু Foreign Key রেফারেন্সের কারণে একেবারে শূন্য করে না)*।

### Normal Forms-এর তুলনামূলক ছক (1NF $\rightarrow$ BCNF)

| Normal Form | যে সমস্যা দূর করে (Eliminates) | মূল শর্ত ও পরীক্ষার উদাহরণ |
| --- | --- | --- |
| **Unnormalized (UNF)** | — | টেবিলে Repeating groups ও পুনরাবৃত্তিমূলক ডেটা থাকে।

 |
| **1NF (First Normal Form)** | **Multi-valued ও Composite Attributes**

 | প্রতিটি সেলে কেবল একটি **Atomic (অবিভাজ্য)** মান থাকতে হবে। যেমন: `Content: "Python, CSS, JS"` এক সেলে থাকলে তা 1NF ভঙ্গ করে।

 |
| **2NF (Second Normal Form)** | **Partial Functional Dependency**

 | টেবিলটি 1NF-এ থাকতে হবে এবং কোনো Non-prime attribute (যে অ্যাট্রিবিউট কোনো Candidate Key-র অংশ নয়) Composite Candidate Key-র **আংশিক অংশের** ওপর নির্ভর করতে পারবে না।

 |
| **3NF (Third Normal Form)** | **Transitive Functional Dependency**

 | টেবিলটি 2NF-এ থাকতে হবে এবং কোনো Non-key attribute অন্য কোনো Non-key attribute-এর ওপর নির্ভর করতে পারবে না ($A \to B \to C$, যেখানে $A$ Key এবং $B, C$ Non-key)।

 |
| **BCNF (Boyce-Codd NF)** | **Non-superkey Determinants** | প্রতিটি Non-trivial functional dependency $X \to Y$-এর জন্য বামপাশের $X$ (**Determinant**) অবশ্যই একটি **Super Key / Candidate Key** হতে হবে।

 |
| **4NF (Fourth Normal Form)** | **Multi-valued Dependency (MVD)** | BCNF-এ থাকতে হবে এবং কোনো Non-trivial Multi-valued dependency ($X \twoheadrightarrow Y$) থাকবে না। |

> **দ্রুত মনে রাখার সূত্র (2NF, 3NF, BCNF সবগুলোই Functional Dependency ব্যবহার করে):**
> 
> 
> * **1NF:** Atomic Values (No multi-valued/composite)
> * **2NF:** No **Partial** Dependency (Key-র অংশের ওপর নির্ভরতা নয়)
> * **3NF:** No **Transitive** Dependency (Non-key-র ওপর নির্ভরতা নয়)
> * **BCNF:** Every Determinant ($X$) must be a **Candidate/Super Key**
> 
> 

---

## ৭. Transaction Management, ACID, Concurrency ও Recovery (প্রশ্ন: ৯২–১০৮)

### ৭.১ ACID Properties (ব্যাংকিং সিস্টেমের প্রাণ)

একটি **Transaction** হলো ডেটাবেজ কাজের একক যৌক্তিক ইউনিট (Logical Unit of Work)। সফলভাবে শেষ হলে তাকে **Committed** অবস্থা বলে এবং `COMMIT` কমান্ড দিয়ে তা সেভ করা হয়।

১. **Atomicity (All-or-Nothing নীতি):** ট্রানজ্যাকশনের সব অপারেশন সম্পূর্ণরূপে সম্পন্ন হবে, অথবা একটিও হবে না (ব্যর্থ হলে সব পরিবর্তন পূর্বাবস্থায় ফিরে যাবে বা **Rollback** হবে)।

* *ব্যাংকিং উদাহরণ (প্রশ্ন ৯৬):* এক অ্যাকাউন্ট থেকে টাকা ডেবিট হওয়ার পর অন্য অ্যাকাউন্টে ক্রেডিট হওয়ার আগেই সিস্টেম ক্র্যাশ করলে **Atomicity** ডেবিট হওয়া টাকাটি Rollback করে দেয়।
২. **Consistency:** ট্রানজ্যাকশন শুরুর আগে এবং সফলভাবে শেষ হওয়ার পর ডেটাবেজ অবশ্যই একটি বৈধ ও সামঞ্জস্যপূর্ণ অবস্থায় (Integrity constraints বজায় রেখে) থাকবে (যেমন: ফান্ড ট্রান্সফারের আগে ও পরে দুটি অ্যাকাউন্টের মোট ব্যালেন্স সমান থাকা)।
৩. **Isolation:** একাধিক ট্রানজ্যাকশন একই সাথে (Concurrently) চললেও একটির অন্তর্বর্তীকালীন কাজ অন্যটিকে প্রভাবিত করবে না; প্রতিটি ট্রানজ্যাকশন মনে করবে সে একাই সিস্টেমে চলছে।
৪. **Durability:** ট্রানজ্যাকশন একবার `COMMIT` হয়ে গেলে, এরপর বিদ্যুৎ চলে গেলেও বা সিস্টেম ক্র্যাশ করলেও সেই পরিবর্তন হার্ডডিস্কে স্থায়ীভাবে সংরক্ষিত থাকবে। এটি **Recovery Manager** ও লগ ফাইলের মাধ্যমে নিশ্চিত করা হয়।



### ৭.২ Concurrency Control Anomalies ও Serializability

একাধিক ট্রানজ্যাকশন একসাথে চললে যে সমস্যাগুলো দেখা দেয়:

* **Dirty Read (Uncommitted Dependency — প্রশ্ন ১০২):** ট্রানজ্যাকশন $T_1$ কোনো ডেটা আপডেট করার পর `COMMIT` করার আগেই যদি $T_2$ সেই অস্থায়ী মানটি পড়ে নেয় (এবং পরে $T_1$ যদি Rollback করে), তবে $T_2$ ভুল বা "Dirty" ডেটা পায়।


* **Lost Update:** দুটি ট্রানজ্যাকশন একই ডেটা পড়ে আপডেট করলে একটির আপডেট অন্যটির দ্বারা মুছে যায়।
* **Unrepeatable Read:** একটি ট্রানজ্যাকশন একই সারি দুবার পড়লে মাঝখানে অন্য ট্রানজ্যাকশনের আপডেটের কারণে ভিন্ন মান পায়।
* **Phantom Read:** একটি ট্রানজ্যাকশন একই শর্তে দুবার কুয়েরি চালালে মাঝখানে অন্য ট্রানজ্যাকশন নতুন সারি `INSERT` বা `DELETE` করায় ভিন্ন সংখ্যক সারি পায়।
* **Cascadeless Schedule:** কোনো ট্রানজ্যাকশন অন্য ট্রানজ্যাকশনের `COMMIT` না হওয়া ডেটা পড়তে পারে না; ফলে **Dirty Read** এবং Cascading Rollback প্রতিরোধ হয়।


* **Conflict Serializability (প্রশ্ন ১০৪):** একটি Concurrent Schedule তখনই **Conflict-Serializable** হবে যদি এবং কেবল যদি তার **Precedence Graph (Serialization Graph)-এ কোনো চক্র না থাকে অর্থাৎ গ্রাফটি Acyclic (DAG) হয়**।



### ৭.৩ Locking Protocols ও Crash Recovery

* **Lock-এর প্রকারভেদ:**
* **Shared Lock (S-Lock):** কেবল **Read** অপারেশনের অনুমতি দেয় (একাধিক ট্রানজ্যাকশন একসাথে S-Lock নিতে পারে)।


* **Exclusive Lock (X-Lock):** **Read এবং Write (Insert/Update/Delete)** উভয় অপারেশনের অনুমতি দেয় (একসময়ে কেবল একটি ট্রানজ্যাকশন X-Lock নিতে পারে)।


* **Two-Phase Locking (2PL) Protocol (প্রশ্ন ১০৫–১০৬):**
* **Growing Phase:** ট্রানজ্যাকশন নতুন Lock অর্জন করতে পারে, কিন্তু কোনো Lock ছাড়তে (Release) পারে না।


* **Shrinking Phase:** ট্রানজ্যাকশন Lock ছাড়তে পারে, কিন্তু কোনো নতুন Lock নিতে পারে না।


* **Strict 2PL / Rigorous 2PL:** Cascading Abort ঠেকাতে ট্রানজ্যাকশন `COMMIT` বা `ABORT` না হওয়া পর্যন্ত **সব লক (বিশেষত Exclusive লক)** ধরে রাখে।




* **Write-Ahead Logging (WAL — প্রশ্ন ১০৮):** ক্র্যাশ রিকভারি নিশ্চিত করার মূলনীতি হলো—মূল ডেটা পেজ ডিস্কে লেখার (Flush) **আগেই** সংশ্লিষ্ট **Log Record** স্থায়ী স্টোরেজে (ডিস্কে) লিখতে হবে।


* **Oracle Background Process:** Oracle DBMS-এ **LGWR (Log Writer)** একটি **Background Process**, যা মেমোরির Redo Log Buffer থেকে ডিস্কের Redo Log File-এ লগ লেখে।



---

## ৮. Indexing, File Organization, RAID ও Data Warehousing (প্রশ্ন: ১০৯–১২১)

### ৮.১ Indexing ও B/B+ Tree

**Index** হলো একটি সহায়ক ডেটা স্ট্রাকচার যা পুরো টেবিল স্ক্যান (Full Table Scan) না করে সরাসরি কাঙ্ক্ষিত রেকর্ডের ঠিকানায় পৌঁছে দিয়ে **ডেটা উত্তোলনের গতি (Data Retrieval Speed) বহুগুণ বাড়িয়ে দেয়**। *(তবে অতিরিক্ত ইনডেক্স থাকলে `INSERT/UPDATE/DELETE` কিছুটা ধীর হয়)*।

* **B+ Tree (প্রশ্ন ১১১–১১২):** আধুনিক RDBMS-এ ইনডেক্সিংয়ের আদর্শ ডেটা স্ট্রাকচার।


* **Internal Nodes:** কেবল সার্চ Key এবং Child Pointer থাকে (কোনো প্রকৃত ডেটা থাকে না)।


* **Leaf Nodes:** **সব প্রকৃত ডেটা (বা ডেটা রেকর্ড পয়েন্টার) কেবল Leaf Node-এ থাকে** এবং সব Leaf Node একটি Linked List হিসেবে পরস্পর যুক্ত থাকে, যা Range Query (`BETWEEN`, `>`, `<`) অত্যন্ত দ্রুত করে।




* **B-Tree গাণিতিক সূত্র (প্রশ্ন ১১৩):**
যদি একটি B-Tree নোডে সর্বোচ্চ $p$ সংখ্যক পয়েন্টার (Order = $p$) থাকতে পারে, তবে:
* সর্বোচ্চ Key সংখ্যা $= p - 1$
* Non-root / Leaf নোডে ন্যূনতম পয়েন্টার $= \lceil p/2 \rceil$
* **Leaf নোডে ন্যূনতম Key সংখ্যা:**

$$\text{Min Keys} = \left\lceil \frac{p}{2} \right\rceil - 1$$



*উদাহরণ:* $p = 7$ হলে, $\text{Min Keys} = \lceil 7/2 \rceil - 1 = 4 - 1 = \mathbf{3}$।




* **Bitmap Index (প্রশ্ন ১১৪):** যেসব কলামে স্বতন্ত্র মানের সংখ্যা খুব কম (**Low-Cardinality Columns**, যেমন: `Gender`, `Marital_Status`, `Loan_Status`), সেখানে বিট অ্যারে ব্যবহার করে দ্রুত লজিক্যাল অপারেশন (`AND/OR`) চালানোর জন্য Bitmap Index সবচেয়ে উপযোগী।



### ৮.২ File Organization ও RAID

* **Clustering File Organization (প্রশ্ন ১১৫):** দুটি ভিন্ন কিন্তু সম্পর্কিত টেবিলের (যেমন `Department` এবং `Employee`) সম্পর্কযুক্ত রেকর্ডগুলোকে একসাথে একই ডিস্ক ব্লকে সংরক্ষণ করার পদ্ধতিকে Clustering File Organization বলে, যা `JOIN` অপারেশনকে অনেক দ্রুত করে।


* **RAID (Redundant Array of Independent Disks — প্রশ্ন ১১৬):** একাধিক অপেক্ষাকৃত কম দামি ডিস্ক ড্রাইভকে একত্রে যুক্ত করে **I/O পারফরম্যান্স বৃদ্ধি, খরচ কমানো এবং Fault Tolerance (ডেটা সুরক্ষা)** নিশ্চিত করা হয়।



### ৮.৩ Data Warehouse, Data Mining ও Dark Data

* **Data Warehouse:** প্রতিষ্ঠানের বিভিন্ন উৎস (OLTP ডেটাবেজ) থেকে ঐতিহাসিক ও বিষয়ভিত্তিক ডেটা সংগ্রহ, পরিমার্জন (ETL) এবং একত্রিত করে বিশ্লেষণের উপযোগী কেন্দ্রীয় ভান্ডার তৈরি করা।


* **Data Mining:** বিশাল ডেটাসেট বা Data Warehouse থেকে লুকানো, অজানা ও মূল্যবান প্যাটার্ন বা প্রবণতা খুঁজে বের করার প্রক্রিয়া।


* **সঠিক ক্রম (প্রশ্ন ১১৯):** প্রথমে **Data Warehouse** তৈরি করা হয় এবং *তারপর* তার ওপর **Data Mining** চালানো হয় (উল্টোটি মিথ্যা)।


* **Market Basket Analysis (প্রশ্ন ১২০):** সুপারশপ বা ই-কমার্সে গ্রাহকরা কোন পণ্যগুলোর সাথে কোন পণ্য বেশি কেনেন তা বিশ্লেষণ করা **Association Rule Mining** (যেমন Apriori অ্যালগরিদম)-এর অন্তর্ভুক্ত।




* **Dark Data (প্রশ্ন ১২১):** কোনো প্রতিষ্ঠান দৈনন্দিন কার্যক্রমে যে বিপুল পরিমাণ ডেটা সংগ্রহ ও সংরক্ষণ করে কিন্তু কখনোই বিশ্লেষণ বা ব্যবসায়িক সিদ্ধান্তে ব্যবহার করে না (**Unused Data**), তাকে Dark Data বলে।



---

## ৯. শেষ মুহূর্তের কুইক রিভিশন চেকলিস্ট (Common Traps & Golden Rules)

* **Primary Key:** `UNIQUE + NOT NULL`। **Candidate Key:** Minimal Super Key (যার কোনো proper subset Super Key নয়)।


* **SQL Execution Order:** `FROM` সবার আগে নির্বাহ হয়; `WHERE`-এ Aggregate Function বসে না, `HAVING`-এ বসে।


* **Drop vs. Truncate:** `TRUNCATE` শুধু ডেটা মোছে (স্ট্রাকচার থাকে); `DROP` ডেটাসহ পুরো টেবিল স্ট্রাকচার মুছে ফেলে।


* **Normalization:** `1NF` = Atomic value; `2NF` = No Partial Dependency; `3NF` = No Transitive Dependency; `BCNF` = Determinant অবশ্যই Candidate/Super Key।


* **ACID:** Crash হলে Rollback = **Atomicity**; Commit-এর পর ক্র্যাশ হলেও ডেটা টিকে থাকা = **Durability**; Uncommitted ডেটা পড়া = **Dirty Read**।


* **Conflict Serializability:** Precedence Graph অবশ্যই **Acyclic** হতে হবে।


* **B+ Tree:** প্রকৃত ডেটা থাকে **Leaf Node**-এ। **Bitmap Index:** **Low-cardinality** কলামের জন্য সেরা।