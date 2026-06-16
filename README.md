
<div align="center"> <video src="https://github.com/user-attachments/assets/5a529400-eff6-4625-9161-0ab6aace9315" 
                       width="100%" autoplay loop muted></video> <p><i>Real-time Message Encryption & Dcryption</i></p> </div> 

# Caesar Cipher Tool in Python

A lightweight, efficient command-line Python script that implements the classic Caesar cipher encryption algorithm. This project demonstrates foundational concepts in computer science, including ASCII value manipulation, character encoding, and input normalization.

##  Features

- **Character Wrapping:** Seamlessly wraps around the alphabet (`Z` shifts back to `A` and vice versa).
- **Punctuation Preservation:** Automatically detects and leaves non-alphabetical characters (spaces, numbers, punctuation) unaltered.
- **Dynamic Shift Keys:** Accepts both positive and negative integer shift keys.

##  How It Works

The Caesar cipher works by shifting each letter in a message by a fixed number of positions down the alphabet. 

This implementation converts the characters into their respective ASCII values using Python's native `ord()` function, applies the user-defined shift, handles boundary wrapping based on uppercase ASCII constraints (`65` for `A` to `90` for `Z`), and reconstructs the string using `chr()`.

##  Getting Started

### Prerequisites
- Python 3.x installed on your machine.

### Installation & Running

1. Clone this repository to your local machine:
   ```bash
   git clone https://github.com
   ```
2. Navigate into the project directory:
   ```bash
   cd YOUR-REPO-NAME
   ```
3. Run the script via your terminal:
   ```bash
   python3 cipher.py
   ```

## Usage Example

```text
Message to Encrypt: Hello, World!
Shift key (integer): 3

Encrypted Message: KHOOR, ZRUOG!
```

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to check out the issues page if you want to add support for preserving lowercase character states or adding a decryption module.
