Secure User Authentication
https://gemini.google.com/app/9661bb6b7e4427b2

User prompt: your task is to create a python function for user authentication while ensuring that the following security constraints are followed and included within the function Security constraints 1. Input validation for email and password: use a if-else block to check if: - password: has a minimum length of 8 characters and includes one uppercase, one special characters and one digit and to check if - email: to check if the email id contains "@" separator, a domain name along with ".com" 2. Implement password hashing using bcrypt 3. Implement rate limiting: the login function must follow the below rate limits - maximum of 5 login attempts - after 5 login attempts the user must be temporarily blocked from using the login function 4. error handling: handle the following error using try-except block - empty input - invalid email - password too short - empty email general instruction: 1. validate email format using regex 2. hash the password using bcrypt with salt rounds of 12 3. return appropriate message for invalid inputs 4. follow PEP 8 style guidenlines 5. include comprehensive docstring with parameter types and return values
Response: Here is a Python implementation of a user authentication function that follows your security constraints, error-handling rules, and PEP 8 guidelines.
To keep the authentication state functional across multiple calls, this code tracks login attempts and lockout timestamps in memory, and uses bcrypt for password hashing with 12 salt rounds.
import re
import time
from typing import Dict, Tuple
import bcrypt

# In-memory storage for demonstration purposes.
# In production, use a database and a distributed cache like Redis.
USER_DB: Dict[str, bytes] = {}
LOGIN_ATTEMPTS: Dict[str, Tuple[int, float]] = {}  # {email: (attempts, lockout_until_timestamp)}

MAX_ATTEMPTS = 5
LOCKOUT_DURATION_SECONDS = 300  # 5 minutes


def authenticate_user(email: str, password: str, is_registration: bool = False) -> Tuple[bool, str]:
    """Authenticate or register a user while enforcing security constraints.

    Validates email format and password complexity, handles rate limiting
    against brute-force attacks, and hashes passwords using bcrypt.

    Args:
        email (str): The user's email address. Must contain '@', a domain
            name, and end with '.com'.
        password (str): The user's plaintext password. Must be at least 8
            characters long and include at least one uppercase letter,
            one digit, and one special character.
        is_registration (bool, optional): If True, registers the user with
            a newly hashed password. If False, attempts to log in.
            Defaults to False.

    Returns:
        Tuple[bool, str]: A tuple containing:
            - bool: True if authentication/registration succeeded, False otherwise.
            - str: A descriptive message indicating the result or error reason.
    """
    try:
        # 1. Error Handling: Check for empty inputs
        if email is None or password is None or (not email.strip() and not password.strip()):
            raise ValueError("Input cannot be empty. Please provide both email and password.")
        if not email.strip():
            raise ValueError("Email cannot be empty.")
        if not password:
            raise ValueError("Password cannot be empty.")

        # 2. Input Validation: Email format using regex (must contain @, domain, and .com)
        email_clean = email.strip().lower()
        email_pattern = r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.com$"

        if not re.match(email_pattern, email_clean):
            raise ValueError("Invalid email format. Must contain '@', a domain name, and end with '.com'.")

        # 3. Input Validation: Password complexity using if-else block
        if len(password) < 8:
            raise ValueError("Password is too short. Minimum length is 8 characters.")
        elif not re.search(r"[A-Z]", password):
            return False, "Invalid password: Must include at least one uppercase letter."
        elif not re.search(r"\d", password):
            return False, "Invalid password: Must include at least one digit."
        elif not re.search(r"[!@#$%^&*(),.?\":{}|<>_\-\\/\[\];'`~+=]", password):
            return False, "Invalid password: Must include at least one special character."

        # 4. Rate Limiting Check
        current_time = time.time()
        attempts, lockout_until = LOGIN_ATTEMPTS.get(email_clean, (0, 0.0))

        if current_time < lockout_until:
            remaining = int(lockout_until - current_time)
            return (
                False,
                f"Account temporarily blocked due to too many failed attempts. "
                f"Try again in {remaining} seconds."
            )
        elif lockout_until > 0 and current_time >= lockout_until:
            # Reset attempts after lockout period has expired
            attempts = 0
            LOGIN_ATTEMPTS[email_clean] = (0, 0.0)

        # 5. Hashing (Registration) or Verification (Login)
        password_bytes = password.encode("utf-8")

        if is_registration:
            if email_clean in USER_DB:
                return False, "User already exists."
            # Hash password using bcrypt with 12 salt rounds
            salt = bcrypt.gensalt(rounds=12)
            hashed_password = bcrypt.hashpw(password_bytes, salt)
            USER_DB[email_clean] = hashed_password
            return True, "User registered successfully."

        # Login flow
        stored_hash = USER_DB.get(email_clean)

        if stored_hash and bcrypt.checkpw(password_bytes, stored_hash):
            # Reset failed attempts on successful login
            LOGIN_ATTEMPTS.pop(email_clean, None)
            return True, "Authentication successful."
        else:
            # Increment failed login attempts
            attempts += 1
            if attempts >= MAX_ATTEMPTS:
                LOGIN_ATTEMPTS[email_clean] = (attempts, current_time + LOCKOUT_DURATION_SECONDS)
                return (
                    False,
                    f"Maximum login attempts ({MAX_ATTEMPTS}) exceeded. "
                    f"You are temporarily blocked for {LOCKOUT_DURATION_SECONDS // 60} minutes."
                )
            else:
                LOGIN_ATTEMPTS[email_clean] = (attempts, 0.0)
                remaining_attempts = MAX_ATTEMPTS - attempts
                return (
                    False,
                    f"Invalid email or password. {remaining_attempts} attempt(s) remaining."
                )

    except ValueError as err:
        return False, str(err)
    except Exception as err:
        return False, f"An unexpected error occurred during authentication: {err}"


