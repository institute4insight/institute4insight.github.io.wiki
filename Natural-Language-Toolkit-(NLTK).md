The Natural Language Toolkit (NLTK) https://www.nltk.org/ is installed globally for Python 2 and 3.
The NLTK data sets are stored in `/usr/share/nltk_data` on each machine where NLTK is installed.
The package should find the data sets automatically.

**Users must not download NLTK data files into their home directory!**

NLTK is available on the Hadoop cluster ARC, and the GPU workstations.

# Installation

1. Run `pip2 install nltk` and `pip3 install nltk` as root
2. Start Python as root, and run
    ```
    import nltk
    nltk.download()
    ```
    then follow the menu to install "all" packages.
3. Move the `nltk_data` folder to `/usr/share/`