### Table of Contents
- [Enable File Extensions in Windows Explorer](#Enable-File-Extensions-In-Windows-Explorer)
- [Launching PowerShell at a Certain Directory](#Launching-PowerShell-at-a-Certain-Directory)
- [Python Installation](#Python-Installation)
- [Testing if Python is Properly Installed](#Testing-if-Python-is-Properly-Installed)
- [Zip/7z Archives](#Zip/7z-Archives)


## Enable file extensions in Windows Explorer
You can learn the type of a file, and consequently how to use it, by reading its file name extension. Enable it in the "View" tab of Windows Explorer and by ticking "File Name Extensions" in the "Show/Hide" section like so:

[[/images/guides/Running-Python-Scripts/FileExtensions.png]]

If you use Windows 11, type this in google :^) 
```
Show file extensions Windows 11
```


## Launching PowerShell at a Certain Directory
PowerShell runs whatever you throw at it at its **Current Working Directory** (CWD), so you'll want this CWD be the same directory that has directly inside it your Python script, or whatever that is you want to run.

[[/images/guides/Running-Python-Scripts/CurrentWorkingDirectory.png]]

You can easily launch PowerShell with a certain CWD by navigating to that directory in the File Explorer and typing "PowerShell" in the address bar.

https://github.com/Petrascyll/hsr-scripts/assets/124032137/eab08db7-d35a-4f75-ad0e-ac8613c17b1a

## Python Installation
To run Python scripts, you have to have **at least version 3.6** of Python installed. If you don't, download the latest Python version from https://www.python.org/downloads/ and run the installer. **Make sure you tick the "Add python.exe to PATH" checkbox.**

[[/images/guides/Running-Python-Scripts/PythonInstall.png]]

## Testing if Python is Properly Installed
Your Python installation must be at least version `3.6`, and the name you'll use in PowerShell to use Python will be either `py`, `python`, or `python3`. To learn what it is, launch PowerShell and try running all those commands.
```powershell
py --version
```
```powershell
python --version
```
```powershell
python3 --version
```
The command that displays the version number of your Python installation instead of an error has the name you're looking for. For example, my Python installation is available via PowerShell under the `python` name, and it is of version `3.10.1`:

https://github.com/Petrascyll/hsr-scripts/assets/124032137/4a8103bf-9eae-490c-b45f-f8dc42448367

If none of the commands work, then refer to [Python Installation](#Python-Installation) to (re)install Python.

## Zip/7z Archives
Zip and 7z files are basically compressed folders (archives), so to access and interact with what's inside, you have to extract the content of the archive into a normal folder. Zip files can be extracted by right-clicking the file and using the Windows built-in "Extract All" button, but to extract 7z files, you'll need 7zip installed https://www.7-zip.org/download.html. Pick either the first or second download link depending on if your PC is 64bit or 32bit (get the 64bit version if you're not certain). Afterwards, you can similarly right-click both 7z and zip files, and extract them using 7zip.

[[/images/guides/Running-Python-Scripts/ExtractingArchives.png]]

## Running Python Scripts
See first:
- [Python Installation](#Python-Installation)
- [Testing if Python is Properly Installed](#Testing-if-Python-is-Properly-Installed)
- [Launching PowerShell at a Certain Directory](#Launching-PowerShell-at-a-Certain-Directory)
- [Zip/7z Archives](#Zip/7z-Archives)

and once you're ready, place the python script inside the directory you want to run it in, and launch PowerShell in the same directory. To run it, type `py`, `python`, or `python3` depending on your Python installation, and then the script name and hit enter.

For example, to run `hsr_fix.2.1.py` script, I'd put it in the same directory as the broken mod or in the mods directory, launch PowerShell there, and enter
```powershell
python hsr_fix.2.1.py
```

https://github.com/Petrascyll/hsr-scripts/assets/124032137/e4e4cdfa-9e9a-4db1-8de9-043293a17195

