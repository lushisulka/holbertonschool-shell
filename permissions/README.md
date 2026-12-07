# Shell Permissions

## Description

This project covers file and directory permissions in Linux, including how to change file ownership and group ownership using Shell commands.

## 1. Types of Permissions

Linux has three main types of permissions:

- **r (read):** Allows reading a file.
- **w (write):** Allows modifying a file.
- **x (execute):** Allows executing a file.

Permissions apply to three user categories:

- **u (user):** The file owner.
- **g (group):** The file's group.
- **o (others):** Other users.
- **a (all):** All users.

## 2. Common Commands

| Command | Description |
|---|---|
| `chmod` | Changes file and directory permissions. |
| `chown` | Changes file ownership. |
| `chgrp` | Changes file group ownership. |
| `ls -l` | Displays permissions, owner, and group. |
| `ls -la` | Displays all files, including hidden files. |
| `stat` | Displays detailed file information. |
| `mkdir` | Creates a directory. |
| `find` | Searches for files and directories. |
| `touch` | Creates an empty file. |

## 3. Numeric Permissions

Permissions can also be represented using numbers:

- `r = 4`
- `w = 2`
- `x = 1`

Examples:

- `755` – Owner has full permissions; group and others have read and execute permissions.
- `644` – Owner has read and write permissions; others have read permission only.
- `700` – Only the owner has full permissions.
- `777` – Everyone has full permissions.

Example:

```bash
chmod 755 filename
```

## 4. Changing Ownership and Groups

```bash
chown betty filename
chgrp school filename
chown vincent:staff filename
```

To change the ownership of a symbolic link itself, use:

```bash
chown -h vincent:staff _hello
```

## 5. Conclusion

Throughout this project, I practiced managing file and directory permissions, changing ownership and groups, and working with symbolic links. These concepts are essential for file security and system administration in Linux.