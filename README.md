# Anurag-No_SQL

# 🎓 Student Performance Analysis using NoSQL Database

## 🏫 Project Information
**Course:** NoSQL and DBaaS 101 (NoSQL)  
**Submitted To:** Mr. Ankit Verma  
**Submitted By:**  
- **Name:** Anurag Yadav  
- **Section:** BCADS22  
- **Roll No:** 1240258111  

---

## 🎯 Objective
The main objective of this project is to **design, store, and analyze academic data** using a NoSQL database.  
It demonstrates how **MongoDB** can efficiently manage large, unstructured, and hierarchical data while supporting **advanced queries, aggregation, and analytics**.

---

## 🧩 Project Description
This project focuses on implementing a **NoSQL-based data model** for managing student academic records.  
Unlike traditional relational databases, NoSQL databases offer:  
- Schema flexibility  
- Faster scalability  
- Efficient handling of complex data such as arrays and subdocuments  

MongoDB is used to perform data operations such as filtering, joining, grouping, updating, deleting, and aggregating student academic records for performance analysis.

---

## ⚙️ Tools & Technologies Used
- **Database:** MongoDB (NoSQL)  
- **Interface:** Mongo Shell / MongoDB Compass  
- **Optional Language:** Python / Node.js (for connection and queries)  
- **Data Source:** Student Academic Dataset (JSON / CSV)  

---

## 📊 Problem Statements Implemented

### 1️⃣ Complex Filters & Projections
Used to extract only the required records and fields using conditions.  
Examples include filtering students by attendance percentage or specific skills and projecting only the required fields.

---

### 2️⃣ Joins ($lookup) and Aggregations
Used to join multiple collections such as *students*, *enrollments*, and *courses* using `$lookup`.  
Aggregation functions like `$group`, `$avg`, `$sum`, and `$project` are used to calculate totals, averages, and summaries.

---

### 3️⃣ Grouping, Sorting, and Limiting
Used to group records (like students per department), sort them (by marks or attendance), and limit results (like top 3 students).  
These help in identifying top performers and department-level statistics.

---

### 4️⃣ Update, Upsert, and Delete
Operations that modify, insert, or remove records:  
- **Update:** Modify specific fields like attendance or marks.  
- **Upsert:** Update a record if it exists, or insert it if it doesn’t.  
- **Delete:** Remove outdated or invalid documents.

---

### 5️⃣ Array & Operator Usage
Demonstrates the use of array operators such as `$in`, `$nin`, and `$all` to perform operations on arrays like *skills* or *activities*.  
Examples:  
- Students skilled in *Python* but not *C++*.  
- Students participating in both *Seminar* and *Hackathon*.

---

### 6️⃣ Subdocuments and Nested Conditions
Shows querying within embedded documents (subdocuments) using dot notation.  
Example:  
Find students in the *Computer Science* department who scored more than 80 in *Web Development*.

---

### 7️⃣ Advanced Aggregation (Challenge Level)
Advanced queries combining `$lookup`, `$group`, `$addToSet`, and `$avg` to:  
- Display faculty members with their students and average marks.  
- Find the most popular activity based on number of participants.

---

## 💡 Key Learnings
- Gained hands-on experience with **MongoDB Aggregation Framework**.  
- Learned to work with **arrays, subdocuments, and nested queries**.  
- Understood **data modeling** in a NoSQL database.  
- Practiced **real-world academic data analysis** using MongoDB.  

---

## 📁 Project Files
- Dataset File (JSON / CSV)  
- MongoDB Query Scripts  
- Project Report (PDF)  
- README Documentation  

---

## 👨‍💻 Author
**Anurag Yadav**  
Section: BCADS22  
Roll No: 1240258111  
