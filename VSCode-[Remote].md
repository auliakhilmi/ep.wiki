# Using **VSCode** for remote code

1. [Download **VSCode**](https://code.visualstudio.com/) [.deb extension for Ubuntu]
```
sudo dpkg -i code_xxxx.deb
```
2. Run **VSCode**
3. Go to Extension, install several extension below:
```
C/C++
SSH FS
YAML
```
4. Re-open **VSCode**
5. Look for [SSH FILE SYSTEM] Tab inside Explorer
6. Right Click -> Create a SSH FS configuration
7. Enter name of SSH. Ex: "eros-bambang"
8. Paste this code:
```
{
    "label": "EROS Bambang",
    "root": "/home/eros/eros_ws_1/src/",
    "host": "bambang",
    "port": 22,
    "username": "eros",
    "password": "1"
}
```
9. Connect to robot by using right click and "Connect as Workspace Folder"