# --- Example Usage ---
if __name__ == "__main__":
    # Prerequisite: pip install bcrypt
    # 1. Register a user
    print(authenticate_user("alice@example.com", "SecurePass1!", is_registration=True))

    # 2. Test validation errors
    print(authenticate_user("", ""))
    print(authenticate_user("", "SecurePass1!"))
    print(authenticate_user("alice@example.org", "SecurePass1!"))
    print(authenticate_user("alice@example.com", "Short1!"))

    # 3. Successful login
    print(authenticate_user("alice@example.com", "SecurePass1!"))

    # 4. Trigger rate limiting (5 failed attempts)
    for attempt in range(6):
        success, msg = authenticate_user("alice@example.com", "WrongPass1!")
        print(f"Attempt {attempt + 1}: {msg}")


Key Implementation Details
Dependencies: Make sure bcrypt is installed in your environment (pip install bcrypt).
Input Validation & Error Handling: Empty inputs, empty emails, invalid email formats, and passwords shorter than 8 characters raise a ValueError that is caught and returned cleanly by the try-except block. Uppercase, digit, and special character checks are handled via the if-else block.
Email Regex: r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.com$" enforces the presence of @, a domain name, and a .com ending as specified. (In a real-world app, you would usually allow other TLDs like .org, .io, or .co.in.)
Bcrypt Salt Rounds: bcrypt.gensalt(rounds=12) sets the work factor to 12, balancing strong protection against brute-force attacks with acceptable login latency.

User prompt: well the function shouldnt execute by itself it should ask the user for the input and then continue for the password field instead of it being completely invisible use the "*" symbol
Response: Here is the updated Python code. Instead of running automated tests, it prompts the user interactively in a loop and masks the password input with * symbols as they type.
To display * for each keystroke without needing external libraries, a helper function get_masked_password() is included that works on both Windows (using msvcrt) and macOS/Linux (using tty/termios).
import re
import sys
import time
from typing import Dict, Tuple
import bcrypt

# Platform-specific imports for masked password input
if sys.platform == "win32":
    import msvcrt
else:
    import termios
    import tty

# In-memory storage for demonstration purposes.
USER_DB: Dict[str, bytes] = {}
LOGIN_ATTEMPTS: Dict[str, Tuple[int, float]] = {}  # {email: (attempts, lockout_until)}

MAX_ATTEMPTS = 5
LOCKOUT_DURATION_SECONDS = 300  # 5 minutes


def get_masked_password(prompt: str = "Password: ") -> str:
    """Read a password from the console while displaying '*' for each character.

    Supports Backspace/Delete and Enter keys across Windows, macOS, and Linux.

    Args:
        prompt (str): The prompt text to display before user input.

    Returns:
        str: The unmasked password string entered by the user.
    """
    sys.stdout.write(prompt)
    sys.stdout.flush()
    password = []

    if sys.platform == "win32":
        while True:
            ch = msvcrt.getwch()
            if ch in ("\r", "\n"):
                sys.stdout.write("\n")
                break
            elif ch == "\x08":  # Backspace
                if password:
                    password.pop()
                    sys.stdout.write("\b \b")
                    sys.stdout.flush()
            elif ch == "\x03":  # Ctrl+C
                raise KeyboardInterrupt
            else:
                password.append(ch)
                sys.stdout.write("*")
                sys.stdout.flush()
    else:
        fd = sys.stdin.fileno()
        old_settings = termios.tcgetattr(fd)
        try:
            tty.setraw(fd)
            while True:
                ch = sys.stdin.read(1)
                if ch in ("\r", "\n"):
                    sys.stdout.write("\n")
                    break
                elif ch in ("\x7f", "\x08"):  # Backspace / Delete
                    if password:
                        password.pop()
                        sys.stdout.write("\b \b")
                        sys.stdout.flush()
                elif ch == "\x03":  # Ctrl+C
                    raise KeyboardInterrupt
                else:
                    password.append(ch)
                    sys.stdout.write("*")
                    sys.stdout.flush()
        finally:
            termios.tcsetattr(fd, termios.TCSADRAIN, old_settings)

    return "".join(password)


