> [!WARNING]
> Ghost **does not** officially support Android. Please do not expect every feature to work or for patches to be made specifically to fix Android related bugs. The following guide will show you how to get Ghost running through Termux from source code.


## Setup
1. Update all packages
```
pkg up
``` 

2. Install required packages to fix `psutil` and `Pillow`
```
pkg install python-psutil libjpeg-turbo
```

3. Clone Ghost's repo
```
git clone https://github.com/ghostselfbot/ghost
```

4. Remove `psutil` from `requirements.txt`
```
sed -i '8d' requirements.txt
```

5. Install all requirements
```
pip install -r requirements.txt
```

6. Run Ghost in headless mode
```
python3 ghost.py --headless
```

## Known Bugs
- Image embeds do not work so you can only use embed mode or codeblock mode. Change them with `[prefix]embedmode` or `[prefix]textmode`.
- Specs command doesn't work as requires root, if you are rooted try running Ghost in `su`.