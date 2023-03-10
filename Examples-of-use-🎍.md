In readme are described the current compressed file extensions supported.

1. Decompress a file. 
```Bash
./dpress.sh a.rar
```

2. List files from a compressed file
```Bash
./dpress.sh -l a.tar
```
3. Decompress files in another this (not the current dir)
```Bash
./dpress.sh -d b.zip file.txt dir_target
```

4. Create new compressed file from a file/dir
```Bash
./dpress.sh b.zip a.txt
```

5. Decompress a list of files from a list in .txt file. One file name per file line and files in the list must be in the current dir.
```Bash
./dpress.sh -r list_of_files.txt
```