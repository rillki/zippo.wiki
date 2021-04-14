With Zippo you can unzip the entire zip file or extract only the files you need. 

### Decompressing the entire ZIP file
```D
zippo unzip path/to/myzipfile.zip
```

Read more about Zippo commands and the default configurations [here](https://github.com/rillk500/zippo/wiki/Zippo-commands-and-default-configurations). 

### Extracting the specified file(s) only
```D
zippo unzip path/to/myzipfile.zip --files=file1.pdf,mymovie.mp4
```
In this case `file1.pdf` and `mymovie.mp4` will be extracted from the ZIP file. 

### Excluding some files from decompression
```D
zippo unzip path/to/myzipfile.zip --ignore=file1.pdf,mymovie.mp4
```
In this case, everything will be extracted from the ZIP file, except for `file1.pdf` and `mymovie.mp4`.