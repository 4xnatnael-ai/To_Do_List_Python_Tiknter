 

---

# 📝 To_Do_List_Python_Tkinter

A simple **To-Do List desktop application** built using **Python** and **Tkinter**.
This app allows users to **add, delete, and clear tasks** using a clean graphical interface.

---

## 🚀 Features

* Add new tasks
* Delete selected tasks
* Clear all tasks
* Simple and beginner-friendly GUI

---

## 🛠 Requirements

* Python 3.x
* Tkinter (comes pre-installed with Python)

---

## ▶️ How to Run

1. Clone or download this repository
2. Open a terminal in the project folder
3. Run the following command:
 

---

 

```python
import tkinter as tk
from tkinter import messagebox

def add_task():
    task = entry.get()
    if task != "":
        listbox.insert(tk.END, task)
        entry.delete(0, tk.END)
    else:
        messagebox.showwarning("Warning", "Please enter a task")

def delete_task():
    try:
        selected_task = listbox.curselection()
        listbox.delete(selected_task)
    except:
        messagebox.showwarning("Warning", "Please select a task to delete")

def clear_tasks():
    listbox.delete(0, tk.END)

# Main window
root = tk.Tk()
root.title("To-Do List")
root.geometry("300x400")

# Entry
entry = tk.Entry(root, width=25, font=("Arial", 12))
entry.pack(pady=10)

# Buttons
add_btn = tk.Button(root, text="Add Task", width=20, command=add_task)
add_btn.pack(pady=5)

delete_btn = tk.Button(root, text="Delete Task", width=20, command=delete_task)
delete_btn.pack(pady=5)

clear_btn = tk.Button(root, text="Clear All", width=20, command=clear_tasks)
clear_btn.pack(pady=5)

# Listbox
listbox = tk.Listbox(root, width=30, height=10)
listbox.pack(pady=10)

root.mainloop()

 
