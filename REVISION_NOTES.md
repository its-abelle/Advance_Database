# COSC 451 – Advanced Database Systems: CAT Revision Notes

Based on 4 past papers (Mar 2021, Sep 2021, Nov 2021 Resit, and an undated paper that is identical to Mar 2021).

## 0. What keeps coming back (priority order)

| # | Topic | Times seen |
|---|-------|-----------|
| 1 | Query optimization / processing (steps, optimizer architecture, query trees, cost-based) | every paper, multiple Qs |
| 2 | SQL ↔ Relational algebra (avg salary per job HAVING ≥ 2000; Canada query tree) | every paper |
| 3 | Indexing (CREATE INDEX syntax, B+ tree vs clustered, clustered vs non-clustered, pros/cons, evaluation factors) | every paper |
| 4 | Data warehouse (ETL diagram, multidimensional model, characteristics, components, models, OLAP ops, challenges) | every paper |
| 5 | Joins (equi vs non-equi, inner, natural) | every paper |
| 6 | Database security (goals/threats, controls, data at rest/in transit, "Kibe" case) | every paper |
| 7 | Distributed DBMS (characteristics, homogeneous vs heterogeneous) | 3 papers |
| 8 | Three-tier client-server architecture | 3 papers |
| 9 | Characteristics of a modern DBMS | 3 papers |
| 10 | OLTP vs OLAP / DW; Database vs DW vs Data Mart vs Data Mining | 3 papers |
| 11 | Object databases (encapsulation, inheritance, polymorphism; complex applications) | 1 paper |
| 12 | Hierarchical / Network / Relational models; relation vs relationship | 2 papers |

---

## 1. Key definitions (quick marks)

- **Relational algebra**: a procedural query language of operations (σ select, π project, ⋈ join, ∪, ∩, −, ×, ÷, ρ rename, γ grouping) that take relations as input and produce relations as output. It is the theoretical basis of SQL and is what the DBMS uses internally to represent queries.
- **Schema**: the logical structure/description of the database: tables, attributes, data types, keys, constraints, relationships. It changes rarely (the *instance* is the data at a given moment).
- **Query processing**: all the activities involved in getting data out of the database: translating a high-level query (SQL) into low-level operations, optimizing it, and executing it to return the result.
- **Query optimization**: choosing the most efficient execution plan (the one with the lowest estimated cost) from the many equivalent ways of running a query.
- **Query tree**: a tree representation of a relational algebra expression. **Leaves = input relations**, **internal nodes = relational algebra operations**, and the **root = the final result**. It is executed from the leaves upward.
- **Index**: an auxiliary data structure (search key + pointer to record/block) that speeds up retrieval of records on a search key without scanning the whole file, like the index at the back of a book.
- **Relation vs relationship**:
  - *Relation* = a **table** (set of tuples with the same attributes) in the relational model, e.g. `STUDENT(regno, name)`.
  - *Relationship* = an **association between entities** in an ER model, e.g. STUDENT *enrolls in* COURSE. It has cardinality (1:1, 1:N, M:N) and is implemented with foreign keys or a separate table.
- **Data security vs data integrity**:
  - *Security* = protecting data from **unauthorized** access, modification or destruction (who can do what): authentication, authorization, encryption.
  - *Integrity* = making sure data is **accurate, consistent and valid** (that what is stored is correct): constraints (PK, FK, CHECK, NOT NULL), validation.

---

## 2. SQL & relational algebra (very likely)

### CREATE INDEX syntax
```sql
CREATE [UNIQUE] INDEX index_name ON table_name (column1 [, column2, ...]);
-- e.g.
CREATE INDEX idx_emp_name ON Employee (name);
```

### Employees whose name begins with 'S'
```sql
SELECT * FROM Employee WHERE name LIKE 'S%';
```
(`%` = any number of characters, `_` = exactly one.)
RA: `σ name LIKE 'S%' (Employee)`

