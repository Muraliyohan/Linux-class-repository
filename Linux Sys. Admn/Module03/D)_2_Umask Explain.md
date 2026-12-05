# **Linux UMASK in Red Hat Enterprise Linux (RHEL)**

**UMASK = User File Creation Mode Mask**

UMASK controls the **default permissions assigned to newly created files and directories** in Linux.

When a user creates a file or directory, Linux uses the UMASK value to remove permissions that should not be granted by default.

**Simple definition for students:**

UMASK decides which permissions should be DENIED when creating a new file or directory.

## **1. Understand Linux permissions first**

Linux has three permission categories:

| Category | Meaning      |
| -------- | ------------ |
| u        | Owner (User) |
| g        | Group        |
| o        | Others       |

Each category has three permissions:

| Permission | Symbol | Numeric value |
| ---------- | ------ | ------------- |
| Read       | r      | 4             |
| Write      | w      | 2             |
| Execute    | x      | 1             |

For example:

```
chmod 755 test.sh
```

**Permission 755 explained**

# **7**

**Owner**

rwx

4+2+1

# **5**

**Group**

r-x

4+0+1

# **5**

**Others**

r-x

4+0+1

## **2. What is the default UMASK in RHEL?**

Common default UMASK values:

| User        | Default UMASK | New file | New directory |
| ----------- | ------------- | -------- | ------------- |
| Root        | 0022          | 644      | 755           |
| Normal user | 0002          | 664      | 775           |

**Important:** These are common defaults, not guaranteed values on every RHEL installation. The actual value depends on system configuration, login environment and user settings.

Check your current UMASK:

```
umask
```

Example output:

```
0022
```

Check symbolic format:

```
umask -S
```

Example:

```
u=rwx,g=rx,o=rx
```

## **3. How to calculate UMASK?**

This is the most important part for students.

Linux starts with two different default permissions:

**Default permissions before applying UMASK**

# **666**

**File**

rw-rw-rw-

# **777**

**Directory**

rwxrwxrwx

**Calculation formula**

- File: 666 modified by UMASK
- Directory: 777 modified by UMASK

**Example: UMASK = 022**

File calculation:

```
  666
- 022
-----
  644
```

Directory calculation:

```
  777
- 022
-----
  755
```

Result:

- File = 644 = `rw-r--r--`
- Directory = 755 = `rwxr-xr-x`

**Note:** This subtraction method works for common UMASK values such as 022 and 002. For general cases, calculate using permission bits: `result = base permissions AND NOT UMASK`. Do not treat it as ordinary decimal subtraction.

## **4. Understand different UMASK values**

| UMASK | File permission | Directory permission | Explanation                                    |
| ----- | --------------- | -------------------- | ---------------------------------------------- |
| 0000  | 666             | 777                  | No permissions removed                         |
| 0002  | 664             | 775                  | Removes others/group write according to mask   |
| 0022  | 644             | 755                  | Removes group and others write                 |
| 0027  | 640             | 750                  | Removes group write and all others permissions |
| 0077  | 600             | 700                  | Only owner gets permissions                    |

**Important correction about RHEL versions:**

- RHEL 8 documentation describes `0022` for root and `0002` for standard users.
- RHEL 9 documentation specifies `0022` as the default for both root and standard users.
- Actual systems can differ because of shell configuration, PAM and administrator customizations. Always check with `umask`.&#x20;

  Red Hat Documentation+1

## **7. How to change UMASK permanently in RHEL**

There are two approaches.

**A. For a particular user**

Edit the user's `.bashrc`:

```
vi /home/student/.bashrc
```

Add:

```
umask 0027
```

Save and open a new shell or reload:

```
source ~/.bashrc
```

**B. System-wide default**

For RHEL 9, Red Hat documents these locations:

| Configuration file | Purpose                                           |
| ------------------ | ------------------------------------------------- |
| `/etc/login.defs`  | Login/PAM default UMASK                           |
| `/etc/bashrc`      | Default for standard users' non-login Bash shells |

For example, in `/etc/login.defs`:

```
UMASK 027
```

In `/etc/bashrc`, configure the appropriate UMASK setting for standard users.

Be aware that PAM and shell startup files can apply different settings. Test with a fresh login session after making changes.&#x20;

Red Hat Documentation+2

## **8. Why file default is 666 and directory default is 777?**

This is a common interview question.

| Object    | Starting permission | Why?                                                            |
| --------- | ------------------- | --------------------------------------------------------------- |
| File      | 666                 | New files should not automatically get execute permission       |
| Directory | 777                 | Directories need execute permission to access and traverse them |

**Example:**

- File: `rw-rw-rw-`
- Directory: `rwxrwxrwx`

Linux applies UMASK to these starting permissions to calculate the final permissions.

---
###### 

Let's forget the complicated explanation for now. I'll teach you UMASK calculation from the beginning, just like teaching a beginner Linux student.

# **UMASK Calculation – Step-by-Step (RHEL 9)**

## **1. First understand the basic concept**

**UMASK means permissions to REMOVE.**

Linux has two default permission values:

# **666**

**New file**

## **rw-rw-rw-**

Read + Write for everyone

# **777**

**New directory**

## **rwxrwxrwx**

