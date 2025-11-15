Hello Git

--I am adding this from the feature branch




# Random Code — Python: Random Password Generator

A small, self-contained script that generates secure random passwords.







```python
#!/usr/bin/env python3
"""
Random password generator
Usage: adjust length variable or call generate_password(n)
"""
import string
import secrets

def generate_password(length: int = 16) -> str:
    alphabet = string.ascii_letters + string.digits + string.punctuation
    # Exclude ambiguous characters if desired:
    ambiguous = {'"', "'", "\\", "`", " "}
    alphabet = ''.join(ch for ch in alphabet if ch not in ambiguous)
    return ''.join(secrets.choice(alphabet) for _ in range(length))

if __name__ == "__main__":
    print(generate_password(16))
```