Zippo has 6 commands in total. If some command is not provided or skipped by the user, then the default value is used. 

# outdated

Here is the full list of available commands:
1. `name=zipName`
2. `path=/Desktop/files/`
3. `file=file1|file2|...|fileX`
4. `zip=y`
5. `ignore=file3`
6. `all`

## Default configuration
#### Command `name`
Assign ZIP file name using the `name` command. If `name` is not provided, then `ZIP_FILE` is used by default.

#### Command `path`
Use `path` variable to tell Zippo where is the file(s). If `path` is not provided, then the current working directory is used. 

#### Command `zip`
The `zip` command is used to tell Zippo what to do. It can take 3 values:
* `y` - compress the file
* `n` - decompress/unzip the file
* `ls` - list contents of a ZIP file without unzipping it

If `zip` is not provided, `zip=y` is used by default. 

#### Command `ignore`
Use `ignore` to tell Zippo which files to exclude when compressing all files in a directory. The default value is `ignore=none`.

#### Command `all`
The `all` command uses the default configurations discussed earlier. 
