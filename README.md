# CipherVault — Vigenère Cipher Studio & File Encryptor

An interactive, zero-dependency web application implementing the **Vigenère Cipher** (polyalphabetic substitution), built for the Cryptography Practical Project.

## Features
- **Encrypt & Decrypt Studio**: Real-time encryption/decryption with keyword strength meter, random key generator, punctuation preservation, and 5-letter block formatting.
- **File Vault (`.txt`)**: Upload any `.txt` file, encrypt or decrypt its contents locally in the browser, and download the processed file.
- **Step-by-Step Math & Tabula Recta**: Character-by-character breakdown showing $(P_i + K_i) \bmod 26$ and $(C_i - K_i + 26) \bmod 26$, paired with an interactive 26×26 Vigenère Square.
- **Theory & Exam Notes**: Quick reference covering formulas, Kasiski examination, One-Time Pad relation, and $O(n)$ time/space complexity.

## How to Run
1. Open `index.html` directly in any modern web browser (no server or installation required).
2. Or deploy directly via **GitHub Pages** (`Settings` → `Pages` → `Deploy from a branch`).

## Algorithm Overview
- **Encryption:** $C_i = (P_i + K_{i \bmod m}) \bmod 26$
- **Decryption:** $P_i = (C_i - K_{i \bmod m} + 26) \bmod 26$

Where $A = 0, B = 1, \dots, Z = 25$, and $m$ is the keyword length.