def authenticate_user(email: str, password: str, is_registration: bool = False) -> Tuple[bool, str]:
    """Authenticate or register a user while enforcing security constraints.

    Validates email format and password complexity, handles rate limiting
    against brute-force attacks, and hashes passwords using bcrypt.

    Args:
        email (str): The user's email address. Must contain '@', a domain
            name, and end with '.com'.
        password (str): The user's plaintext password. Must be at least 8
            characters long and include at least one uppercase letter,
            one digit, and one special character.
        is_registration (bool, optional): If True, registers the user with
            a newly hashed password. If False, attempts to log in.
            Defaults to False.

    Returns:
        Tuple[bool, str]: A tuple containing:
            - bool: True if authentication/registration succeeded, False otherwise.
            - str: A descriptive message indicating the result or error reason.
    """
    try:
        # 1. Error Handling: Check for empty inputs
        if email is None or password is None or (not email.strip() and not password.strip()):
            raise ValueError("Input cannot be empty. Please provide both email and password.")
        if not email.strip():
            raise ValueError("Email cannot be empty.")
        if not password:
            raise ValueError("Password cannot be empty.")

        # 2. Input Validation: Email format using regex (must contain @, domain, and .com)
        email_clean = email.strip().lower()
        email_pattern = r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.com$"

        if not re.match(email_pattern, email_clean):
            raise ValueError("Invalid email format. Must contain '@', a domain name, and end with '.com'.")

        # 3. Input Validation: Password complexity using if-else block
        if len(password) < 8:
            raise ValueError("Password is too short. Minimum length is 8 characters.")
        elif not re.search(r"[A-Z]", password):
            return False, "Invalid password: Must include at least one uppercase letter."
        elif not re.search(r"\d", password):
            return False, "Invalid password: Must include at least one digit."
        elif not re.search(r"[!@#$%^&*(),.?\":{}|<>_\-\\/\[\];'`~+=]", password):
            return False, "Invalid password: Must include at least one special character."

        # 4. Rate Limiting Check
        current_time = time.time()
        attempts, lockout_until = LOGIN_ATTEMPTS.get(email_clean, (0, 0.0))

        if current_time < lockout_until:
            remaining = int(lockout_until - current_time)
            return (
                False,
                f"Account temporarily blocked due to too many failed attempts. "
                f"Try again in {remaining} seconds."
            )
        elif lockout_until > 0 and current_time >= lockout_until:
            # Reset attempts after lockout period has expired
            attempts = 0
            LOGIN_ATTEMPTS[email_clean] = (0, 0.0)

        # 5. Hashing (Registration) or Verification (Login)
        password_bytes = password.encode("utf-8")

        if is_registration:
            if email_clean in USER_DB:
                return False, "User already exists."
            salt = bcrypt.gensalt(rounds=12)
            hashed_password = bcrypt.hashpw(password_bytes, salt)
            USER_DB[email_clean] = hashed_password
            return True, "User registered successfully."

        # Login flow
        stored_hash = USER_DB.get(email_clean)

        if stored_hash and bcrypt.checkpw(password_bytes, stored_hash):
            LOGIN_ATTEMPTS.pop(email_clean, None)
            return True, "Authentication successful."
        else:
            attempts += 1
            if attempts >= MAX_ATTEMPTS:
                LOGIN_ATTEMPTS[email_clean] = (attempts, current_time + LOCKOUT_DURATION_SECONDS)
                return (
                    False,
                    f"Maximum login attempts ({MAX_ATTEMPTS}) exceeded. "
                    f"You are temporarily blocked for {LOCKOUT_DURATION_SECONDS // 60} minutes."
                )
            else:
                LOGIN_ATTEMPTS[email_clean] = (attempts, 0.0)
                remaining_attempts = MAX_ATTEMPTS - attempts
                return (
                    False,
                    f"Invalid email or password. {remaining_attempts} attempt(s) remaining."
                )

    except ValueError as err:
        return False, str(err)
    except Exception as err:
        return False, f"An unexpected error occurred during authentication: {err}"


def main() -> None:
    """Interactive CLI loop for user registration and login."""
    while True:
        print("\n--- User Authentication ---")
        print("1. Register")
        print("2. Login")
        print("3. Exit")
        choice = input("Select an option (1-3): ").strip()

        if choice == "3":
            print("Exiting...")
            break
        elif choice not in ("1", "2"):
            print("Invalid option. Please enter 1, 2, or 3.")
            continue

        email = input("Enter email: ")
        password = get_masked_password("Enter password: ")

        is_reg = choice == "1"
        success, message = authenticate_user(email, password, is_registration=is_reg)
        status = "SUCCESS" if success else "ERROR"
        print(f"[{status}] {message}")


if __name__ == "__main__":
    main()


Note on Running Masked Input
The get_masked_password() function needs a real terminal (such as Command Prompt, PowerShell, Terminal, or the built-in terminal in VS Code) to intercept individual keystrokes and print *. Some IDE output panels or Jupyter notebooks don't support raw terminal input (termios / msvcrt).

User prompt: remove th register option instead keep a default email and password for the login part
Response: Here is the updated code with the registration option removed and a default user pre-loaded (and hashed with bcrypt using 12 salt rounds) for testing the login flow:
Default Email: user@example.com
Default Password: SecurePass1!
import re
import sys
import time
from typing import Dict, Tuple
import bcrypt

# Platform-specific imports for masked password input
if sys.platform == "win32":
    import msvcrt
else:
    import termios
    import tty

# Pre-populated in-memory database with a default hashed credential
USER_DB: Dict[str, bytes] = {
    "user@example.com": bcrypt.hashpw(
        b"SecurePass1!", bcrypt.gensalt(rounds=12)
    )
}

LOGIN_ATTEMPTS: Dict[str, Tuple[int, float]] = {}  # {email: (attempts, lockout_until)}

MAX_ATTEMPTS = 5
LOCKOUT_DURATION_SECONDS = 300  # 5 minutes


def get_masked_password(prompt: str = "Password: ") -> str:
    """Read a password from the console while displaying '*' for each character.

    Supports Backspace/Delete and Enter keys across Windows, macOS, and Linux.

    Args:
        prompt (str): The prompt text to display before user input.

    Returns:
        str: The unmasked password string entered by the user.
    """
    sys.stdout.write(prompt)
    sys.stdout.flush()
    password = []

    if sys.platform == "win32":
        while True:
            ch = msvcrt.getwch()
            if ch in ("\r", "\n"):
                sys.stdout.write("\n")
                break
            elif ch == "\x08":  # Backspace
                if password:
                    password.pop()
                    sys.stdout.write("\b \b")
                    sys.stdout.flush()
            elif ch == "\x03":  # Ctrl+C
                raise KeyboardInterrupt
            else:
                password.append(ch)
                sys.stdout.write("*")
                sys.stdout.flush()
    else:
        fd = sys.stdin.fileno()
        old_settings = termios.tcgetattr(fd)
        try:
            tty.setraw(fd)
            while True:
                ch = sys.stdin.read(1)
                if ch in ("\r", "\n"):
                    sys.stdout.write("\n")
                    break
                elif ch in ("\x7f", "\x08"):  # Backspace / Delete
                    if password:
                        password.pop()
                        sys.stdout.write("\b \b")
                        sys.stdout.flush()
                elif ch == "\x03":  # Ctrl+C
                    raise KeyboardInterrupt
                else:
                    password.append(ch)
                    sys.stdout.write("*")
                    sys.stdout.flush()
        finally:
            termios.tcsetattr(fd, termios.TCSADRAIN, old_settings)

    return "".join(password)


