# Pythonnet Installation Instructions for Linux
### Do not use pip to install pythonnet for some reason it doesn't work.
* First install the follwoing dependencies 
  * Mono: http://www.mono-project.com/download/
    * Use mono-complete when installing.
  * clang ``` sudo apt-get install clang ```
  * glib ```sudo apt-get install libglib2.0-dev```

* Make sure **wheel** is installed.
  * ```pip install wheel```

* For installing Pythonnet
  * ```git clone https://github.com/pythonnet/pythonnet``` (Assuming git installed)
  * ```cd pythonnet```
  * ```sudo python setup.py bdist_wheel```
  * ```sudo pip install --no-index --find-links=./dist/ pythonnetv```

### Done.





