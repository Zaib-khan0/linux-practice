# Linux File and Directory Management

## 1. Creating Directories

```bash
mkdir test
mkdir -p parent/child
```

- `mkdir`: Creates a directory.
- `-p`: Creates parent directories if needed.

## 2. Creating Files

```bash
touch file.txt
touch file1.txt file2.txt
touch server-{1..10}.log
```

## 3. Listing Files

```bash
ls
ls -l
ls -la
```

## 4. Copying Files

```bash
cp file.txt destination/
cp -r source/ destination/
```

## 5. Moving Files

```bash
mv file.txt destination/
mv server-{1..5}.log /home/purge/
```

## 6. Renaming Files

```bash
mv oldname.txt newname.txt
```

## 7. Removing Files and Directories

```bash
rm file.txt
rmdir empty-directory
rm -r directory/
```

**Warning:** Be careful with `rm -r`, as it deletes directories and their contents.

## 8. Searching Files

```bash
find . -name "*.log"
find /var/log -type f
```

## 9. Practical Exercise

Create a source directory and destination directory, create four configuration files, and copy them into the destination directory.
