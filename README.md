# Notes-Saver-System-Using-Python-

## 📌 Overview

The **Notes Saver Application** is a simple command-line tool built with Python that allows users to create and read notes. Each note is stored as a text file in a dedicated folder.

This project is ideal for beginners to understand **file handling**, **modular programming**, and **basic CLI applications**.

---

## 🚀 Features

* ✅ Create new notes
* ✅ Read existing notes
* ✅ Prevent duplicate note titles
* ✅ Stores notes as `.txt` files
* ✅ Simple and user-friendly interface

---

## 📂 Project Structure

```
project/
│
├── main.py              # Main program file
├── notes_manager.py     # Handles note operations
└── notes/               # Folder where notes are stored
```

---

## ⚙️ How It Works

1. When the program starts, it creates a folder named `notes` (if it doesn't exist).
2. Users can:

   * Create a note (saved as a `.txt` file)
   * Read a note by entering its title
3. Each note is stored with its title as the filename.

---

## ▶️ How to Run

1. Make sure Python is installed
2. Save the files:

   * `main.py`
   * `notes_manager.py`
3. Run the program:

```
python main.py
```

---

## 🖥️ Sample Menu

```
Main Menu
1. Create a New Note
2. Read an Existing Note
3. Exit
```

---

## ❗ Error Handling

* Prevents empty note titles
* Avoids duplicate notes
* Displays message if note is not found

---

## 📚 Concepts Used

* File Handling (`open`, `read`, `write`)
* OS Module (`os.path`, `os.makedirs`)
* Functions and Modules
* Conditional Statements
* Loops

---

## 🔮 Future Improvements

* Add update/edit note feature
* Add delete note option
* Add search functionality
* GUI version using Tkinter

---

## 👨‍💻 Author

Developed as a beginner-friendly Python project.

