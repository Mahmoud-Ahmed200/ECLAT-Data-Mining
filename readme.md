
# ECLAT Algorithm – Frequent Itemset Mining

## 📌 Project Overview

This project is an implementation of the **ECLAT (Equivalence Class Transformation)** algorithm for **frequent itemset mining** and **association rule generation**.
It was developed as a **Data Mining course project** in collaboration with my colleagues.

The program:

* Reads transaction data from a CSV file
* Converts data from **horizontal** to **vertical** format
* Finds frequent itemsets using the ECLAT algorithm
* Generates association rules based on **minimum support** and **minimum confidence**

---

## 🧠 Algorithm Used

* **ECLAT Algorithm**
* Uses **vertical data representation**
* Efficiently computes frequent itemsets using **TID-set intersections**

---

## 📂 Input Format

The program expects a CSV file named:

```
data.csv
```

### Example Format:

```
TID, Items
1, A,B,C
2, A,C
3, B,C
4, A,B
```

* First column: Transaction ID (TID)
* Second column: List of items (single-character items separated by commas)

---

## ⚙️ Features

* User-defined **minimum support count**
* User-defined **minimum confidence**
* Displays:

  * Vertical dataset
  * Frequent itemsets by size
  * Association rules with:

    * Support
    * Confidence
    * Lift
    * Rule strength indicator

---

## 🛠️ Technologies Used

* **C++**
* STL containers:

  * `map`
  * `set`
  * `vector`
* File handling (`fstream`)
* Set operations (`set_intersection`, `set_difference`)

---

## ▶️ How to Run

1. Place `data.csv` in the same directory as the source file.
2. Compile the program:

   ```bash
   g++ eclat.cpp -o eclat
   ```
3. Run the program:

   ```bash
   ./eclat
   ```
4. Enter:

   * Minimum support count
   * Minimum confidence

---

## 📊 Output

* Vertical representation of transactions
* All frequent itemsets grouped by size
* Generated association rules marked as:

  * `[Strong]`
  * `[Not Strong]`

---

## 👥 Team

This project was developed collaboratively as part of a **Data Mining academic project**.

---

## 📌 Notes

* Items are assumed to be **single characters**.
* The project is designed for **learning and academic purposes**, not large-scale datasets.

---