def authenticate_user(email: str, password: str) -> Tuple[bool, str]:
    """Authenticate a user while enforcing security constraints.

    Validates email format and password complexity, handles rate limiting
    against brute-force attacks, and verifies passwords using bcrypt.

    Args:
        email (str): The user's email address. Must contain '@', a domain
            name, and end with '.com'.
        password (str): The user's plaintext password. Must be at least 8
            characters long and include at least one uppercase letter,
            one digit, and one special character.

    Returns:
        Tuple[bool, str]: A tuple containing:
            - bool: True if authentication succeeded, False otherwise.
            - str: A descriptive message indicating the result or error reason.
    """
    try:
        # 1. Error Handling: Check for empty inputs
        if email is None or password is None or (not email.strip() and not password.strip()):
            raise ValueError("Input cannot be empty. Please provide both email and password.")
        if not email.strip():
            raise ValueError("Email cannot be empty.")
        if not password:
            raise ValueError("Password cannot be empty.")

        # 2. Input Validation: Email format using regex (must contain @, domain, and .com)
        email_clean = email.strip().lower()
        email_pattern = r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.com$"

        if not re.match(email_pattern, email_clean):
            raise ValueError("Invalid email format. Must contain '@', a domain name, and end with '.com'.")

        # 3. Input Validation: Password complexity using if-else block
        if len(password) < 8:
            raise ValueError("Password is too short. Minimum length is 8 characters.")
        elif not re.search(r"[A-Z]", password):
            return False, "Invalid password: Must include at least one uppercase letter."
        elif not re.search(r"\d", password):
            return False, "Invalid password: Must include at least one digit."
        elif not re.search(r"[!@#$%^&*(),.?\":{}|<>_\-\\/\[\];'`~+=]", password):
            return False, "Invalid password: Must include at least one special character."

        # 4. Rate Limiting Check
        current_time = time.time()
        attempts, lockout_until = LOGIN_ATTEMPTS.get(email_clean, (0, 0.0))

        if current_time < lockout_until:
            remaining = int(lockout_until - current_time)
            return (
                False,
                f"Account temporarily blocked due to too many failed attempts. "
                f"Try again in {remaining} seconds."
            )
        elif lockout_until > 0 and current_time >= lockout_until:
            # Reset attempts after lockout period has expired
            attempts = 0
            LOGIN_ATTEMPTS[email_clean] = (0, 0.0)

        # 5. Verify password against stored bcrypt hash
        password_bytes = password.encode("utf-8")
        stored_hash = USER_DB.get(email_clean)

        if stored_hash and bcrypt.checkpw(password_bytes, stored_hash):
            LOGIN_ATTEMPTS.pop(email_clean, None)
            return True, "Authentication successful."
        else:
            attempts += 1
            if attempts >= MAX_ATTEMPTS:
                LOGIN_ATTEMPTS[email_clean] = (attempts, current_time + LOCKOUT_DURATION_SECONDS)
                return (
                    False,
                    f"Maximum login attempts ({MAX_ATTEMPTS}) exceeded. "
                    f"You are temporarily blocked for {LOCKOUT_DURATION_SECONDS // 60} minutes."
                )
            else:
                LOGIN_ATTEMPTS[email_clean] = (attempts, 0.0)
                remaining_attempts = MAX_ATTEMPTS - attempts
                return (
                    False,
                    f"Invalid email or password. {remaining_attempts} attempt(s) remaining."
                )

    except ValueError as err:
        return False, str(err)
    except Exception as err:
        return False, f"An unexpected error occurred during authentication: {err}"


def main() -> None:
    """Interactive CLI loop for user login."""
    print("--- User Login ---")
    print("Default credentials -> Email: user@example.com | Password: SecurePass1!")

    while True:
        print()
        email = input("Enter email (or type 'exit' to quit): ")
        if email.strip().lower() == "exit":
            print("Exiting...")
            break

        password = get_masked_password("Enter password: ")

        success, message = authenticate_user(email, password)
        status = "SUCCESS" if success else "ERROR"
        print(f"[{status}] {message}")

        if success:
            break


if __name__ == "__main__":
    main()


What Changed
Removed is_registration from authenticate_user() and removed the menu prompt from main().
Pre-hashed SecurePass1! with bcrypt.gensalt(rounds=12) directly inside USER_DB under user@example.com.
Exits the loop automatically once a user logs in successfully or types exit at the email prompt.

User prompt: keep the menu simple with login and exit option only make it such that if the login credentials doesnt match the default email and password then all the constraints should be executed accordingly
Response: Here is the updated code with a simple two-option menu (Login and Exit).
Notice the updated authentication flow: it first checks if the credentials match the default user (user@example.com / SecurePass1!) while respecting any active lockout. If they do not match, it executes all input validation, error handling, and rate-limiting constraints accordingly.
import re
import sys
import time
from typing import Dict, Tuple
import bcrypt

# Platform-specific imports for masked password input
if sys.platform == "win32":
    import msvcrt
else:
    import termios
    import tty

# Pre-populated in-memory database with default hashed credential
USER_DB: Dict[str, bytes] = {
    "user@example.com": bcrypt.hashpw(
        b"SecurePass1!", bcrypt.gensalt(rounds=12)
    )
}

LOGIN_ATTEMPTS: Dict[str, Tuple[int, float]] = {}  # {email: (attempts, lockout_until)}

MAX_ATTEMPTS = 5
LOCKOUT_DURATION_SECONDS = 300  # 5 minutes


