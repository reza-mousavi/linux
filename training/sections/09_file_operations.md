# File Operations

Everything is a file, even IO

## Mounting

- `mount` — Displays what is already mounted
- `mount /dev/sda5 /home` — Mount device to directory
- `umount /home` — Unmount directory
- or permanently through `/etc/fstabs`

## Comparing Contents

File comparison can be done using several tools:
- `diff file1 file2` — Compare contents of two files line by line
  - `diff -r dir1 dir2` — Recursively compare two directories
  - `diff -q file1 file2` — Report only if files differ
  - `diff -i file1 file2` — Ignore case differences
  - `diff -w file1 file2` — Ignore all whitespace differences
  - `diff -c file1 file2` — Context format comparison
- `cmp file1 file2` — Compare two files byte by byte
- `md5sum file` — Generate MD5 checksum for a file
- `sha256sum file` — Generate SHA-256 checksum for a file
- `cksum file` — Generate CRC checksum and byte count for a file
- `diff3 -u file1 file2` — Unified format comparison

### Patching

- `diff -u file1 file2 > diff.patch` — Unified format comparison
- `patch -p1 < patchfile` — Apply patch to files
- `patch originalfile patchfile` — Apply patch to a single file

## Backup & Movement

- `diff file1 file2` — Compare contents of two files
- `mv source dest` — Move files
- `cp source dest` — Copy files
- `rsync -r src dest` — Efficiently copy files/directories

## Compression

File data is often compressed to save disk space and reduce the time it takes to transmit files over networks.

Linux uses a number of methods to perform this compression, including:

- `gzip`  —	The most frequently used Linux compression utility
- `bzip2` —	Produces files significantly smaller than those produced by gzip
- `xz`	  — The most space-efficient compression utility used in Linux
- `zip`	  — Is often required to examine and decompress archives from other operating systems
 
In addition, the **tar** utility is often used to group files in an archive and then compress the whole archive at once.

### Commands

- `gzip file` — Compress file
- `bzip2 file` — Compress file
- `xz file` — Compress file
- `zip file.zip file` — Compress file to zip
- `tar` — is not a compression system but is used together with compressions systems
    - `tar cvf mydir.tar mydir ; gzip mydir.tar` — Creates an archive and zips then content afterwards 
    - `gunzip mydir.tar.gz ; tar xvf mydir.tar` unzip the content and extract the tar archive
    - `tar cvf archive.tar dir` — Create archive
      - `tar zcf archive.tar dir` — Create archive, compressed with gzip
      - `tar jcf archive.tar dir` — Create archive, compressed with bzip2
      - `tar Jcf archive.tar dir` — Create archive, compressed with xz
    - `tar xvf archive.tar` — Extract archive

