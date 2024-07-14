`grep` is a command-line utility in Unix-like operating systems that searches through text for lines that match a specified pattern. It stands for "global regular expression print." `grep` is often used to filter and find specific strings or patterns within files or output.

### Basic Usage

The basic syntax of `grep` is:

```sh
grep [options] pattern [file...]
```

### Example Commands

1. **Search a file for a pattern:**
   ```sh
   grep "search-pattern" filename
   ```
   This command searches for "search-pattern" in the specified file and prints the matching lines.

2. **Search recursively in directories:**
   ```sh
   grep -r "search-pattern" /path/to/directory
   ```
   This command searches for "search-pattern" in all files within the specified directory and its subdirectories.

3. **Case-insensitive search:**
   ```sh
   grep -i "search-pattern" filename
   ```
   This command performs a case-insensitive search for "search-pattern" in the specified file.

4. **Show line numbers:**
   ```sh
   grep -n "search-pattern" filename
   ```
   This command displays the matching lines along with their line numbers in the file.

5. **Count the number of matching lines:**
   ```sh
   grep -c "search-pattern" filename
   ```
   This command counts and prints the number of lines that match the pattern in the file.

### Using `grep` with `git`

In the context of the previous `git` command, `grep` is used to search through the output of `git rev-list` to check if the commit hash appears:

```sh
git rev-list <branch-name> | grep <commit-hash>
```

This command will output the commit hash if it is part of the branch's history, or nothing if it is not.