Read + Write + Execute

Why?

- Files do not get execute permission by default.
- Directories need execute permission for traversal and access.

## **2. Understand permission numbers**

Memorize these three numbers first.

| Permission  | Number |
| ----------- | ------ |
| Read (r)    | 4      |
| Write (w)   | 2      |
| Execute (x) | 1      |

When combined:

| Calculation | Permission | Number |
| ----------- | ---------- | ------ |
| 4 + 2 + 1   | rwx        | 7      |
| 4 + 2       | rw-        | 6      |
| 4 + 1       | r-x        | 5      |
| 2 + 1       | -wx        | 3      |
| 4           | r--        | 4      |
| 2           | -w-        | 2      |
| 1           | --x        | 1      |
| 0           | ---        | 0      |

## **3. Understand the three positions**

<img width="928" height="458" alt="image" src="https://github.com/user-attachments/assets/71b6d159-5f79-4a06-a994-f45827388b89" />

## **666 = rw- | rw- | rw-**

For UMASK `022`:

- First digit `0` = Owner permissions are not removed.
- Second digit `2` = Group write permission is removed.
- Third digit `2` = Others write permission is removed.

This is the key concept.

## **4. Calculate UMASK 0022 – Step by step**

<img width="798" height="580" alt="image" src="https://github.com/user-attachments/assets/8f23535f-927b-41be-9487-4103a6c38d82" />

<img width="938" height="605" alt="image" src="https://github.com/user-attachments/assets/895a6f2a-e69a-4a9b-9d30-bd243b1fa728" />

## **5. Practice three important UMASK values**


| UMASK | File (666) | Directory (777) |
| ----- | ---------- | --------------- |
| 0022  | 644        | 755             |
| 0002  | 664        | 775             |
| 0027  | 640        | 750             |
| 0077  | 600        | 700             |

Let's understand UMASK `0027`:

**File:**

- Owner: 6 − 0 = 6
- Group: 6 − 2 = 4
- Others: 6 − 7 = 0

Result: `640`

**Directory:**

- Owner: 7 − 0 = 7
- Group: 7 − 2 = 5
- Others: 7 − 7 = 0

Result: `750`

## **6. Practical calculation in your CentOS Stream 9 lab**

Run these commands:

```
# Check UMASK
umask

# Set UMASK
umask 0022

# Create file and directory
touch testfile
mkdir testdir

# Check permissions
ls -l testfile
ls -ld testdir
```

Expected:

```
-rw-r--r-- testfile
drwxr-xr-x testdir
```

## **7. Test yourself – Calculate UMASK**

Try these questions without looking at the answers.

**UMASK calculation exercise**

0/4 answered

**1. UMASK 0022 – What is the new file permission?**

644

664

600

755



**2. UMASK 0002 – What is the new directory permission?**

755

775

700

777



**3. UMASK 0027 – What is the new file permission?**

640

644

600

750



**4. UMASK 0077 – What is the new directory permission?**

755

750

700

600



Check my answers

## **Final formula to remember for interviews**

**File permissions**

\\[ 666 \text{ modified by UMASK} \\]

**Directory permissions**

\\[ 777 \text{ modified by UMASK} \\]

**RHEL 9 default UMASK = 0022**

- New file = `644`
- New directory = `755`

**My advice:** Don't memorize only `0022 = 644/755`. Understand how each digit removes permissions from owner, group and others. Once you understand that, you can calculate any UMASK value.


## **9. Interview questions and answers**

**Q1. What is UMASK?**

UMASK is a Linux permission mask that controls the default permissions of newly created files and directories.

**Q2. What is the default UMASK in RHEL?**

Commonly `0022`. However, RHEL version and configuration matter. RHEL 9 documentation specifies `0022` for both root and standard users.

**Q3. Why does a new file get 644 instead of 666?**

Because UMASK `0022` removes group and others write permissions.

**Q4. Why does a directory get 755?**

Because the starting permission is 777 and UMASK 0022 removes group and others write permissions.

**Q5. Does UMASK affect existing files?**

No. It only affects newly created files and directories.

**Q6. Which command displays UMASK?**

```
umask
umask -S
```

**Q7. What happens if UMASK is 0077?**

- File: 600
- Directory: 700

**Q8. What is the difference between chmod and umask?**

| chmod                        | umask                             |
| ---------------------------- | --------------------------------- |
| Changes existing permissions | Controls new permissions          |
| Explicitly sets permissions  | Removes permissions from defaults |
| Example: `chmod 755 file`    | Example: `umask 022`              |

## **10. Student classroom practice**

Ask your students to calculate these values before showing them the answers.

**UMASK knowledge test**

0/4 answered

**1. UMASK = 0022. What is the new file permission?**

644

664

600

755

**2. UMASK = 0002. What is the directory permission?**

755

775

700

777



**3. UMASK = 0077. What is the file permission?**

644

640

600

666



**4. Which command displays symbolic UMASK?**

chmod -S

umask -S

ls -S

stat -S


My teaching suggestion: First explain `rwx` and numeric permissions, then teach UMASK calculation on a whiteboard, and finally perform the practical lab using `touch`, `mkdir`, `umask` and `ls -l`. This sequence makes it much easier for beginners to understand.
