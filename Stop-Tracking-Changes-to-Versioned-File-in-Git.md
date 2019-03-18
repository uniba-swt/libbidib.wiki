Stop tracking changes to "filename.txt" but do not removing it from Git  
```git update-index --assume-unchanged "filename.txt"```


Start tracking changes to "filename.txt"  
```git update-index --no-assume-unchanged "filename.txt"```