# To compile & edit on windows:

- download [mingw](https://sourceforge.net/projects/mingw/files/latest/download?source=files)
- run the downloaded file

# Mingw installation manager:

Check off the following:
- mingw-developer-toolkit
- mingw32-base
- mingw32-gcc-g++
- msys-base

Click the following:
- Installation -> Apply Changes
- Apply

Now this may take a while....

When it says "All changes were applied successfully", click "Close"

X out the window

# Step 2:

Add `C:\MinGw\bin` to your path
- Open CMD
- Type:
```
setx path "C:\MinGw\bin;C:\MinGW\msys\1.0\bin"
```
- Press enter

# Step 3

- download [git](https://git-scm.com/download/win)
- run the installer and don't change any of the settings

# Get Atom Text Editor
- [Download](https://atom-installer.github.com/v1.11.2/AtomSetup.exe?s=1476745791&ext=.exe)
- Run Setup

# Almost Done
- Open "Git Bash" from the application menu
- Type the following commands:
```
mingw-get install msys-wget
```
```
mingw-get install msys-unzip
```
```
mingw-get install msys-zlib
```
```
mingw-get install mingw32-libz
```

# You're Done!

You can now use "Git Bash" accessible through the applications menu.  Now follow instructions in the `README.md`