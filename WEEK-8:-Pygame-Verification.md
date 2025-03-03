You can check if **Pygame** is installed on Windows using the following methods:

### **Method 1: Using Command Prompt (CMD) or PowerShell**
1. Open **Command Prompt** or **PowerShell**.
2. Type the following command and press **Enter**:
   ```
   python -m pygame --version
   ```
   - If Pygame is installed, it will display the version number.
   - If it's not installed, you'll see an error message.

### **Method 2: Using Python Interpreter**
1. Open **Command Prompt** or **PowerShell**.
2. Run the Python interpreter by typing:
   ```
   python
   ```
3. Inside the Python shell, type:
   ```python
   import pygame
   print(pygame.__version__)
   ```
   - If Pygame is installed, it will print the version.
   - If you get an `ImportError`, Pygame is not installed.

### **Method 3: Using `pip list`**
You can also check the list of installed packages:
1. Open **Command Prompt** or **PowerShell**.
2. Run:
   ```
   pip list | findstr pygame
   ```
   or
   ```
   pip show pygame
   ```
   - If Pygame is installed, you will see its details.
   - If it's not installed, no output will appear.
