# 🏥 Medical Data Validator

A Python-based data validation system that checks structured medical records for correctness and reports invalid fields.

---

# 🚀 Features

- Validates medical patient records
- Checks required fields and data types
- Uses regex for ID validation (`patient_id`, `last_visit_id`)
- Validates gender, age, and medication formats
- Reports exact invalid fields in each record
- Modular function-based design

---

# 🧠 How it works

The program:

1. Takes a list of medical records (dictionaries)
2. Checks each record for:
   - Correct keys
   - Valid data types
   - Format rules (using regex)
3. Identifies invalid fields per record
4. Prints detailed error messages or confirms validity

---

# ▶️ How to run

Make sure Python is installed, then run:

```bash
python main.py
```

---

# 📌 Example Output

```text
Unexpected format 'patient_id: p1002' at position 1.
Unexpected format 'gender: male' at position 1.

Valid format.
```

---

# 🛠 Technologies Used

- Python 3
- Regular Expressions (`re`)
- Lists & Dictionaries
- Functions & Loops

---

# 📂 Project Structure

```text
medical-data-validator/
│
├── main.py
└── README.md
```

---

# 📚 What I learned

- Data validation techniques
- Using regex for pattern matching
- Working with structured data (dictionaries)
- Writing modular Python functions
- Error detection and reporting logic

---

# 🚀 Future Improvements

- Export validation report to a file (JSON/CSV)
- Add summary statistics (valid vs invalid records)
- Improve error message formatting
- Support external data input (files/APIs)

---

# 👨‍💻 Author

AdvikGM
