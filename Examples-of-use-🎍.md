In readme are described the current compressed file extensions supported.

# Extraction 🚜 
Extract a file. 
```Bash
./dpress e f.tar.gz
```
Extract the file and then delete zipped file
```Bash
 ./dpress e -d f.tar.gz
```
Extract files in another this (not the current dir)
```Bash
./dpress e f.tar.gz dir_target
```
Extract a list of files from a list in .txt file. One file name per file line and files in the list must be in the current dir.
```Bash
./dpress -r list_of_files.txt
```


# Compression 📁 
Create new compressed file from a file/dir
```Bash
./dpress c f.zip a.txt
```

# Others 🌃 
List files from a compressed file
```Bash
./dpress l f.tar
```


