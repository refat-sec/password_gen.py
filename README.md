# Password Generator

A lightweight Python utility that generates strong, randomized passwords using uppercase letters, lowercase letters, digits, and special characters.

## Features
- Combines letters (`a-z`, `A-Z`), digits (`0-9`), and special symbols (`!@#$%^&*`)
- Configurable password length (default is `12` characters; example script generates a `14`-character password)
- Uses Python's built-in `random` and `string` modules (no external dependencies required)

## Requirements
- Python 3.x

## Usage
1. Clone or download the repository:
   ```bash
   git clone [https://github.com/refat-sec/password-generator.git](https://github.com/refat-sec/password-generator.git)
   cd password-generator

1. Run the script:
   python3 password_gen.py

2. Example output:
   Generated Strong Password: xK9#mP2$vL7@qR

## Security Note
   For high-security accounts, production secrets, or sensitive credentials, consider using Python's secrets module (which generates cryptographically secure random values) or a dedicated password manager.
