# Hybrid Encryption System Using AES and RSA

**Developed by:** Muhammad Shahnawaz  
**Project type:** Semester Project  
**Signature:** Muhammad Shahnawaz

## 1. Project Overview

The Hybrid Encryption System is a Java desktop application that demonstrates how symmetric and asymmetric encryption can work together to protect files and text. It uses AES-256 in Galois/Counter Mode (GCM) to encrypt data and RSA-2048 with OAEP-SHA256 padding to protect the AES secret key.

The application has a graphical user interface built with Java Swing. Users can create an account, log in, generate an RSA key pair, encrypt or decrypt files, and encrypt or decrypt text.

## 2. Main Features

- **User registration:** Create an account with a username, email address, and password.
- **Login:** Sign in using a username or email address.
- **Password hashing:** Registered account passwords are stored as salted PBKDF2-HMAC-SHA256 hashes rather than plain-text passwords.
- **RSA key generation:** Generate a 2048-bit RSA public/private key pair and save the keys as Base64 text files.
- **File encryption:** Encrypt a selected file using a newly generated AES-256 key; protect that AES key with the receiver's RSA public key.
- **File decryption:** Recover the AES key using the matching RSA private key, then decrypt the file.
- **Text encryption and decryption:** Encrypt text and display the encrypted package as Base64; decrypt Base64 encrypted text.
- **Process log:** Display the main file-encryption and decryption steps.
- **Local processing:** The application performs its cryptographic processing on the computer where it is running.

## 3. Technologies and Algorithms

| Technology / Algorithm | Purpose |
|---|---|
| Java | Main programming language |
| Java Swing | Desktop graphical user interface |
| Java Cryptography Architecture (JCA) | Cryptographic operations |
| AES-256-GCM | Data encryption and integrity authentication |
| RSA-2048 | Public/private key pair |
| RSA-OAEP with SHA-256 | Encrypting the AES key |
| PBKDF2-HMAC-SHA256 | Hashing registered user passwords |
| Base64 | Storing/displaying encoded key and text data |

## 4. How the System Works

### Encryption

1. The user selects a file or enters text.
2. The application generates a fresh random AES-256 secret key.
3. AES-256-GCM encrypts the selected data and creates a random 12-byte IV.
4. RSA-2048-OAEP encrypts the AES key using the receiver's public key.
5. For files, the application writes a `.henc` package containing the encrypted-key length, encrypted AES key, IV, and AES ciphertext.
6. For text, the encrypted package is displayed as Base64 text.

### Decryption

1. The user selects the encrypted file or pastes the Base64 encrypted text.
2. The application uses the matching RSA private key to recover the AES key.
3. AES-GCM decrypts the data and verifies its authentication tag.
4. For files, the restored data is saved with the prefix `decrypted_`.

## 5. Installation and Setup

### Requirements

- Windows, macOS, or Linux
- Java Development Kit (JDK) 11 or later (JDK 21 is suitable)
- No third-party Java libraries are required by the source code.

### Step 1: Install Java

Install a JDK and verify it in a terminal:

```bash
java -version
javac -version
```

Both commands should display an installed Java version.

### Step 2: Download the project

Clone the repository:

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/YOUR-REPOSITORY-NAME.git
cd YOUR-REPOSITORY-NAME
```

Alternatively, download the repository ZIP from GitHub and extract it.

### Step 3: Compile

Make sure `SecurePortal.java` is in the current directory, then run:

```bash
javac SecurePortal.java
```

### Step 4: Run

```bash
java SecurePortal
```

The login window should open.

## 6. Using the Application

### Create an account

1. Open the application.
2. Select **New user? Create Account**.
3. Enter a username, valid email, password, and password confirmation.
4. Select **Create Account**.
5. Sign in using the new username or email and password.

### Generate RSA keys

1. Open **RSA Key Management**.
2. Select **Generate RSA-2048 Key Pair**.
3. Choose a folder for the key files.
4. The application saves `public.key` and `private.key`.

**Important:** Share only the public key. Keep the private key secret and backed up securely. Anyone who obtains the private key may be able to decrypt data intended for its owner.

### Encrypt a file

1. Open **File Encryption**.
2. Browse to the file to encrypt.
3. Select the receiver's `public.key`.
4. Select **Encrypt File**.
5. The encrypted output is saved beside the original file with `.henc` appended to its name.

### Decrypt a file

1. Open **File Encryption**.
2. Select the `.henc` file.
3. Select the matching `private.key`.
4. Select **Decrypt File**.
5. The recovered file is saved with `decrypted_` added to its filename.

### Encrypt or decrypt text

1. Open **Text Encryption**.
2. To encrypt, enter text, select the receiver's public key, and choose **Encrypt**.
3. Copy or save the Base64 result.
4. To decrypt, paste the Base64 result, select the matching private key, and choose **Decrypt**.
5. Use **Copy Output** to copy the result.

## 7. Files Created by the Application

| File | Description |
|---|---|
| `public.key` | RSA public key; can be shared |
| `private.key` | RSA private key; must remain secret |
| `*.henc` | Encrypted file package |
| `decrypted_*` | Restored output file |
| `secureportal_users.txt` | Local registered-user records stored in the user's home directory |

The `secureportal_users.txt` file is created in the current operating-system user's home directory, not necessarily in the project folder.

## 8. Project Structure

```text
SecurePortal/
├── SecurePortal.java
├── README.md
└── .gitignore
```

## 9. Security Notes and Limitations

- The source currently contains a demo portal login username and password in constants. They are visible to anyone who can read the public source. Change the demo credentials before publishing, and do not use a real or reused password.
- Do not upload `private.key`, real user data, or `secureportal_users.txt`.
- Keep a secure backup of the private key. Encrypted files cannot be decrypted if the matching private key is lost.
- The application uses local text-file storage for registered accounts; it is a small academic demonstration, not a production account-management service.
- The registration form accepts passwords of at least four characters. For real-world use, stronger password rules and additional protections are needed.
- The application reads selected files into memory, so very large files may require substantial memory.
- Test the program with non-sensitive sample files before relying on it.
- This project demonstrates cryptographic concepts; it has not been presented as an independently security-audited product.

## 10. Author

**Name:** Muhammad Shahnawaz  
**Project:** Hybrid Encryption System Using AES and RSA  
**Signature:** Muhammad Shahnawaz

---

*Created as an academic semester project.*
