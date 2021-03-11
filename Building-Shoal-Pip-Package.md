#### [Build pip package](https://packaging.python.org/tutorials/packaging-projects/)  
1. Upgrade build `sudo python3 -m pip install --upgrade build`  
2. Build the package `sudo python3 -m build`  
3. Got the package in `dist/{package_name}-{package_version}.tar.gz`  
  
#### Test pip package with [local install](https://packaging.python.org/tutorials/installing-packages/#installing-from-local-archives)  
```
sudo python3 -m pip install {package_name}-{package_version}-1.0.0.tar.gz
```
  
#### Upload to PyPi  
1. Upgrade pip to the latest version (as twine upgrade related to the cryptography, which needs the latest pip version)  
   ```
   sudo python3 -m pip install --upgrade pip
   ```
1. Install/upgrade twine  
   ```
   sudo python3 -m pip install --user --upgrade twine
   ```
1. Update to pypi  
   ```
   sudo python3 -m twine upload dist/*
   ```