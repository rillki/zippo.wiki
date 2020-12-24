There many ways you can compress files using the Zippo Utility.

## 1. Zipping all files in the current working directory (cwd)
```D
./zippo all
```
The `all` command uses the default configurations. Read more about it [here](https://github.com/rillk500/zippo/wiki/Zippo-commands-and-default-configurations).

## 2. Comporessing a file or a few files in a directory
```D
./zippo name="Zip_Name" path="/Desktop/files/" file="file1.docx|file2.pdf|file3.wav"
```
Use the `"|"` bar character to separate file names that you would like to compress.

## 3. Excluding some files from compression
```D
./zippo name="Zip_Name" ignore="file1.docx|file2.pdf|file3.wav"
```
Keep in mind that since `path` is not provided, it will use the default configuration: cwd.