def get_masked_password(prompt: str = "Password: ") -> str:
    """Read a password from the console while displaying '*' for each character.

    Supports Backspace/Delete and Enter keys across Windows, macOS, and Linux.

    Args:
        prompt (str): The prompt text to display before user input.

    Returns:
        str: The unmasked password string entered by the user.
    """
    sys.stdout.write(prompt)
    sys.stdout.flush()
    password = []

    if sys.platform == "win32":
        while True:
            ch = msvcrt.getwch()
            if ch in ("\r", "\n"):
                sys.stdout.write("\n")
                break
            elif ch == "\x08":  # Backspace
                if password:
                    password.pop()
                    sys.stdout.write("\b \b")
                    sys.stdout.flush()
            elif ch == "\x03":  # Ctrl+C
                raise KeyboardInterrupt
            else:
                password.append(ch)
                sys.stdout.write("*")
                sys.stdout.flush()
    else:
        fd = sys.stdin.fileno()
        old_settings = termios.tcgetattr(fd)
        try:
            tty.setraw(fd)
            while True:
                ch = sys.stdin.read(1)
                if ch in ("\r", "\n"):
                    sys.stdout.write("\n")
                    break
                elif ch in ("\x7f", "\x08"):  # Backspace / Delete
                    if password:
                        password.pop()
                        sys.stdout.write("\b \b")
                        sys.stdout.flush()
                elif ch == "\x03":  # Ctrl+C
                    raise KeyboardInterrupt
                else:
                    password.append(ch)
                    sys.stdout.write("*")
                    sys.stdout.flush()
        finally:
            termios.tcsetattr(fd, termios.TCSADRAIN, old_settings)

    return "".join(password)


def authenticate_user(email: str, password: str) -> Tuple[bool, str]:
    """Authenticate a user while enforcing security constraints.

    Checks if the email is currently rate-limited. If credentials match the
    default hashed user, logs the user in. Otherwise, enforces empty-input
    checks, regex email validation, password complexity rules, and rate limiting.

    Args:
        email (str): The user's email address. Must contain '@', a domain
            name, and end with '.com'.
        password (str): The user's plaintext password. Must be at least 8
            characters long and include at least one uppercase letter,
            one digit, and one special character.

    Returns:
        Tuple[bool, str]: A tuple containing:
            - bool: True if authentication succeeded, False otherwise.
            - str: A descriptive message indicating the result or error reason.
    """
    try:
        current_time = time.time()
        email_key = email.strip().lower() if email and email.strip() else "__empty__"

        # 1. Rate Limiting Check (runs before credential verification)
        attempts, lockout_until = LOGIN_ATTEMPTS.get(email_key, (0, 0.0))

        if current_time < lockout_until:
            remaining = int(lockout_until - current_time)
            return (
                False,
                f"Account temporarily blocked due to too many failed attempts. "
                f"Try again in {remaining} seconds."
            )
        elif lockout_until > 0 and current_time >= lockout_until:
            attempts = 0
            LOGIN_ATTEMPTS[email_key] = (0, 0.0)

        # 2. Check if credentials match the default user
        stored_hash = USER_DB.get(email_key)
        if stored_hash and password and bcrypt.checkpw(password.encode("utf-8"), stored_hash):
            LOGIN_ATTEMPTS.pop(email_key, None)
            return True, "Authentication successful."

        # --- Credentials did NOT match: Execute all constraints below ---

        # 3. Error Handling: Empty inputs
        if email is None or password is None or (not email.strip() and not password.strip()):
            raise ValueError("Input cannot be empty. Please provide both email and password.")
        if not email.strip():
            raise ValueError("Email cannot be empty.")
        if not password:
            raise ValueError("Password cannot be empty.")

        # 4. Input Validation: Email format using regex (must contain @, domain, and .com)
        email_pattern = r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.com$"
        if not re.match(email_pattern, email_key):
            raise ValueError("Invalid email format. Must contain '@', a domain name, and end with '.com'.")

        # 5. Input Validation: Password complexity using if-else block
        if len(password) < 8:
            raise ValueError("Password is too short. Minimum length is 8 characters.")
        elif not re.search(r"[A-Z]", password):
            return False, "Invalid password: Must include at least one uppercase letter."
        elif not re.search(r"\d", password):
            return False, "Invalid password: Must include at least one digit."
        elif not re.search(r"[!@#$%^&*(),.?\":{}|<>_\-\\/\[\];'`~+=]", password):
            return False, "Invalid password: Must include at least one special character."

        # 6. Rate Limiting: Track failed login attempt for valid-format wrong credentials
        attempts += 1
        if attempts >= MAX_ATTEMPTS:
            LOGIN_ATTEMPTS[email_key] = (attempts, current_time + LOCKOUT_DURATION_SECONDS)
            return (
                False,
                f"Maximum login attempts ({MAX_ATTEMPTS}) exceeded. "
                f"You are temporarily blocked for {LOCKOUT_DURATION_SECONDS // 60} minutes."
            )
        else:
            LOGIN_ATTEMPTS[email_key] = (attempts, 0.0)
            remaining_attempts = MAX_ATTEMPTS - attempts
            return (
                False,
                f"Invalid email or password. {remaining_attempts} attempt(s) remaining."
            )

    except ValueError as err:
        return False, str(err)
    except Exception as err:
        return False, f"An unexpected error occurred during authentication: {err}"


def main() -> None:
    """Interactive CLI menu with Login and Exit options."""
    while True:
        print("\n--- Menu ---")
        print("1. Login")
        print("2. Exit")
        choice = input("Select an option (1-2): ").strip()

        if choice == "2":
            print("Exiting...")
            break
        elif choice != "1":
            print("Invalid option. Please enter 1 or 2.")
            continue

        email = input("Enter email: ")
        password = get_masked_password("Enter password: ")

        success, message = authenticate_user(email, password)
        status = "SUCCESS" if success else "ERROR"
        print(f"[{status}] {message}")


if __name__ == "__main__":
    main()


Summary of Changes
Simple Menu: Only displays 1. Login and 2. Exit.
Match-First Flow: Checks if the entered email and password match the default bcrypt-hashed credentials first (after checking for an active lockout).
Constraint Enforcement on Mismatch: If they don't match, it runs the empty-input checks, regex email validation, if-else password complexity checks, and increments the failed-attempt counter toward the 5-attempt lockout.

