# [1]

RAM grew due to app settings. Apps like Discord or Edge will consume memory.

Things Disabled in Edge: Startup Boost,
Continue running background extensions and apps when Edge is closed

Discord do not use unless required.

# [2]

Storage has been wasted in C drive.

ProgramData\Microsoft\VisualStudio\Packages	-> Was 12.3GB 

- "%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vs_installer.exe" modify --installPath "C:\Program Files\Microsoft Visual Studio\2022\Community" --nocache --quiet

Local\Microsoft\vscode-cpptools	-> Was 7.2GB

- Ctrl + Shift + P -> Preferences: Open User settings (JSON), add the following:

```
"C_Cpp.intelliSenseCachePath": "I:\\VSCode_Ipch",
"C_Cpp.intelliSenseCacheSize": 4096,
"settingsSync.ignoredSettings": [
    "-C_Cpp.intelliSenseCachePath"
],
```

Roaming\Python\Python310 -> Was 3.1GB:

- https://gist.github.com/AnsonH/fd634ba4298376f2abd8e00f99b01be8

- Remove useless packages listed in tool with pip uninstall