### Average salary per job; hide averages below 2000 (seen 3 times)
```sql
SELECT job, AVG(salary) AS avg_sal
FROM Employee
GROUP BY job
HAVING AVG(salary) >= 2000;
```
Relational algebra (γ = grouping/aggregation):
```
π job, avg_sal ( σ avg_sal >= 2000 ( job γ AVG(salary) → avg_sal (Employee) ) )
```
Explain: γ groups by job and computes AVG; σ does the job of HAVING; π displays the columns.
**WHERE filters rows before grouping. HAVING filters groups after aggregation.**

### Student query (Resit)
`SELECT regno, Surname, Othernames FROM student WHERE DOB > '1988-03-20';`
```
π regno, Surname, Othernames ( σ DOB > '1988-03-20' (Student) )
```

### Suppliers–Parts–Catalog (Resit Q3b, a classic)
Suppliers(sid, sname, address), Parts(pid, pname, color), Catalog(sid, pid, cost)

ii. Names of suppliers who supply some red part:
```
π sname ( (π pid σ color='red' (Parts)) ⋈ Catalog ⋈ Suppliers )
```
iii. sids of suppliers who supply a red **or** green part:
```
π sid ( (π pid σ color='red' ∨ color='green' (Parts)) ⋈ Catalog )
```
iv. sids that supply a red part **or** are at 221 Packer Ave:
```
π sid ( (π pid σ color='red' (Parts)) ⋈ Catalog )  ∪  π sid ( σ address='221 Packer Ave' (Suppliers) )
```
v. sids that supply a red part **and** a green part (use ∩, not ∧ in one σ, because one part can't be both colors):
```
π sid ( (π pid σ color='red' (Parts)) ⋈ Catalog )  ∩  π sid ( (π pid σ color='green' (Parts)) ⋈ Catalog )
```
vi. sids that supply **every** part, using DIVISION:
```
(π sid, pid (Catalog)) ÷ (π pid (Parts))
```

### Joins (asked every time)
| Join | Meaning | Example |
|---|---|---|
| **Theta join** | join on any condition θ (=, <, >, ≤, ≥, ≠) | `R ⋈ R.a < S.b S` |
| **Equi-join** | theta join where the condition uses **only `=`**. Both join columns appear in the result | `Emp ⋈ Emp.dno = Dept.dno Dept` |
| **Non-equi join** | condition uses **anything other than `=`** (<, >, BETWEEN, ≠) | `Emp ⋈ Emp.sal BETWEEN Grade.lo AND Grade.hi SalGrade` |
| **Inner join** | returns only rows with a match in **both** tables. Unmatched rows are dropped | `SELECT * FROM Emp INNER JOIN Dept ON Emp.dno=Dept.dno` |
| **Natural join (⋈)** | equi-join on **all columns with the same name**, with the duplicate column **removed** automatically | `Emp ⋈ Dept` (joins on dno) |
| **Outer join** (left/right/full) | inner join + unmatched rows padded with NULLs | |

---

## 3. Query processing & optimization (the biggest topic)

### Steps in query processing (6 marks)
1. **Parsing & translation**: the scanner breaks the query into tokens, the parser checks syntax, and the validator checks semantics (do the tables and columns exist? does the user have rights? using the **data dictionary/catalog**). The query is translated into an internal form (relational algebra / query tree).
2. **Query optimization**: the optimizer generates equivalent execution plans (using equivalence rules/heuristics), estimates the cost of each using catalog statistics, and picks the cheapest.
3. **Query code generation**: the chosen plan is turned into executable code/access routines.
4. **Execution (runtime database processor)**: the plan is run against the database and the result is returned to the user.

Short "3 steps" version: **Parsing & translation → Optimization → Evaluation/Execution.**

```
SQL query
   │
[Scanner/Parser/Validator] ← catalog
   │  relational algebra / query tree
[Query Optimizer] ← statistics about data
   │  execution plan
[Query Code Generator]
   │
[Runtime DB Processor / Execution engine] ←→ Database
   │
Query result
```

### Why query optimization is important (4 marks)
1. Reduces **response time**, so users get results faster.
2. Reduces **resource usage** (disk I/O, CPU, memory), which is the main cost.
3. Increases **throughput**: more queries per unit time in multi-user systems.
4. Users can write **declarative** SQL without worrying about efficiency, because the system finds the best plan.
5. Very important on **large databases**: a bad plan can be orders of magnitude slower.
6. In distributed DBs it reduces **communication cost**.

### Query optimizer architecture (5–8 marks, with diagram)
Classic architecture (Ioannidis) – components:
```
           Query (from parser)
                 │
            ┌─────────┐
            │ REWRITER│   (heuristic / algebraic transformations:
            └────┬────┘    push σ/π down, flatten views, merge sub-queries)
                 │
            ┌─────────┐ ──► Algebraic Space        (which join orders/tree shapes to consider)
            │ PLANNER │ ──► Method-Structure Space (which algorithms: nested-loop, hash, sort-merge join; index vs scan)
            └────┬────┘ ──► Cost Model             (formulas for cost: I/O, CPU, memory, communication)
                 │      ──► Size-Distribution Estimator (estimates result sizes using catalog statistics,
                 │                                       histograms, selectivity)
                 ▼
          Best execution plan → code generator → execution
```
- **Rewriter**: applies transformations that are always good (rule/heuristic based), giving equivalent queries.
- **Planner**: uses a search strategy (e.g. dynamic programming) to explore plans for each rewritten query and choose the cheapest.
- **Algebraic space**: the set of action orders (join orderings, tree shapes such as left-deep) the planner considers.
- **Method-structure space**: the implementation choices for each operation (join method, access path, index use).
- **Cost model**: the formulas that estimate the cost of a plan.
- **Size-distribution estimator**: estimates sizes of intermediate results and value distributions (from statistics) that feed the cost model.

### Heuristic (rule-based) optimization rules (for drawing trees)
1. Break conjunctive selections into a cascade of σ.
2. **Push selections (σ) down** as early as possible (close to the leaves).
3. Put the **most restrictive** selections/joins first (smallest intermediate results).
4. Replace × followed by σ with a **join (⋈)**.
5. **Push projections (π) down**: keep only the attributes needed higher up.
6. Identify subtrees that can be run with a single algorithm (pipelining).

### Cost-based optimization steps (8 marks)
1. **Parse** the query and build the initial query tree.
2. **Generate alternative equivalent plans** using equivalence rules (different join orders, selection placements).
3. For each operation, consider the **access methods/algorithms** (table scan, index scan, nested-loop, sort-merge, hash join).
4. **Estimate the size of intermediate results** using catalog statistics: number of tuples (nr), blocks (br), distinct values V(A,r), selectivity, histograms, index levels.
5. **Estimate the cost** of each plan. Cost components: disk I/O (dominant), CPU, memory/buffer use, storage of intermediate files, and communication (distributed).
6. **Choose the plan with the lowest estimated cost** (often using dynamic programming to prune the search), then generate code and execute.

### Query tree: Navy Suit question (10 marks)
```sql
SELECT Product.price, Shop.location FROM Product
JOIN Stocked ON Stocked.productno = Product.productno
JOIN Shop ON Shop.shopID = Stocked.shopID
WHERE Product.ItemName='Navy Suit' AND Shop.location='London';
```
Optimized tree (selections pushed to the leaves, projections pushed down):
```
                    π price, location
                          │
                 ⋈ Stocked.shopID = Shop.shopID
                 /                          \
   π price, shopID                         π shopID, location
          │                                       │
 ⋈ Product.productNo = Stocked.productNo     σ location='London'
      /                     \                     │
π productNo, price     π productNo, shopID       Shop
      │                     │
σ ItemName='Navy Suit'    Stocked
      │
   Product
```
Justify: σ on Product and Shop shrinks them to a few rows before any join, π drops unused columns, and the smallest relations are joined first.
(Unoptimized version for comparison: π(σ(Product × Stocked × Shop)) puts every condition at the top over a huge Cartesian product.)

### Query tree: Canada question (8 marks, seen 3 times)
```
τ sales DESC
   │
π C.name, sales
   │
σ avgqty < 10                                   (HAVING)
   │
γ C.name ; SUM(L.extPrice)→sales, AVG(L.qty)→avgqty   (GROUP BY)
   │
π C.name, L.extPrice, L.qty
   │
σ julianday(L.shipdate) − julianday(O.orderdate) > 90   (needs both L and O, so it goes after their join)
   │
⋈ L.oid = O.oid
 /                      \
π oid, extPrice,         π O.oid, C.name, O.orderdate
  qty, shipdate                  │
   │                     ⋈ O.cid = C.cid
LineItem L              /                \
          π oid, cid, orderdate        π C.cid, C.name
                │                            │
     σ orderdate > '2010-12-31'        ⋈ C.nid = N.nid
                │                      /            \
            Orders O        π cid, name, nid     π nid
                                  │                 │
                             Customer C       σ N.name='Canada'
                                                    │
                                                Nation N
```
Points to state: the selections on **Nation** and **Orders** are pushed to the leaves; the most selective join (Nation–Customer) is done first; the **shipdate−orderdate** condition can only go after LineItem ⋈ Orders; GROUP BY → γ, HAVING → σ above γ, ORDER BY → τ at the root.

---

## 4. Indexing

### Why we need indexes
1. **Fast retrieval**: locate records without a full file scan (fewer disk I/Os).
2. Speed up **searching, sorting, joins and range queries**.
3. Enforce **uniqueness** (unique/primary-key index).

### Advantages vs disadvantages
| Advantages | Disadvantages |
|---|---|
| Faster SELECT/search & WHERE filtering | Extra **storage space** |
| Faster joins, ORDER BY, GROUP BY | **Slower INSERT/UPDATE/DELETE** (index must be maintained) |
| Enforces uniqueness (UNIQUE / PK) | Maintenance overhead (rebuilds, fragmentation) |
| Fast range queries (B+ tree) | Too many indexes confuse the optimizer and waste resources; little benefit on small tables or low-selectivity columns |

### Factors for evaluating an index (5 marks, Silberschatz)
1. **Access types**: the kinds of access supported efficiently (specific value lookup vs range).
2. **Access time**: time to find an item.
3. **Insertion time**: time to insert, including updating the index.
4. **Deletion time**: time to delete, including updating the index.
5. **Space overhead**: extra space the index takes.

### Types of index
- **Primary index**: on the ordering key field of a sorted file. Usually *sparse* (one entry per block).
- **Clustered (clustering) index**: the **physical order of the rows matches the index order**. **Only one per table.** Leaf level = the actual data pages. Great for range queries.
- **Non-clustered (secondary) index**: a separate structure holding key + pointer (row locator) to the data. The data is not physically sorted by it. **Many per table.** Usually *dense*. Needs an extra lookup.
- **Dense vs sparse**: dense = an entry for every record; sparse = an entry for some records (one per block).
- **Multilevel index / B+ tree**: an index on the index.

**Clustered vs non-clustered example:** a `Student` table clustered on `regno` stores the rows physically sorted by regno (like a dictionary, where the words themselves are in order). A non-clustered index on `surname` is a separate sorted list of surnames with pointers to the rows (like the index at the back of a textbook).

### B+ tree vs clustered index (6 marks, with illustration)
- **B+ tree** is a *data structure*: a balanced, multilevel tree. All **data pointers are at the leaf level**, internal nodes hold only keys for navigation, **leaves are linked** in a list (good for range scans), and every path root→leaf has the same length (lookup is O(log n)). It grows and shrinks dynamically with no need for reorganisation.
- **Clustered index** is a *way the data is organised*: the table rows themselves are stored in key order. It is often *implemented* as a B+ tree whose leaf nodes **are the data rows**. With a non-clustered B+ tree, the leaves hold pointers instead.
```
B+ tree (order 3):            [30]
                            /      \
                     [10 | 20]     [40 | 50]
                     /  |   \      /   |   \
 leaves → [5,8]→[10,15]→[20,25]→[30,35]→[40,45]→[50,55]   (linked, hold pointers to records)

Clustered: leaf pages = the actual table rows, stored sorted by key
 Page1: 5,8,10 | Page2: 15,20,25 | Page3: 30,35,40 ...
```

---

## 5. Data warehousing

### Definition and characteristics (Inmon: "subject-oriented, integrated, time-variant, non-volatile collection of data in support of management's decision making")
- **Subject-oriented**: organised around major subjects (customer, product, sales) rather than day-to-day operations/applications.
- **Integrated**: data from different sources is made consistent (naming conventions, units, codes, formats), e.g. gender stored as M/F, 1/0 and male/female becomes one standard.
- **Time-variant**: holds historical data (e.g. 5–10 years), and every record has a time element (a key includes time) for trend analysis.
- **Non-volatile**: data is loaded and read, **not updated or deleted** in real time. Only two operations: initial load and access.

### Components of a data warehouse
1. **Source data**: operational DBs, external data, flat files, archived data.
2. **Data staging area (ETL)**: extraction, transformation, loading.
3. **Data storage**: the warehouse database itself (often a relational DB / MDDB).
4. **Metadata**: "data about data" (sources, transformations, structure).
5. **Data marts**: subject/department subsets.
6. **OLAP server / query tools**.
7. **Information delivery / end-user access tools**: reporting, query, OLAP, data mining, dashboards.
8. **Management & control**: monitoring, security, backup.

### ETL – moving data from sources into the warehouse (5 marks, diagram)
```
 Operational DBs ─┐
 Flat files/CSV ──┤  EXTRACT   ┌──────────────────┐  LOAD   ┌──────────────┐     ┌──────────────┐
 ERP / CRM ───────┼──────────► │  STAGING AREA    │ ──────► │    DATA      │ ──► │ Data marts   │──► OLAP / Reports /
 External data ───┘            │  TRANSFORM:      │         │  WAREHOUSE   │     └──────────────┘     Data mining /
                               │ clean, integrate,│         │ (+ metadata) │                          Dashboards
                               │ aggregate        │         └──────────────┘
                               └──────────────────┘
```
- **Extract**: read and copy the relevant data from the heterogeneous sources (full or incremental extraction).
- **Transform**: clean, standardise, integrate and summarise it in the staging area.
- **Load**: write it into the warehouse (initial load, incremental/refresh load), then build indexes and aggregates.

### Steps of data transformation (5 marks)
1. **Selection/filtering**: choose only the needed records and fields.
2. **Cleaning/cleansing**: fix errors, fill missing values, remove duplicates (deduplication).
3. **Standardisation/conversion**: make formats, units, codes and names uniform (dates, currency, M/F).
4. **Integration/merging (joining)**: combine data from many sources and resolve key conflicts (key restructuring, surrogate keys).
5. **Splitting**: break fields up (e.g. full name → first and last name).
6. **Summarisation/aggregation**: compute totals and averages at the required granularity.
7. **Derivation/enrichment**: compute new fields (e.g. profit = sales − cost, age from DOB).

### Multidimensional data model (4–6 marks, diagram)
Data is viewed as a **data cube**: **facts** (numeric measures such as sales_amount, quantity) are analysed along **dimensions** (Time, Product, Location, Customer). Each cell of the cube = the measure for one combination of dimension values. Dimensions have **hierarchies** (day → month → quarter → year).
```
            Product
              ▲
              │   ┌────────┐
              │  /│       /│
              │ ┌────────┐ │     cell = sales of Product P
              │ │ │ ●    │ │            in Location L
              │ │ └──────│─┘            during Time T
              │ │/       │/
              │ └────────┘───────► Time
             /
            ▼ Location
```
It is implemented relationally as a **star schema**:
```
   Time_dim         Product_dim
  (time_key,...)    (product_key, name, brand, category)
          \            /
         ┌──────────────────┐
         │   SALES_FACT     │
         │ time_key (FK)    │
         │ product_key (FK) │
         │ location_key(FK) │
         │ customer_key(FK) │
         │ units_sold, $amt │  ← measures
         └──────────────────┘
          /            \
  Location_dim      Customer_dim
```

### Data warehouse models / schemas ("Data warehouses adopt different models", 6 marks)
**Schemas:**
- **Star schema**: one central fact table + denormalised dimension tables. Simple, fast queries.
- **Snowflake schema**: dimension tables are normalised into sub-dimensions (e.g. Product → Category). Saves space but needs more joins.
- **Fact constellation (galaxy)**: several fact tables share dimension tables.

**Architectural/data models:**
- **Enterprise warehouse**: covers the whole organisation.
- **Data mart**: a subset for one department (dependent marts come from the EDW; independent marts come straight from sources).
- **Virtual warehouse**: a set of views over the operational databases.

(Also mention the **conceptual → logical → physical** data models if asked about modelling stages.)

### OLAP operations (with illustration)
- **Roll-up (drill-up)**: aggregate to a higher level, e.g. city → country, or month → year.
- **Drill-down**: the reverse, going to more detail, e.g. year → quarter → month. *Ex:* sales for 2024 = 10M → drill down → Q1 2M, Q2 3M, Q3 2M, Q4 3M.
- **Slice**: fix **one** dimension to a single value, giving a 2-D sub-cube, e.g. Time = Q1 shows Product × Location for Q1 only.
- **Dice**: select on **two or more** dimensions, giving a sub-cube, e.g. Time ∈ {Q1,Q2} AND Location ∈ {Nairobi, Mombasa} AND Product = 'Phones'.
- **Pivot (rotate)**: rotate the axes to view the data differently (swap rows and columns).

### OLTP vs OLAP / data warehousing
| | OLTP (operational DB) | OLAP / Data warehouse |
|---|---|---|
| Purpose | run day-to-day transactions | analysis & decision support |
| Users | clerks, customers (many) | managers, analysts (few) |
| Data | current, detailed | historical, summarised, integrated |
| Operations | short INSERT/UPDATE/DELETE | complex read-only queries, aggregations |
| Design | normalised (3NF), ER | denormalised star/snowflake |
| Size | MB–GB | GB–TB+ |
| Focus | data in; speed of transactions, ACID | information out; query throughput |
| Volatility | volatile (constantly updated) | non-volatile |

### Database vs Data warehouse vs Data mart vs Data mining (8 marks)
- **Database**: an organised collection of related, current, operational data managed by a DBMS for day-to-day transactions (OLTP). E.g. the bank's accounts DB.
- **Data warehouse**: a large, central, integrated, historical, non-volatile store fed from many sources, used for enterprise-wide analysis (OLAP).
- **Data mart**: a **smaller subset** of the warehouse focused on **one department/subject** (e.g. Sales mart, Finance mart). Cheaper and faster to build.
- **Data mining**: a **process/technique**, not a store. It **discovers hidden patterns, trends and relationships** in large data (classification, clustering, association rules, prediction), e.g. "customers who buy bread also buy milk".

### Challenges of implementing a data warehouse (8 marks)
1. **Data quality**: dirty, inconsistent or missing source data.
2. **Integration of heterogeneous sources**: different formats, platforms, semantics.
3. **High cost**: hardware, software, skilled staff, time.
4. **Long development time / complexity** of ETL design.
5. **Large storage & performance/scalability** requirements.
6. **Underestimating ETL effort and resources** (usually ~70–80% of the work).
7. **Changing user requirements / unclear business goals**.
8. **Security & privacy** of consolidated sensitive data.
9. **Metadata management & maintenance** (refreshes, data latency).
10. **User acceptance & training**, and lack of top-management support.

---

## 6. Database security

### Goals (CIA) and the threat to each
| Goal | Meaning | Threat (loss of …) |
|---|---|---|
| **Confidentiality / secrecy** | only authorised users see the data | **Loss of confidentiality**: unauthorised disclosure, theft, eavesdropping |
| **Integrity** | data is only modified by authorised users in authorised ways, and stays accurate | **Loss of integrity**: unauthorised or accidental modification, corruption |
| **Availability** | authorised users can access the data when needed | **Loss of availability**: DoS, hardware failure, ransomware, disasters |

### Two controls for each threat
- **Confidentiality**: (1) authentication + **access control / authorization** (GRANT/REVOKE, RBAC, least privilege, **views** to hide columns); (2) **encryption** of data at rest and in transit.
- **Integrity**: (1) **integrity constraints** (PK, FK, CHECK) + input validation; (2) **audit trails/logging** + checksums/hashing, and concurrency control (locking/transactions).
- **Availability**: (1) **backup & recovery** procedures; (2) **redundancy** (RAID, replication, failover clusters, UPS) + firewalls/anti-DoS.

### Threats to stored data and data in transit + mitigation (8–10 marks)
**Threats/risks:**
- *At rest*: theft of media/backups, unauthorised/insider access, privilege abuse, SQL injection, malware/ransomware, accidental deletion, hardware failure, natural disasters, weak passwords.
- *In transit*: eavesdropping/sniffing, man-in-the-middle, session hijacking, data tampering, spoofing, DoS on the network.

**Strategies (self-shielding/mitigation):**
1. **Encryption**: at rest (TDE, disk encryption) and in transit (TLS/SSL, VPN).
2. **Strong authentication** (MFA, strong password policy) and **access control** (RBAC, least privilege).
3. **Firewalls, IDS/IPS**, network segmentation.
4. **Parameterised queries / input validation** against SQL injection.
5. **Regular patching** of DBMS/OS.
6. **Auditing & monitoring** of DB activity.
7. **Backups** (off-site / cloud) + disaster recovery plan.
8. **Physical security** of servers.
9. **Security policies, staff training**, background checks.
10. **Antivirus/anti-malware**, data masking, DLP.

### "Kibe's client wants a less secure system to save money" (6 marks): argue for strong security
1. **Cost of a breach ≫ cost of security**: fines, lawsuits, recovery and downtime cost far more.
2. **Legal/regulatory compliance**, e.g. Kenya's **Data Protection Act 2019**, which carries penalties for not protecting personal data.
3. **Protects reputation and customer trust**: a breach drives customers away.
4. **Protects data integrity**: decisions are made on correct data, and fraud and tampering are prevented.
5. **Ensures availability / business continuity** against ransomware, DoS and disasters.
6. **Protects intellectual property / competitive advantage** and prevents theft and fraud.
7. Many controls are cheap (access control, views, backups, patching, training), so security can be built in cost-effectively.

---

## 7. Distributed databases

**DDBMS** = software that manages a database spread over several sites connected by a network and makes the distribution **transparent** to users.

### Characteristics
1. **Data is distributed** across multiple sites (fragmentation: horizontal or vertical).
2. **Sites are connected by a communication network**.
3. **Logically related**: users see one database.
4. **Distribution transparency**: location, fragmentation and replication transparency (users don't need to know where the data is).
5. **Replication**: copies at several sites give availability and reliability.
6. **Local autonomy**: each site manages its own data and can work independently.
7. **Distributed query processing** and **distributed transaction management** (2-phase commit, concurrency control across sites).
8. **Improved reliability/availability**: failure of one site doesn't stop the whole system.

### Homogeneous vs heterogeneous DDBMS
| Homogeneous | Heterogeneous |
|---|---|
| All sites use the **same DBMS** software (e.g. all Oracle) | Sites may run **different DBMSs** (Oracle, MySQL, SQL Server), data models, OSs |
| Same schema/data model; sites are aware of each other | Different schemas; need gateways/translation and middleware |
| Easier to design, manage and query | More complex: schema and query translation, harder transactions |
| Usually built top-down | Usually arise from integrating existing systems (multidatabase/federated) |

---

## 8. Three-tier client–server architecture (diagram)
```
┌─────────────────────────┐
│ Tier 1: PRESENTATION    │  Client: browser / GUI. User interface, input & display
│ (Client)                │
└───────────┬─────────────┘
            │ requests / responses (HTTP)
┌───────────▼─────────────┐
│ Tier 2: APPLICATION     │  Application/web server: business logic, rules,
│ (Business logic/        │  validation, processing; talks to the DB (via ODBC/JDBC)
│  middle tier)           │
└───────────┬─────────────┘
            │ SQL queries / results
┌───────────▼─────────────┐
│ Tier 3: DATA            │  Database server + DBMS: stores data, runs queries,
│ (Database server)       │  manages security, integrity, concurrency
└─────────────────────────┘
```
**Advantages:** the thin client is easy to maintain; better **security** (the client never touches the DB directly); **scalability** (each tier scales on its own); business logic is centralised and reusable; tiers can be changed independently.

---

## 9. Characteristics of a modern DBMS (5–8 marks)
1. **Real-world entity modelling**: uses real-world entities and their attributes.
2. **Relation-based tables**: data stored in tables, easy to understand.
3. **Isolation of data and application / data independence**: data is separate from programs (logical & physical independence).
4. **Less redundancy**: normalisation removes duplication.
5. **Consistency & integrity**: enforced by constraints.
6. **Query language**: SQL for efficient retrieval and manipulation.
7. **ACID properties**: Atomicity, Consistency, Isolation, Durability for transactions.
8. **Multi-user access & concurrency control**: many users at once without conflicts.
9. **Multiple views**: different users see different views of the data.
10. **Security**: authentication, authorization, encryption.
11. **Backup & recovery** from failures.
12. **Scalability/support for big data, distributed and cloud deployment**.

---

## 10. Object databases (OODB)
- **Encapsulation**: an object bundles its **state (attributes)** and **behaviour (methods)** together and hides its internal structure. It is accessed only through its methods/interface.
- **Inheritance**: a subclass inherits the attributes and methods of a superclass (e.g. `Student` and `Lecturer` inherit from `Person`), which supports reuse and IS-A hierarchies.
- **Polymorphism (operator overloading)**: the same method name/operation behaves differently depending on the object's class (e.g. `area()` for Circle vs Rectangle). The method is bound at run time (late binding).
- Others: **Object identity (OID)**, a system-generated unique, immutable identifier; **complex objects** (nested, sets, lists).

**Complex applications that need OODBs instead of relational:**
1. **CAD/CAM** (engineering design): complex nested parts, versions.
2. **CASE** (software engineering tools): complex program structures.
3. **Multimedia systems**: images, audio, video (large complex objects).
4. **GIS** (geographic information systems): spatial objects, maps.
5. **Office information systems / document management**, scientific and medical systems.
Reason: they need complex data types, long transactions, versioning, and a close match with OO programming languages (no "impedance mismatch").

---

## 11. Database models (structures & rules)
- **Hierarchical model**: data organised as a **tree** (parent–child). **Each child has exactly one parent**, giving 1:N relationships only. Root at the top; access by navigating from the root. *Rules:* no child without a parent; deleting a parent deletes its children; M:N is hard to represent (needs duplication). E.g. IBM IMS.
- **Network model**: data as a **graph** of records connected by **sets** (owner–member). **A child (member) can have many parents (owners)**, so M:N is supported. Navigation uses pointers. *Rules:* a set has one owner type and one or more member types; a member cannot exist without its owner (if mandatory). E.g. CODASYL/IDMS.
- **Relational model**: data stored in **relations (tables)** of rows (tuples) and columns (attributes), linked through **keys** (PK/FK). *Rules:* each row is unique (primary key); atomic values (1NF); **entity integrity** (PK not null); **referential integrity** (an FK matches an existing PK or is null); column order and row order don't matter. Queried with SQL / relational algebra. E.g. MySQL, Oracle.

---

## 12. Last-minute checklist
- [ ] Can I write `CREATE INDEX`, `LIKE 'S%'`, and the `GROUP BY … HAVING AVG(salary) >= 2000` query + its RA with γ?
- [ ] Can I draw the **Canada** tree and the **Navy Suit** tree with σ/π pushed down?
- [ ] Can I draw the **query processing** flow and the **optimizer architecture** (rewriter, planner, algebraic space, method-structure space, cost model, size-distribution estimator)?
- [ ] Do I know **5 index evaluation factors** (access types, access time, insertion time, deletion time, space overhead)?
- [ ] B+ tree vs clustered; clustered vs non-clustered, each with an example?
- [ ] Can I draw the **ETL diagram**, the **star schema / data cube**, and explain the **4 DW characteristics** + **OLAP ops**?
- [ ] **CIA** goals → threats → 2 controls each?
- [ ] DDBMS characteristics + homogeneous vs heterogeneous?
- [ ] 3-tier diagram?
- [ ] Equi / non-equi / inner / natural join, each with an example?

**Exam technique:** match your answer to the marks (1 mark ≈ 1 point). "With the aid of a diagram" means the diagram itself carries marks, so always draw it and label it.