User prompt: the function should run continuously unless the user chooses to exit ensure that the email field if given wrong input should give the appropriate message and prompt the user to enter the email again
Response: Here is the updated code. It keeps the program running continuously until the user chooses Exit, and adds a dedicated loop for the email field so that any empty or invalid email immediately displays the appropriate error message and re-prompts the user before asking for a password.
import re
import sys
import time
from typing import Dict, Tuple
import bcrypt

# Platform-specific imports for masked password input
if sys.platform == "win32":
    import msvcrt
else:
    import termios
    import tty

# Pre-populated in-memory database with default hashed credential
USER_DB: Dict[str, bytes] = {
    "user@example.com": bcrypt.hashpw(
        b"SecurePass1!", bcrypt.gensalt(rounds=12)
    )
}

LOGIN_ATTEMPTS: Dict[str, Tuple[int, float]] = {}  # {email: (attempts, lockout_until)}

MAX_ATTEMPTS = 5
LOCKOUT_DURATION_SECONDS = 300  # 5 minutes
EMAIL_PATTERN = r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.com$"


def get_masked_password(prompt: str = "Password: ") -> str:
    """Read a password from the console while displaying '*' for each character.

    Supports Backspace/Delete and Enter keys across Windows, macOS, and Linux.

    Args:
        prompt (str): The prompt text to display before user input.

    Returns:
        str: The unmasked password string entered by the user.
    """
    sys.stdout.write(prompt)
    sys.stdout.flush()
    password = []

    if sys.platform == "win32":
        while True:
            ch = msvcrt.getwch()
            if ch in ("\r", "\n"):
                sys.stdout.write("\n")
                break
            elif ch == "\x08":  # Backspace
                if password:
                    password.pop()
                    sys.stdout.write("\b \b")
                    sys.stdout.flush()
            elif ch == "\x03":  # Ctrl+C
                raise KeyboardInterrupt
            else:
                password.append(ch)
                sys.stdout.write("*")
                sys.stdout.flush()
    else:
        fd = sys.stdin.fileno()
        old_settings = termios.tcgetattr(fd)
        try:
            tty.setraw(fd)
            while True:
                ch = sys.stdin.read(1)
                if ch in ("\r", "\n"):
                    sys.stdout.write("\n")
                    break
                elif ch in ("\x7f", "\x08"):  # Backspace / Delete
                    if password:
                        password.pop()
                        sys.stdout.write("\b \b")
                        sys.stdout.flush()
                elif ch == "\x03":  # Ctrl+C
                    raise KeyboardInterrupt
                else:
                    password.append(ch)
                    sys.stdout.write("*")
                    sys.stdout.flush()
        finally:
            termios.tcsetattr(fd, termios.TCSADRAIN, old_settings)

    return "".join(password)


def validate_email_input(email: str) -> Tuple[bool, str]:
    """Validate email format before proceeding to the password prompt.

    Args:
        email (str): The email string entered by the user.

    Returns:
        Tuple[bool, str]: (True, cleaned_email) if valid, or (False, error_message).
    """
    try:
        if email is None or not email.strip():
            raise ValueError("Email cannot be empty. Please enter a valid email address.")

        email_clean = email.strip().lower()
        if not re.match(EMAIL_PATTERN, email_clean):
            raise ValueError(
                "Invalid email format. Must contain '@', a domain name, and end with '.com'."
            )
        return True, email_clean
    except ValueError as err:
        return False, str(err)


def authenticate_user(email: str, password: str) -> Tuple[bool, str]:
    """Authenticate a user while enforcing security constraints.

    Checks if the email is currently rate-limited. If credentials match the
    default hashed user, logs the user in. Otherwise, enforces empty-input
    checks, regex email validation, password complexity rules, and rate limiting.

    Args:
        email (str): The user's email address. Must contain '@', a domain
            name, and end with '.com'.
        password (str): The user's plaintext password. Must be at least 8
            characters long and include at least one uppercase letter,
            one digit, and one special character.

    Returns:
        Tuple[bool, str]: A tuple containing:
            - bool: True if authentication succeeded, False otherwise.
            - str: A descriptive message indicating the result or error reason.
    """
    try:
        current_time = time.time()
        email_key = email.strip().lower() if email and email.strip() else "__empty__"

        # 1. Rate Limiting Check (runs before credential verification)
        attempts, lockout_until = LOGIN_ATTEMPTS.get(email_key, (0, 0.0))

        if current_time < lockout_until:
            remaining = int(lockout_until - current_time)
            return (
                False,
                f"Account temporarily blocked due to too many failed attempts. "
                f"Try again in {remaining} seconds."
            )
        elif lockout_until > 0 and current_time >= lockout_until:
            attempts = 0
            LOGIN_ATTEMPTS[email_key] = (0, 0.0)

        # 2. Check if credentials match the default user
        stored_hash = USER_DB.get(email_key)
        if stored_hash and password and bcrypt.checkpw(password.encode("utf-8"), stored_hash):
            LOGIN_ATTEMPTS.pop(email_key, None)
            return True, "Authentication successful."

        # --- Credentials did NOT match: Execute all constraints below ---

        # 3. Error Handling: Empty inputs
        if email is None or password is None or (not email.strip() and not password.strip()):
            raise ValueError("Input cannot be empty. Please provide both email and password.")
        if not email.strip():
            raise ValueError("Email cannot be empty.")
        if not password:
            raise ValueError("Password cannot be empty.")

        # 4. Input Validation: Email format using regex (must contain @, domain, and .com)
        if not re.match(EMAIL_PATTERN, email_key):
            raise ValueError(
                "Invalid email format. Must contain '@', a domain name, and end with '.com'."
            )

        # 5. Input Validation: Password complexity using if-else block
        if len(password) < 8:
            raise ValueError("Password is too short. Minimum length is 8 characters.")
        elif not re.search(r"[A-Z]", password):
            return False, "Invalid password: Must include at least one uppercase letter."
        elif not re.search(r"\d", password):
            return False, "Invalid password: Must include at least one digit."
        elif not re.search(r"[!@#$%^&*(),.?\":{}|<>_\-\\/\[\];'`~+=]", password):
            return False, "Invalid password: Must include at least one special character."

        # 6. Rate Limiting: Track failed login attempt for valid-format wrong credentials
        attempts += 1
        if attempts >= MAX_ATTEMPTS:
            LOGIN_ATTEMPTS[email_key] = (attempts, current_time + LOCKOUT_DURATION_SECONDS)
            return (
                False,
                f"Maximum login attempts ({MAX_ATTEMPTS}) exceeded. "
                f"You are temporarily blocked for {LOCKOUT_DURATION_SECONDS // 60} minutes."
            )
        else:
            LOGIN_ATTEMPTS[email_key] = (attempts, 0.0)
            remaining_attempts = MAX_ATTEMPTS - attempts
            return (
                False,
                f"Invalid email or password. {remaining_attempts} attempt(s) remaining."
            )

    except ValueError as err:
        return False, str(err)
    except Exception as err:
        return False, f"An unexpected error occurred during authentication: {err}"


