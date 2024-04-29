# How to run .py files
Text


## You may need to extract the .py from a zip archive first

## [Optional] Turn on file extensions
You can learn the type of a file, and consequently how to use it, by reading its file name extension.

[[/images/guides/Running-Python-Scripts/FileExtensions.png]]

If you use Windows 11, google "Show file extensions Windows 11" :^)


## PowerShell Current Working Directory
Placing a script inside the correct directory usually isn't enough. You must also have the PowerShell terminal be running in that same directory.

[[/images/guides/Running-Python-Scripts/CurrentWorkingDirectory.png]]

You can easily launch PowerShell with correct CWD by navigating to that correct directory in the File Explorer and typing "PowerShell" in the address bar.

https://github.com/Petrascyll/hsr-scripts/assets/124032137/eab08db7-d35a-4f75-ad0e-ac8613c17b1a

## Python Installation
To run Python scripts, you have to have Python installed and **at least version 3.6**. Download the latest Python version from https://www.python.org/downloads/ and run the installer. **Make sure you tick the "Add python.exe to PATH" checkbox.**

[[/images/guides/Running-Python-Scripts/PythonInstall.png]]

## Testing Python is Installed Properly
The name of your Python installation will either be `py`, `python`, or `python3`. To learn what it is, launch PowerShell and try running all those commands.
```powershell
py --version
```
```powershell
python --version
```
```powershell
python3 --version
```
The command with the name that displays the version number of your Python installation instead of an error has the name you're looking for. For example, Python is available under the `python` name in my installation, and it is version `3.10.1`:

https://github.com/Petrascyll/hsr-scripts/assets/124032137/4a8103bf-9eae-490c-b45f-f8dc42448367

If none of the commands work, then refer to [[Running-Python-Scripts#Python-Installation]] to (re)install Python.


## Place script in same directory
## Run it

