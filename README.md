# 🔒 Encrypted Keylogger Proof-of-Concept (PoC)

---

## ⚠️ **DISCLAIMER: FOR EDUCATIONAL & ETHICAL TESTING ONLY**

This script is provided **strictly for educational purposes** and for ethical security testing (e.g., penetration testing, learning defense mechanisms).

* **UNAUTHORIZED USE IS ILLEGAL AND HIGHLY UNETHICAL.**
* **Do not deploy this script on any system you do not own or have explicit, written permission to test.**
* This PoC is designed to run locally, includes a visible kill switch, and **simulates** network exfiltration without actually connecting to a remote server.

---

## ✨ Features

* **Local Keystroke Capture:** Uses `pynput` to reliably capture keyboard events.
* **Strong Encryption:** Uses **Fernet symmetric encryption** (from the `cryptography` library) to secure logs before writing them to disk.
* **Automatic Key Management:** Generates a new `secret.key` file if one doesn't exist, ensuring logs are always encrypted with a known key.
* **Periodic Exfiltration Simulation:** Runs a background thread to periodically collect the buffer, encrypt the data, write it locally (`secure_logs.json`), and simulate a network POST request.
* **Graceful Kill Switch:** Stops the logger and all background threads via the secure combination: **`Ctrl + Alt + K`**.

---

## ⚙️ Prerequisites

This script requires Python 3.x. You must install the necessary external libraries:

```bash
pip install pynput cryptography
```

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