def main() -> None:
    """Interactive CLI menu that runs continuously until the user exits."""
    while True:
        print("\n--- Menu ---")
        print("1. Login")
        print("2. Exit")
        choice = input("Select an option (1-2): ").strip()

        if choice == "2":
            print("Exiting...")
            break
        elif choice != "1":
            print("Invalid option. Please enter 1 or 2.")
            continue

        # Re-prompt continuously until a valid email format is entered
        while True:
            email_input = input("Enter email: ")
            is_valid, result = validate_email_input(email_input)
            if is_valid:
                email = result
                break
            print(f"[ERROR] {result}")

        password = get_masked_password("Enter password: ")

        success, message = authenticate_user(email, password)
        status = "SUCCESS" if success else "ERROR"
        print(f"[{status}] {message}")


if __name__ == "__main__":
    main()


What Changed
Email Re-Prompt Loop: Added validate_email_input() and a while True loop in main() so that if the user enters an empty or incorrectly formatted email, it immediately prints the error message and asks for the email again without moving on to the password prompt.
Continuous Execution: The outer menu loop continues running after both successful and failed login attempts, only stopping when the user selects option 2. Exit.

User prompt: is the default email and password given?
Response: Yes, the default email and password are built into USER_DB at the top of the script:
Email: user@example.com
Password: SecurePass1!
In the code, it looks like this:
USER_DB: Dict[str, bytes] = {
    "user@example.com": bcrypt.hashpw(
        b"SecurePass1!", bcrypt.gensalt(rounds=12)
    )
}


You can change those values to whatever default credentials you want, as long as the email ends in .com and the password meets the complexity rules.

User prompt: make sure that the attempt count is shown, if the user exhausts all the attempts to log in lock the user out temporarily for around 15 mins
Response: Here is the updated code. The lockout duration has been changed to 15 minutes (900 seconds), and the error message now explicitly displays both the current attempt count (e.g., Attempt 2 of 5) and the remaining attempts on every failed login.
import re
import sys
import time
from typing import Dict, Tuple
import bcrypt

# Platform-specific imports for masked password input
if sys.platform == "win32":
    import msvcrt
else:
    import termios
    import tty

# Pre-populated in-memory database with default hashed credential
USER_DB: Dict[str, bytes] = {
    "user@example.com": bcrypt.hashpw(
        b"SecurePass1!", bcrypt.gensalt(rounds=12)
    )
}

LOGIN_ATTEMPTS: Dict[str, Tuple[int, float]] = {}  # {email: (attempts, lockout_until)}

MAX_ATTEMPTS = 5
LOCKOUT_DURATION_SECONDS = 900  # 15 minutes
EMAIL_PATTERN = r"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.com$"


def get_masked_password(prompt: str = "Password: ") -> str:
    """Read a password from the console while displaying '*' for each character.

    Supports Backspace/Delete and Enter keys across Windows, macOS, and Linux.

    Args:
        prompt (str): The prompt text to display before user input.

    Returns:
        str: The unmasked password string entered by the user.
    """
    sys.stdout.write(prompt)
    sys.stdout.flush()
    password = []

    if sys.platform == "win32":
        while True:
            ch = msvcrt.getwch()
            if ch in ("\r", "\n"):
                sys.stdout.write("\n")
                break
            elif ch == "\x08":  # Backspace
                if password:
                    password.pop()
                    sys.stdout.write("\b \b")
                    sys.stdout.flush()
            elif ch == "\x03":  # Ctrl+C
                raise KeyboardInterrupt
            else:
                password.append(ch)
                sys.stdout.write("*")
                sys.stdout.flush()
    else:
        fd = sys.stdin.fileno()
        old_settings = termios.tcgetattr(fd)
        try:
            tty.setraw(fd)
            while True:
                ch = sys.stdin.read(1)
                if ch in ("\r", "\n"):
                    sys.stdout.write("\n")
                    break
                elif ch in ("\x7f", "\x08"):  # Backspace / Delete
                    if password:
                        password.pop()
                        sys.stdout.write("\b \b")
                        sys.stdout.flush()
                elif ch == "\x03":  # Ctrl+C
                    raise KeyboardInterrupt
                else:
                    password.append(ch)
                    sys.stdout.write("*")
                    sys.stdout.flush()
        finally:
            termios.tcsetattr(fd, termios.TCSADRAIN, old_settings)

    return "".join(password)


