> [!WARNING]
> Ghost **does not** officially support Android. Please do not expect every feature to work or for patches to be made specifically to fix Android related bugs and support to be given. The following guide will show you how to get Ghost running through Termux from source code. This method of running Ghost is not entirely reliable and you will encounter bugs and commands not working.


## Setup
1. Update all packages
```
pkg up
``` 

2. Install required packages
```
pkg install python-psutil python-tkinter libjpeg-turbo
```

3. Clone Ghost's repo then cd into the new dir
```
git clone https://github.com/ghostselfbot/ghost
```

```
cd ghost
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