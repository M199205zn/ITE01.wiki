### **How to Install Python on Windows** 🖥️

Installing Python on Windows is simple and requires just a few steps. Follow this guide to set up Python on your system.

---

### **Step 1: Download Python**
1. Open your web browser and go to the official Python website:  
   👉 [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)
2. Click the **"Download Python"** button (it will automatically select the latest stable version for Windows).
3. Wait for the `.exe` file to download.

---

### **Step 2: Run the Installer**
1. Locate the downloaded `.exe` file (e.g., `python-3.x.x.exe`) and **double-click** to open it.
2. In the installation window:
   - ✅ **Check the box** **"Add Python to PATH"** (VERY IMPORTANT).
   - Click **"Customize installation"** if you want to choose the installation directory (optional).
   - Otherwise, click **"Install Now"** to install with default settings.

---

### **Step 3: Verify Installation**
After installation, check if Python is correctly installed by following these steps:

1. Open **Command Prompt (CMD)** by pressing `Win + R`, typing `cmd`, and pressing `Enter`.
2. Type the following command:
   ```sh
   python --version
   ```
   or
   ```sh
   python -V
   ```
   **Expected Output:**
   ```
   Python 3.x.x
   ```

---

### **Step 4: Verify Pip (Python Package Manager)**
Pip (used for installing Python packages) is included by default in Python 3.x.

To check if **pip** is installed, type:
```sh
pip --version
```
**Expected Output:**
```
pip x.x.x from C:\Python\Lib\site-packages\pip (python 3.x)
```

If `pip` is missing, install it using:
```sh
python -m ensurepip --default-pip
```

---

### **Step 5: Running Python**
1. Open **Command Prompt** and type:
   ```sh
   python
   ```
   This opens the Python **interactive shell (REPL)** where you can run Python commands.

2. You can also run Python scripts by creating a `.py` file and executing:
   ```sh
   python filename.py
   ```

---

### **Step 6: Set Environment Variables (If Needed)**
If you didn't check **"Add Python to PATH"**, you may need to manually add Python to the system PATH.

1. Search for **"Environment Variables"** in the Start Menu and open it.
2. Under **System Properties**, go to the **Advanced** tab → Click **Environment Variables**.
3. Find **Path** under **System Variables**, select it, and click **Edit**.
4. Click **New** and add the Python installation path:
   ```
   C:\Python3x\
   C:\Python3x\Scripts\
   ```
5. Click **OK** to save the changes.
6. Restart your computer and check the installation again using `python --version`.

---

### **Conclusion**
Now you have Python installed on Windows! 🎉 You can start coding using the **Python interpreter, IDLE, or an IDE like VS Code or PyCharm**.
