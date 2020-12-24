Zippo has 6 commands in total. If some command is not provided or skipped by the user, then the default value is used. 

The following commands are used:
1. `name`
2. `path`
3. `file`
4. `zip`
5. `ignore`
6. `all`

## Defaults
#### Command `name`
Assign ZIP file name using the `name` command. If `name` is not provided, then `ZIP_FILE` is used by default.

#### Command `path`
Use `path` variable to tell Zippo where is the file(s). If `path` is not provided, then the current working directory is used. 

#### Command `zip`
The `zip` command is used to tell Zippo what to do. It can take 3 values:
* `y` - compress the file
* `n` - decompress/unzip the file
* `ls` - list ZIP file contents

If `zip` is not provided, `y` is used by default. 



