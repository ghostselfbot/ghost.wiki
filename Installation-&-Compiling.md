If you're using a Windows machine or an M chip Mac then you can use the pre-built binaries available on release. This guide is for how to run and compile Ghost from source code. Ghost requires Python 3.10+ installed!

## Running from source

### 1. Clone the repository
Open your terminal or command prompt and run:

```bash
git clone https://github.com/ghostselfbot/ghost
cd ghost
```

### 2. Set-up a Python virtual environment
Creating a virtual environment ensures Ghost runs in its own isolated Python environment.  

**Windows**
```bash
py -m venv .venv
.venv\Scripts\activate
```
**Linux & macOS**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

> [!NOTE]
> If `python`, `python3` or `py` isn't recognized, make sure Python 3.10+ is installed and added to your system PATH.

### 3. Install required dependencies 
After activating your virtual environment, install the required packages:
```bash
pip install -r requirements.txt
```

### 4. Run Ghost!
Now you're ready to launch Ghost:
```bash
python3 ghost.py
```
Or on Windows:
```bash
py ghost.py
```

## Compiling from source
Before compiling Ghost you **must** have already set-up ghost to be run from source so follow the steps above. You will also require pyinstaller which is part of `requirements.txt`. Once you're ready, follow the steps below on how to compile Ghost!

### 1. Activate your virtual environment
You will need to work inside your virtual environment to insure pyinstaller uses the correctly libraries.  

**Windows**
```bash
.venv\Scripts\activate
```
**Linux & macOS**
```bash
source .venv/bin/activate
```

### 2. Run the compile script
Ghost comes with a compile script for easy compilation using pyinstaller. This script works on Windows, Linux and macOS!
```bash
python3 compile.py
```
Or on Windows:
```bash
py compile.py
```

### 3. Run your compiled binary!
Your compiled binary will now be in the `dist/` folder and is ready to run! If you experience issues with the compiled version, run it through a terminal so you can see the debugging messages! 