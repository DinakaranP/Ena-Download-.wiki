this script is used to to create the .xlsx file with the raw data imported, get the path and download all the files and to check for any corrupted files.
modules used:
1. openpyxl- is a Python library to read/write Excel 2010 xlsx/xlsm/xltx/xltm files.
2. os-  provides functions for interacting with the operating system. OS comes under Python's standard utility modules.
3. glob- module finds all the pathnames matching a specified pattern according to the rules used by the Unix shell.

functions:
def get_path():
creating the file_list which contains the path name along with the .xlsx extension and printing it
use of keyword 'global' to use inside other functions as well.

def download file():
CAUTION: check if directory already exists as folder name only then create the directory and then change to that path.
>as first row contains column name, proceed to 2nd row to check for any file_path in column 8, else check column 9
>as the cell may contain more than 1 file paths, split using ';'

 