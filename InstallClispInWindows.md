# CLISP Docker Setup Guide (Windows)

## 1. Install Docker

**Install:**
- 👉 [Docker Desktop](https://www.docker.com/products/docker-desktop)

**After installation:**
- Open Docker Desktop
- Wait until status shows: **Running**

**Update WSL (if prompted):**
If Docker asks to update WSL, run this command in PowerShell or CMD:

```bash
wsl --update
```
Then restart your computer if required.

**Verify:**
```bash
docker --version
```

## 2. Pull CLISP Docker Image

Run this command:

```bash
docker pull clfoundation/clisp:latest
```

✔ This downloads CLISP environment inside Docker

## 3. Create Working Folder

Create a folder for your Lisp files:

```bash
mkdir C:\Users\username\Desktop\lisp-project
cd C:\Users\username\Desktop\lisp-project
```

## 4. Create Hello World File

**Create file:** `hello.lisp`

**Add code:**

```lisp
(format t "Hello World~%")
```

## 5. Run CLISP using Docker (Manual method)

```bash
docker run -it --rm -v "%cd%":/usr/src/app -w /usr/src/app clfoundation/clisp clisp hello.lisp

```

**Output:**
```
Hello World
```

## 6. (IMPORTANT) Make it EASY like `clisp hello.lisp`

We create a shortcut command.

### Step 6.1: Create tools folder

```bash
mkdir C:\tools
```

### Step 6.2: Create `clisp.bat`

**File location:** `C:\tools\clisp.bat`

**Content:**

```batch
@echo off
docker run -it --rm -v "%cd%":/usr/src/app -w /usr/src/app clfoundation/clisp clisp %*
```

### Step 6.3: Add to PATH

Add this to **Environment Variables:**
- `C:\tools`

### Step 6.4: Restart terminal

Close CMD and reopen.

## 7. Final Usage (Like Python/Node)

Now you can run:

```bash
cd C:\Users\username\Desktop\lisp-project
clisp hello.lisp
```

✔ No Docker commands needed anymore

## 🧠 How it works (simple explanation)

```
clisp hello.lisp
   ↓
Windows finds clisp.bat (via PATH)
   ↓
BAT file runs Docker
   ↓
Docker mounts current folder (%cd%)
   ↓
CLISP executes hello.lisp
   ↓
Output printed
```

## 🎯 Final Result

You achieved:

✔ CLISP installed via Docker
✔ Clean isolated environment
✔ No DLL / Windows errors
✔ Simple command like real programming languages
✔ Portable setup (works anywhere folder-wise)

## 🚀 One-line execution model

After setup:

```bash
clisp hello.lisp
```

© Md Shakib

