# Intro to Linux Tutorial

Prerequisite(s):
- Shell environment (WSL, Biocluster)

Objectives:
- What is Linux? Bash?
- Learn basic command line functions

### Commands covered in this session
- `pwd`, `cd`, `mkdir`, `ls`, `rm`, `mv`
- info can be accessed within a terminal by using 
```bash
man <command_name>
```
- official documentation at [manual-pages](https://www.kernel.org/doc/man-pages/)


## `pwd` & `ls`
- **`pwd` - print name of current/working directory**
    - present working directory
```bash
pwd
PWD
```
- note that Linux is case sensitive
- **`ls` - list directory contents** 
    - this is a shortcut for `ll -s` (explore `ll` later)

## `cd`
- cd means change directory (aka folder)
- `/` is used in directory structure (Windows is `\`)
- `.` is your current dir, `..` will go to parent
- Try the following commands (use pwd to see where you are at any point)
```bash
cd /
pwd
cd home
cd ..
pwd
cd
cd ../..
pwd
cd etc
cd
cd etc
```
**Discussion**
- any errors?
- relative vs absolute paths
- '~' refers to /home/USERNAME/
- to find username use
```bash
whoami
```
### exercise
- navigate to a system folder called "apt" using the commands from this session
- this will require manually searching through system directories, please do not change anything!
<details>
    <summary>Click here for the solution</summary>
        - cd /usr/lib/apt
</details>

- use `clear` to clear your shell