
# 📘 ToyDB Project — PF, SP, and AM Layer Implementation

### *Buffer Manager + Slotted Page + B+ Tree Index Construction*

**Course Project Submission**

---

## 👥 Contributors

* **Raghuveer Kulkarni(B23ES1020)**
* **Garv Sheth(B23ES1016)**

---

# 📌 Project Overview

This project extends the provided **ToyDB** system. ToyDB initially contains:

* **PF layer**: Paged File Manager (fixed-size disk pages)
* **AM layer**: B+ Tree Access Method (indexing)

We were required to implement the following **three objectives**:

---

# ✅ Objective 1 — Buffer Manager (PF Layer)

We implemented a **buffer pool** in the PF layer with:

* **Configurable buffer size**
* **Two page replacement strategies**
  ✔ LRU (Least Recently Used)
  ✔ MRU (Most Recently Used)
* **Dirty bit tracking**
* **Pin/Unpin (Fix/Unfix) logic**
* **Hash table for page lookup**
* **I/O Statistics collection**

  * Logical reads / writes
  * Physical reads / writes
* **Test program:** `test_buffer.c`

### 📂 Files Modified / Added

* `pflayer/buf.c` (major changes)
* `pflayer/pf.c` (integration)
* `pflayer/hash.c` (page table structure)
* `pflayer/pf.h` (added prototypes)
* Added test program: `test_buffer.c`

---

# 🔧 Objective 1 — How to Compile & Run

Run from project **root directory**:

### 1️⃣ Compile PF Layer

```bash
gcc -std=gnu89 -c pflayer/pf.c    -o pflayer/pf.o
gcc -std=gnu89 -c pflayer/buf.c   -o pflayer/buf.o
gcc -std=gnu89 -c pflayer/hash.c  -o pflayer/hash.o
```

### 2️⃣ Compile and Run Test

```bash
gcc -std=gnu89 -I./pflayer test_buffer.c pflayer/*.o -o test_buffer
./test_buffer
```

### 🟢 Expected Output

* Page fix/unfix operations
* Replacement (LRU/MRU) demonstration
* Buffer contents printout
* I/O statistics summary

---

# ✅ Objective 2 — Slotted Page Layer (SP Layer)

We implemented **variable-length record storage** on top of PF:

* Slotted-page layout with header + slot directory
* `SP_InsertRecord`, `SP_DeleteRecord`, `SP_GetRecord`
* Page compaction logic
* Table-level sequential scan
* Space utilization computation
* Test program: `test_sp_insert.c`

### 📂 Files Added

* `pflayer/spage.c`
* `pflayer/spage.h`
* Test program: `test_sp_insert.c`

---

# 🔧 Objective 2 — How to Compile & Run

### 1️⃣ Compile PF + SP Layer

```bash
gcc -std=gnu89 -c pflayer/pf.c    -o pflayer/pf.o
gcc -std=gnu89 -c pflayer/buf.c   -o pflayer/buf.o
gcc -std=gnu89 -c pflayer/hash.c  -o pflayer/hash.o
gcc -std=gnu89 -c pflayer/spage.c -o pflayer/spage.o
```

### 2️⃣ Compile and Run the SP test

```bash
gcc -std=gnu89 -I./pflayer test_sp_insert.c pflayer/*.o -o test_sp_insert
./test_sp_insert
```

### 🟢 Expected Output

* Creation of slotted-page file: `studentdb.sp`
* RID assignment printouts (pageNum, slotNum)
* Successful insertion of multiple records

---

# ✅ Objective 3 — B+ Tree Index Construction (AM Layer)

We implemented two index build strategies:

### ✔ **(A) Incremental Inserts**

* Read records sequentially from `studentdb.sp`
* Insert into B+ Tree one-by-one

### ✔ **(B) Sort + Bulk Load (Sorted Inserts)**

* Collect key-RID pairs
* Sort them
* Insert sorted keys → produces fewer splits and better performance

### ✔ Stats collected:

* Page reads
* Page writes
* Node splits
* Tree height
* Time taken

### ✔ Test program: `test_am_build.c`

### 📂 Files Added / Modified

* `amlayer/am_build.c` (main implementation)
* `amlayer/am_stats.c` (statistics)
* `amlayer/am.h` (added prototypes)
* `test_am_build.c`

---

# 🔧 Objective 3 — How to Compile & Run

Run each command from **project root**:

### 1️⃣ Compile PF + SP

```bash
gcc -std=gnu89 -c pflayer/pf.c    -o pflayer/pf.o
gcc -std=gnu89 -c pflayer/buf.c   -o pflayer/buf.o
gcc -std=gnu89 -c pflayer/hash.c  -o pflayer/hash.o
gcc -std=gnu89 -c pflayer/spage.c -o pflayer/spage.o
```

### 2️⃣ Compile AM Layer

```bash
gcc -std=gnu89 -I./pflayer -c amlayer/amfns.c     -o amlayer/amfns.o
gcc -std=gnu89 -I./pflayer -c amlayer/amglobals.c -o amlayer/amglobals.o
gcc -std=gnu89 -I./pflayer -c amlayer/aminsert.c  -o amlayer/aminsert.o
gcc -std=gnu89 -I./pflayer -c amlayer/amscan.c    -o amlayer/amscan.o
gcc -std=gnu89 -I./pflayer -c amlayer/amsearch.c  -o amlayer/amsearch.o
gcc -std=gnu89 -I./pflayer -c amlayer/amstack.c   -o amlayer/amstack.o
gcc -std=gnu89 -I./pflayer -c amlayer/amprint.c   -o amlayer/amprint.o
gcc -std=gnu89 -I./pflayer -c amlayer/am.c        -o amlayer/am.o

# Objective 3 files
gcc -std=gnu89 -I./pflayer -c amlayer/am_stats.c  -o amlayer/am_stats.o
gcc -std=gnu89 -I./pflayer -c amlayer/am_build.c  -o amlayer/am_build.o
```

### 3️⃣ Compile and run index-build test

```bash
gcc -std=gnu89 -I./pflayer amlayer/test_am_build.c \
    pflayer/*.o amlayer/*.o \
    -o test_am_build

./test_am_build studentdb.sp student_index
```

### 🟢 Expected Output

Two sections:

#### **Incremental Build**

* Build time
* Page reads
* Page writes
* Node splits

#### **Sort-then-Insert Build**

* Build time
* Fewer splits
* Lower I/O

---

# 📊 Output Files

### Objective 1

* No files created — console statistics printed.

### Objective 2

* `studentdb.sp` — slotted-page table

### Objective 3

Generated index files (example):

```
student_index.0
student_index.1
```

---

# 🧠 High-Level Understanding (Summarized for Viva)

### 🔹 PF Layer

* Handles fixed-size pages from disk.
* Buffer manager reduces disk I/O using caching.
* Implemented LRU / MRU replacement.

### 🔹 SP Layer

* Stores variable-length records.
* Uses slotted-page format (header + slot directory).
* Supports insertion, deletion, scanning.
* Handles fragmentation and compaction.

### 🔹 AM Layer (B+ Tree)

* Supports efficient searching via indexing.
* Two index build strategies implemented:

  * Incremental inserts (more splits)
  * Sort + bulk insert (more efficient)

---

# 🎯 Final Notes

* All code compiles with **GNU89** standard.
* No external libraries needed.
* All test files (`test_buffer.c`, `test_sp_insert.c`, `test_am_build.c`) included for evaluation.


