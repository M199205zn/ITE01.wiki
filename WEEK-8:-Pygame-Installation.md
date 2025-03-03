To install **Pygame** on Windows, follow these steps:

### **Step 1: Install Python (if not installed)**
1. Download Python from the official website: [https://www.python.org/downloads/](https://www.python.org/downloads/)
2. Run the installer and **check the box** that says **"Add Python to PATH"** before clicking **Install Now**.
3. After installation, verify Python is installed by opening **Command Prompt (CMD)** and running:
   ```
   python --version
   ```
   If Python is installed, it will display the version number.

### **Step 2: Upgrade `pip` (Recommended)**
Before installing Pygame, it's best to update `pip` (Python's package manager). Open **CMD** and run:
   ```
   python -m pip install --upgrade pip
   ```

### **Step 3: Install Pygame**
1. Open **Command Prompt** and type:
   ```
   pip install pygame
   ```
2. Press **Enter** and wait for the installation to complete.

### **Step 4: Verify Pygame Installation**
1. Open **Command Prompt** and type:
   ```
   python
   ```
   This will open the Python interactive shell.
2. Type:
   ```python
   import pygame
   print(pygame.__version__)
   ```
3. If Pygame is installed correctly, it will display the version number (e.g., `2.5.0`).

### **Step 5: Run a Pygame Test Program (Optional)**
To check if Pygame is working properly, create a simple program:
1. Open a text editor (Notepad, VS Code, or PyCharm).
2. Copy and paste this code:
   ```python
   import pygame
   pygame.init()

   screen = pygame.display.set_mode((500, 400))
   pygame.display.set_caption("Pygame Test")

   running = True
   while running:
       for event in pygame.event.get():
           if event.type == pygame.QUIT:
               running = False

   pygame.quit()
   ```
3. Save it as **test.py** and run it using:
   ```
   python test.py
   ```
4. A blank Pygame window should appear. Close it to exit.

### **Troubleshooting**
- If installation fails, try:
  ```
  python -m pip install pygame --user
  ```
- If `pip` is not recognized, reinstall Python and ensure **"Add Python to PATH"** is checked.

