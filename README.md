# ⌨️ Keystroke Logger — Security Research Project

<p align="center">
  **Python-Based Keystroke Monitoring Research**
  
  Educational Project • Python • HTTP • Security Research
</p>

---

## 📖 About This Project

This project explores how keystroke-monitoring software works and how captured input can be handled by a separate server in a controlled security-testing environment.

It demonstrates concepts related to:

- Keyboard event monitoring
- Client-server communication
- HTTP POST requests
- JSON data handling
- Log management
- Security awareness and endpoint protection

**Note:** This project is intended strictly for authorised, consent-based testing in isolated lab environments.

---

## 📂 Project Structure

```text
keylogger-pentest/
│
├── keylogger.py       # Client-side monitoring component
├── receiver.py        # Server-side log receiver
├── README.md          # Project documentation
│
└── received_logs.txt  # Local demonstration logs
```

---

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.9+ | Main programming language |
| pynput | Keyboard event handling |
| requests | HTTP communication |
| PyInstaller | Python application packaging |
| HTTP Server | Client-server communication |

---

## 🔄 Project Architecture

The project demonstrates a client-server architecture.

```text
┌─────────────────────────┐
│     CLIENT MACHINE      │
│                         │
│     keylogger.py        │
│                         │
│  Keyboard Event Handler │
│           │             │
│           ▼             │
│     Data Processing     │
│           │             │
│           ▼             │
│     HTTP POST Request   │
└───────────┬─────────────┘
            │
            │ HTTP / JSON
            ▼
┌─────────────────────────┐
│      SERVER MACHINE     │
│                         │
│      receiver.py        │
│                         │
│      HTTP Server        │
│           │             │
│           ▼             │
│     Data Processing     │
│           │             │
│           ▼             │
│      Log Storage        │
└─────────────────────────┘
```

---

## 📚 Learning Objectives

Through this project, the main learning objectives are:

1. Understand keyboard event handling in Python.
2. Learn basic client-server architecture.
3. Understand HTTP POST requests.
4. Learn how JSON data is transferred.
5. Understand how monitoring software can create security risks.
6. Explore endpoint security and detection concepts.

---

## 🛡️ Security Considerations

Keystroke monitoring involves sensitive information.

For this reason:

- Only use explicitly authorised test environments.
- Never monitor another person's keyboard without informed consent.
- Never collect passwords, personal messages, or confidential information.
- Do not distribute monitoring software to unsuspecting users.
- Keep demonstration data local and protected.
- Stop monitoring when the authorised test ends.

---

## ⚖️ Legal Disclaimer

This project is provided exclusively for educational purposes and authorised security research.

Permitted environments include:

- Systems you own.
- Isolated virtual machines.
- Controlled cybersecurity laboratories.
- Environments where you have explicit written authorisation.

Unauthorised monitoring or collection of another person's information may violate applicable laws.

The author is not responsible for misuse of this project.

---

## 🚀 Final Note

**Learn how security tools work. Understand their risks. Build better defences.**

<p align="center">
  Made with ❤️ and Python
</p>