def validate_email_input(email: str) -> Tuple[bool, str]:
    """Validate email format before proceeding to the password prompt.

    Args:
        email (str): The email string entered by the user.

    Returns:
        Tuple[bool, str]: (True, cleaned_email) if valid, or (False, error_message).
    """
    try:
        if email is None or not email.strip():
            raise ValueError("Email cannot be empty. Please enter a valid email address.")

        email_clean = email.strip().lower()
        if not re.match(EMAIL_PATTERN, email_clean):
            raise ValueError(
                "Invalid email format. Must contain '@', a domain name, and end with '.com'."
            )
        return True, email_clean
    except ValueError as err:
        return False, str(err)


def authenticate_user(email: str, password: str) -> Tuple[bool, str]:
    """Authenticate a user while enforcing security constraints.

    Checks if the email is currently rate-limited. If credentials match the
    default hashed user, logs the user in. Otherwise, enforces empty-input
    checks, regex email validation, password complexity rules, and tracks
    attempts with a 15-minute lockout after 5 failed attempts.

    Args:
        email (str): The user's email address. Must contain '@', a domain
            name, and end with '.com'.
        password (str): The user's plaintext password. Must be at least 8
            characters long and include at least one uppercase letter,
            one digit, and one special character.

    Returns:
        Tuple[bool, str]: A tuple containing:
            - bool: True if authentication succeeded, False otherwise.
            - str: A descriptive message indicating the result or error reason.
    """
    try:
        current_time = time.time()
        email_key = email.strip().lower() if email and email.strip() else "__empty__"

        # 1. Rate Limiting Check (runs before credential verification)
        attempts, lockout_until = LOGIN_ATTEMPTS.get(email_key, (0, 0.0))

        if current_time < lockout_until:
            remaining_sec = int(lockout_until - current_time)
            minutes, seconds = divmod(remaining_sec, 60)
            return (
                False,
                f"Account temporarily blocked (Attempt {MAX_ATTEMPTS} of {MAX_ATTEMPTS} reached). "
                f"Try again in {minutes}m {seconds}s."
            )
        elif lockout_until > 0 and current_time >= lockout_until:
            # Reset attempts after the 15-minute lockout expires
            attempts = 0
            LOGIN_ATTEMPTS[email_key] = (0, 0.0)

        # 2. Check if credentials match the default user
        stored_hash = USER_DB.get(email_key)
        if stored_hash and password and bcrypt.checkpw(password.encode("utf-8"), stored_hash):
            LOGIN_ATTEMPTS.pop(email_key, None)
            return True, "Authentication successful."

        # --- Credentials did NOT match: Execute all constraints below ---

        # 3. Error Handling: Empty inputs
        if email is None or password is None or (not email.strip() and not password.strip()):
            raise ValueError("Input cannot be empty. Please provide both email and password.")
        if not email.strip():
            raise ValueError("Email cannot be empty.")
        if not password:
            raise ValueError("Password cannot be empty.")

        # 4. Input Validation: Email format using regex (must contain @, domain, and .com)
        if not re.match(EMAIL_PATTERN, email_key):
            raise ValueError(
                "Invalid email format. Must contain '@', a domain name, and end with '.com'."
            )

        # 5. Input Validation: Password complexity using if-else block
        if len(password) < 8:
            raise ValueError("Password is too short. Minimum length is 8 characters.")
        elif not re.search(r"[A-Z]", password):
            return False, "Invalid password: Must include at least one uppercase letter."
        elif not re.search(r"\d", password):
            return False, "Invalid password: Must include at least one digit."
        elif not re.search(r"[!@#$%^&*(),.?\":{}|<>_\-\\/\[\];'`~+=]", password):
            return False, "Invalid password: Must include at least one special character."

        # 6. Rate Limiting: Increment and display attempt count
        attempts += 1
        if attempts >= MAX_ATTEMPTS:
            LOGIN_ATTEMPTS[email_key] = (attempts, current_time + LOCKOUT_DURATION_SECONDS)
            return (
                False,
                f"Attempt {attempts} of {MAX_ATTEMPTS} failed. Maximum login attempts exceeded! "
                f"You are temporarily blocked for {LOCKOUT_DURATION_SECONDS // 60} minutes."
            )
        else:
            LOGIN_ATTEMPTS[email_key] = (attempts, 0.0)
            remaining_attempts = MAX_ATTEMPTS - attempts
            return (
                False,
                f"Invalid email or password. Attempt {attempts} of {MAX_ATTEMPTS} "
                f"({remaining_attempts} attempt(s) remaining)."
            )

    except ValueError as err:
        return False, str(err)
    except Exception as err:
        return False, f"An unexpected error occurred during authentication: {err}"


def main() -> None:
    """Interactive CLI menu that runs continuously until the user exits."""
    while True:
        print("\n--- Menu ---")
        print("1. Login")
        print("2. Exit")
        choice = input("Select an option (1-2): ").strip()

        if choice == "2":
            print("Exiting...")
            break
        elif choice != "1":
            print("Invalid option. Please enter 1 or 2.")
            continue

        # Re-prompt continuously until a valid email format is entered
        while True:
            email_input = input("Enter email: ")
            is_valid, result = validate_email_input(email_input)
            if is_valid:
                email = result
                break
            print(f"[ERROR] {result}")

        password = get_masked_password("Enter password: ")

        success, message = authenticate_user(email, password)
        status = "SUCCESS" if success else "ERROR"
        print(f"[{status}] {message}")


if __name__ == "__main__":
    main()


What Changed
15-Minute Lockout: Updated LOCKOUT_DURATION_SECONDS from 300 (5 minutes) to 900 (15 minutes).
Readable Countdown: Formatted the remaining lockout time as Xm Ys (e.g., 14m 52s) instead of raw seconds.
Explicit Attempt Count: Failed login messages now show Attempt X of 5 (Y attempt(s) remaining).

