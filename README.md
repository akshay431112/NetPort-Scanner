# 🔎 Network Port Scanner (Python)

A simple Python-based network port scanner that checks whether common ports on a target IP address are open or closed.
This project helps in understanding basic network scanning and troubleshooting techniques using Python.

---

## 📌 Overview

Network administrators often need to verify whether specific ports on a server are open or accessible.
This script automates the process by scanning a list of common ports and reporting their status.

---

## 🚀 Features

- Scan a target IP address
- Detect open and closed ports
- Simple and lightweight script
- Beginner-friendly Python networking project
- Useful for network troubleshooting and learning

---

## 🛠️ Tech Stack

- Language: Python 3
- Module Used: socket (built-in Python networking module)

---

## 📂 Project Structure

port-scanner/
│
├── port_scanner.py
└── README.md

---

## ⚙️ Installation

Clone the repository:

git clone https://github.com/your-username/port-scanner-python.git
cd port-scanner-python

No external libraries are required.

---

## ▶️ Usage

Run the script:

python port_scanner.py

Enter the target IP address when prompted.

Example:

Enter target IP address: 8.8.8.8

---

## 📊 Example Output

Scanning 8.8.8.8...

❌ Port 21 is CLOSED
❌ Port 22 is CLOSED
❌ Port 23 is CLOSED
❌ Port 25 is CLOSED
❌ Port 53 is CLOSED
✅ Port 80 is OPEN
❌ Port 110 is CLOSED
❌ Port 139 is CLOSED
❌ Port 143 is CLOSED
✅ Port 443 is OPEN

Scan Completed.

---

## 🎯 Use Cases

This tool is useful for:

- System Administrators
- DevOps Engineers
- Network Engineers
- Students learning networking with Python

---

## 📈 Future Improvements

- Scan custom port ranges
- Multi-threaded fast scanning
- Export results to CSV
- Add banner grabbing
- Build a web dashboard

---

## 👨‍💻 Author

Akshay Dandge  
System Administrator | Learning Python Automation | Aspiring DevOps Engineer

---

## ⭐ Support

If you find this project helpful, consider giving it a ⭐ on GitHub.
